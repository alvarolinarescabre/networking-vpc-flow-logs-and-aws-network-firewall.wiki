# Networking AWS PrivateLink — Publica tu Propio Servicio con VPC Endpoint Service

## Objetivo

A diferencia de tu práctica de "VPC Endpoints" (donde *consumes* servicios de AWS como S3 o DynamoDB), aquí vas a **publicar tu propio servicio** detrás de un Network Load Balancer y exponerlo mediante un VPC Endpoint Service, para que otra VPC lo consuma de forma privada — sin peering, sin tránsito por internet, y sin superposición de CIDRs entre las dos VPCs.

## Arquitectura

```
   VPC Proveedora (10.80.0.0/16)              VPC Consumidora (10.90.0.0/16)
   ┌──────────────────────────┐               ┌──────────────────────────┐
   │  SubnetBackend           │               │  SubnetConsumidor        │
   │  10.80.1.0/24            │               │  10.90.1.0/24            │
   │  [InstanciaBackend]      │               │  [InstanciaConsumidora]  │
   │        │                 │               │        │                 │
   │  Network Load Balancer   │               │  Interface VPC Endpoint  │
   │        │                 │               │  (ENI privada)           │
   │  VPC Endpoint Service ───┼── PrivateLink ─┼────────┘                 │
   └──────────────────────────┘               └──────────────────────────┘
```

## Prerrequisitos

- AWS CLI configurado, región `eu-west-1`.
- Ambas VPCs se despliegan en la misma cuenta (evita la gestión de permisos cross-account, que es un tema aparte).

## Paso 1: Despliega la VPC proveedora (backend + NLB + Endpoint Service)

Guarda como `modulo8-privatelink-proveedor.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Modulo 8 - AWS PrivateLink - VPC proveedora del servicio'

Resources:

  ProviderVpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.80.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true

  SubnetBackend:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref ProviderVpc
      CidrBlock: '10.80.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']

  BackendSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Permite HTTP desde la propia VPC (NLB preserva la IP origen)'
      VpcId: !Ref ProviderVpc
      SecurityGroupIngress:
        - { IpProtocol: 'tcp', FromPort: 80, ToPort: 80, CidrIp: '10.80.0.0/16' }

  BackendInstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'ec2.amazonaws.com' }
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore'

  BackendInstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Roles: [ !Ref BackendInstanceRole ]

  InstanciaBackend:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      SubnetId: !Ref SubnetBackend
      IamInstanceProfile: !Ref BackendInstanceProfile
      SecurityGroupIds: [ !GetAtt BackendSecurityGroup.GroupId ]
      UserData:
        Fn::Base64: |
          #!/bin/bash
          mkdir -p /srv/www
          echo "Hola desde el backend detras de PrivateLink" > /srv/www/index.html
          cd /srv/www && nohup python3 -m http.server 80 &
      Tags:
        - { Key: Name, Value: 'InstanciaBackend' }

  NetworkLoadBalancer:
    Type: 'AWS::ElasticLoadBalancingV2::LoadBalancer'
    Properties:
      Type: 'network'
      Scheme: 'internal'
      Subnets: [ !Ref SubnetBackend ]

  BackendTargetGroup:
    Type: 'AWS::ElasticLoadBalancingV2::TargetGroup'
    Properties:
      VpcId: !Ref ProviderVpc
      Protocol: 'TCP'
      Port: 80
      TargetType: 'instance'
      Targets:
        - { Id: !Ref InstanciaBackend, Port: 80 }
      HealthCheckProtocol: 'TCP'

  NLBListener:
    Type: 'AWS::ElasticLoadBalancingV2::Listener'
    Properties:
      LoadBalancerArn: !Ref NetworkLoadBalancer
      Protocol: 'TCP'
      Port: 80
      DefaultActions:
        - { Type: 'forward', TargetGroupArn: !Ref BackendTargetGroup }

  VPCEndpointService:
    Type: 'AWS::EC2::VPCEndpointService'
    Properties:
      NetworkLoadBalancerArns: [ !Ref NetworkLoadBalancer ]
      AcceptanceRequired: false

Outputs:
  EndpointServiceId:
    Value: !Ref VPCEndpointService
  InstanciaBackendId:
    Value: !Ref InstanciaBackend
```

Despliega:

```bash
aws cloudformation deploy \
  --template-file modulo8-privatelink-proveedor.yaml \
  --stack-name Modulo8-PrivateLink-Proveedor \
  --capabilities CAPABILITY_IAM \
  --region eu-west-1
```

## Paso 2: Obtén el nombre completo del servicio

El `ServiceName` (formato `com.amazonaws.vpce.eu-west-1.vpce-svc-xxxxxxxx`) lo asigna AWS al crear el recurso, así que se consulta después del despliegue:

```bash
SERVICE_ID=$(aws cloudformation describe-stacks \
  --stack-name Modulo8-PrivateLink-Proveedor --region eu-west-1 \
  --query "Stacks[0].Outputs[?OutputKey=='EndpointServiceId'].OutputValue" --output text)

SERVICE_NAME=$(aws ec2 describe-vpc-endpoint-service-configurations \
  --service-ids "$SERVICE_ID" --region eu-west-1 \
  --query "ServiceConfigurations[0].ServiceName" --output text)

echo "Service Name: $SERVICE_NAME"
```

Guarda ese valor, lo necesitas en el Paso 3.

## Paso 3: Despliega la VPC consumidora

Guarda como `modulo8-privatelink-consumidor.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Modulo 8 - AWS PrivateLink - VPC consumidora del servicio'

Parameters:
  ServiceName:
    Type: String
    Description: 'ServiceName obtenido en el Paso 2'

Resources:

  ConsumerVpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.90.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true

  SubnetConsumidor:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref ConsumerVpc
      CidrBlock: '10.90.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']

  EndpointSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Permite HTTP hacia el Interface Endpoint'
      VpcId: !Ref ConsumerVpc
      SecurityGroupIngress:
        - { IpProtocol: 'tcp', FromPort: 80, ToPort: 80, CidrIp: '10.90.0.0/16' }

  InterfaceEndpoint:
    Type: 'AWS::EC2::VPCEndpoint'
    Properties:
      VpcId: !Ref ConsumerVpc
      VpcEndpointType: 'Interface'
      ServiceName: !Ref ServiceName
      SubnetIds: [ !Ref SubnetConsumidor ]
      SecurityGroupIds: [ !GetAtt EndpointSecurityGroup.GroupId ]

  ConsumerInstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: 'ec2.amazonaws.com' }
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore'

  ConsumerInstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Roles: [ !Ref ConsumerInstanceRole ]

  ConsumerInstanceSG:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Instancia de prueba'
      VpcId: !Ref ConsumerVpc

  InstanciaConsumidora:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      SubnetId: !Ref SubnetConsumidor
      IamInstanceProfile: !Ref ConsumerInstanceProfile
      SecurityGroupIds: [ !GetAtt ConsumerInstanceSG.GroupId ]
      Tags:
        - { Key: Name, Value: 'InstanciaConsumidora' }

Outputs:
  InstanciaConsumidoraId:
    Value: !Ref InstanciaConsumidora
  InterfaceEndpointId:
    Value: !Ref InterfaceEndpoint
```

Despliega, pasando el `ServiceName` del Paso 2 como parámetro:

```bash
aws cloudformation deploy \
  --template-file modulo8-privatelink-consumidor.yaml \
  --stack-name Modulo8-PrivateLink-Consumidor \
  --parameter-overrides ServiceName="$SERVICE_NAME" \
  --capabilities CAPABILITY_IAM \
  --region eu-west-1
```

## Paso 4: Obtén el nombre DNS del endpoint

```bash
ENDPOINT_ID=$(aws cloudformation describe-stacks \
  --stack-name Modulo8-PrivateLink-Consumidor --region eu-west-1 \
  --query "Stacks[0].Outputs[?OutputKey=='InterfaceEndpointId'].OutputValue" --output text)

aws ec2 describe-vpc-endpoints --vpc-endpoint-ids "$ENDPOINT_ID" --region eu-west-1 \
  --query "VpcEndpoints[0].DnsEntries[0].DnsName" --output text
```

## Paso 5: Prueba la conectividad privada

```bash
INSTANCE_ID=$(aws cloudformation describe-stacks \
  --stack-name Modulo8-PrivateLink-Consumidor --region eu-west-1 \
  --query "Stacks[0].Outputs[?OutputKey=='InstanciaConsumidoraId'].OutputValue" --output text)

aws ssm start-session --target "$INSTANCE_ID" --region eu-west-1
```

Dentro de la sesión (sustituye por el DNS name del Paso 4):

```bash
curl http://<DNS_NAME_DEL_ENDPOINT>
```

Debe responder `Hola desde el backend detras de PrivateLink`. Confirma que el tráfico nunca sale a internet ni cruza ninguna VPC peering — viaja íntegramente por la red interna de AWS a través del Endpoint Service.

## Paso 6: Limpieza

```bash
aws cloudformation delete-stack --stack-name Modulo8-PrivateLink-Consumidor --region eu-west-1
aws cloudformation wait stack-delete-complete --stack-name Modulo8-PrivateLink-Consumidor --region eu-west-1

aws cloudformation delete-stack --stack-name Modulo8-PrivateLink-Proveedor --region eu-west-1
aws cloudformation wait stack-delete-complete --stack-name Modulo8-PrivateLink-Proveedor --region eu-west-1
```

💰 El Network Load Balancer y el VPC Endpoint Service/Interface Endpoint facturan por hora activa. Bórralos al terminar.

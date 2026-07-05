# Networking VPC Flow Logs y AWS Network Firewall — Auditoría y Protección de Tráfico

## Objetivo

Desplegar una arquitectura de red que combine dos capas de visibilidad y control de tráfico:

- **AWS Network Firewall**: inspección con estado del tráfico de salida de una subred protegida, con una regla que bloquea un dominio concreto.
- **VPC Flow Logs**: registro de los flujos IP a nivel de VPC.

## Arquitectura

```
                         Internet
                            │
                     ┌──────┴──────┐
                     │   Internet   │
                     │   Gateway    │
                     └──────┬──────┘
                            │
        ┌───────────────────┴───────────────────┐
        │           Practica5Vpc 10.150.0.0/16    │
        │                                          │
        │   ┌─────────────────┐   ┌─────────────┐ │
        │   │ SubnetFirewall  │   │ SubnetProte-│ │
        │   │  10.150.2.0/24  │   │ gida        │ │
        │   │                 │   │ 10.150.1.0/24│ │
        │   │ [FW Endpoint]───┼───│ [EC2 + EIP] │ │
        │   └─────────────────┘   └─────────────┘ │
        │                                          │
        │         VPC Flow Logs (toda la VPC)      │
        └──────────────────────────────────────────┘
```

## Prerrequisitos

- AWS CLI configurado, región `eu-west-1`.
- Permisos para VPC, Network Firewall, IAM, EC2, CloudWatch Logs.

## Paso 1: Despliega la plantilla

Guarda esto como `modulo9-practica5-network-firewall.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Modulo 9 - Practica 5: AWS Network Firewall + VPC Flow Logs'

Resources:

  Practica5Vpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.150.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true

  SubnetProtegida:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true

  SubnetFirewall:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.2.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']

  InternetGateway:
    Type: 'AWS::EC2::InternetGateway'

  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref Practica5Vpc
      InternetGatewayId: !Ref InternetGateway

  SubnetFirewallRouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref Practica5Vpc

  SubnetFirewallRTAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref SubnetFirewall
      RouteTableId: !Ref SubnetFirewallRouteTable

  SubnetFirewallDefaultRoute:
    Type: 'AWS::EC2::Route'
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref SubnetFirewallRouteTable
      DestinationCidrBlock: '0.0.0.0/0'
      GatewayId: !Ref InternetGateway

  SubnetProtegidaRouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref Practica5Vpc

  SubnetProtegidaRTAssoc:
    Type: 'AWS::EC2::SubnetRouteTableAssociation'
    Properties:
      SubnetId: !Ref SubnetProtegida
      RouteTableId: !Ref SubnetProtegidaRouteTable

  IGWRouteTable:
    Type: 'AWS::EC2::RouteTable'
    Properties:
      VpcId: !Ref Practica5Vpc

  IGWRouteTableAssoc:
    Type: 'AWS::EC2::GatewayRouteTableAssociation'
    Properties:
      GatewayId: !Ref InternetGateway
      RouteTableId: !Ref IGWRouteTable

  RuleGroup:
    Type: 'AWS::NetworkFirewall::RuleGroup'
    Properties:
      RuleGroupName: 'Modulo9-Practica5-BloqueoDominio'
      Type: 'STATEFUL'
      Capacity: 100
      RuleGroup:
        RulesSource:
          RulesSourceList:
            Targets:
              - '.example.com'
            TargetTypes:
              - 'HTTP_HOST'
              - 'TLS_SNI'
            GeneratedRulesType: 'DENYLIST'

  FirewallPolicy:
    Type: 'AWS::NetworkFirewall::FirewallPolicy'
    Properties:
      FirewallPolicyName: 'Modulo9-Practica5-Policy'
      FirewallPolicy:
        StatelessDefaultActions:
          - 'aws:forward_to_sfe'
        StatelessFragmentDefaultActions:
          - 'aws:forward_to_sfe'
        StatefulRuleGroupReferences:
          - ResourceArn: !Ref RuleGroup

  NetworkFirewall:
    Type: 'AWS::NetworkFirewall::Firewall'
    Properties:
      FirewallName: 'Modulo9-Practica5-Firewall'
      VpcId: !Ref Practica5Vpc
      FirewallPolicyArn: !GetAtt FirewallPolicy.FirewallPolicyArn
      SubnetMappings:
        - SubnetId: !Ref SubnetFirewall

  FirewallLogGroup:
    Type: 'AWS::Logs::LogGroup'
    Properties:
      LogGroupName: '/practica5/network-firewall'
      RetentionInDays: 7

  FirewallLoggingConfig:
    Type: 'AWS::NetworkFirewall::LoggingConfiguration'
    Properties:
      FirewallArn: !GetAtt NetworkFirewall.FirewallArn
      LoggingConfiguration:
        LogDestinationConfigs:
          - LogType: 'ALERT'
            LogDestinationType: 'CloudWatchLogs'
            LogDestination:
              logGroup: !Ref FirewallLogGroup
          - LogType: 'FLOW'
            LogDestinationType: 'CloudWatchLogs'
            LogDestination:
              logGroup: !Ref FirewallLogGroup

  FlowLogsLogGroup:
    Type: 'AWS::Logs::LogGroup'
    Properties:
      LogGroupName: '/practica5/vpc-flow-logs'
      RetentionInDays: 7

  FlowLogsRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'Modulo9-Practica5-FlowLogs-Role'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: 'vpc-flow-logs.amazonaws.com'
            Action: 'sts:AssumeRole'
      Policies:
        - PolicyName: 'FlowLogsToCloudWatch'
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - 'logs:CreateLogStream'
                  - 'logs:PutLogEvents'
                Resource: !GetAtt FlowLogsLogGroup.Arn

  VpcFlowLog:
    Type: 'AWS::EC2::FlowLog'
    Properties:
      ResourceType: 'VPC'
      ResourceId: !Ref Practica5Vpc
      TrafficType: 'ALL'
      LogDestinationType: 'cloud-watch-logs'
      LogGroupName: !Ref FlowLogsLogGroup
      DeliverLogsPermissionArn: !GetAtt FlowLogsRole.Arn

  InstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: 'Modulo9-Practica5-InstanceRole'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: 'ec2.amazonaws.com'
            Action: 'sts:AssumeRole'
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore'

  InstanceProfile:
    Type: 'AWS::IAM::InstanceProfile'
    Properties:
      Roles:
        - !Ref InstanceRole

  InstanceSecurityGroup:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Filtrado delegado en Network Firewall'
      VpcId: !Ref Practica5Vpc

  InstanciaDePrueba:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref SubnetProtegida
      SecurityGroupIds:
        - !GetAtt InstanceSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Modulo9-Practica5-InstanciaPrueba'

  InstanciaEIP:
    Type: 'AWS::EC2::EIP'
    Properties:
      Domain: 'vpc'

  InstanciaEIPAssoc:
    Type: 'AWS::EC2::EIPAssociation'
    Properties:
      InstanceId: !Ref InstanciaDePrueba
      AllocationId: !GetAtt InstanciaEIP.AllocationId

Outputs:
  InstanciaDePruebaId:
    Value: !Ref InstanciaDePrueba
  InstanciaPublicIp:
    Value: !Ref InstanciaEIP
  FirewallArn:
    Value: !GetAtt NetworkFirewall.FirewallArn
  FlowLogsLogGroupName:
    Value: !Ref FlowLogsLogGroup
  FirewallLogGroupName:
    Value: !Ref FirewallLogGroup
  SubnetProtegidaRouteTableId:
    Value: !Ref SubnetProtegidaRouteTable
  IGWRouteTableId:
    Value: !Ref IGWRouteTable
```

Despliega:

```bash
aws cloudformation deploy \
  --template-file modulo9-practica5-network-firewall.yaml \
  --stack-name Modulo9-Practica5-NFW \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-west-1
```

⏱️ Tarda entre 5 y 10 minutos por el aprovisionamiento de Network Firewall.

## Paso 2: Completa el enrutado hacia el firewall

```bash
FIREWALL_ARN=$(aws cloudformation describe-stacks \
  --stack-name Modulo9-Practica5-NFW --region eu-west-1 \
  --query "Stacks[0].Outputs[?OutputKey=='FirewallArn'].OutputValue" --output text)

aws network-firewall describe-firewall \
  --firewall-arn "$FIREWALL_ARN" --region eu-west-1 \
  --query "FirewallStatus.Status"
```

Espera hasta que devuelva `"READY"`. Luego:

```bash
ENDPOINT_ID=$(aws network-firewall describe-firewall \
  --firewall-arn "$FIREWALL_ARN" --region eu-west-1 \
  --query "FirewallStatus.SyncStates.\"eu-west-1a\".Attachment.EndpointId" --output text)

PROTECTED_RT=$(aws cloudformation describe-stacks \
  --stack-name Modulo9-Practica5-NFW --region eu-west-1 \
  --query "Stacks[0].Outputs[?OutputKey=='SubnetProtegidaRouteTableId'].OutputValue" --output text)

IGW_RT=$(aws cloudformation describe-stacks \
  --stack-name Modulo9-Practica5-NFW --region eu-west-1 \
  --query "Stacks[0].Outputs[?OutputKey=='IGWRouteTableId'].OutputValue" --output text)

aws ec2 create-route --route-table-id "$PROTECTED_RT" \
  --destination-cidr-block 0.0.0.0/0 --vpc-endpoint-id "$ENDPOINT_ID" --region eu-west-1

aws ec2 create-route --route-table-id "$IGW_RT" \
  --destination-cidr-block 10.150.1.0/24 --vpc-endpoint-id "$ENDPOINT_ID" --region eu-west-1
```

## Paso 3: Verifica el estado del firewall

```bash
aws network-firewall describe-firewall \
  --firewall-arn "$FIREWALL_ARN" --region eu-west-1 \
  --query "FirewallStatus.{Status:Status,ConfigSync:ConfigurationSyncStateSummary}"
```

## Paso 4: Conéctate a la instancia de prueba

```bash
INSTANCE_ID=$(aws cloudformation describe-stacks \
  --stack-name Modulo9-Practica5-NFW --region eu-west-1 \
  --query "Stacks[0].Outputs[?OutputKey=='InstanciaDePruebaId'].OutputValue" --output text)

aws ec2 reboot-instances --instance-ids "$INSTANCE_ID" --region eu-west-1
```

Espera 2-3 minutos y confirma que el agente está online:

```bash
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" --region eu-west-1
```

Cuando `PingStatus` sea `"Online"`:

```bash
aws ssm start-session --target "$INSTANCE_ID" --region eu-west-1
```

## Paso 5: Prueba 1 — tráfico permitido

Desde la sesión de Session Manager:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://aws.amazon.com
```

Debe devolver `200`.

## Paso 6: Prueba 2 — tráfico bloqueado

```bash
curl -s -o /dev/null -w "%{http_code}\n" --max-time 5 https://www.example.com
```

Debe fallar o quedarse en timeout.

## Paso 7: Consulta las alertas de Network Firewall

```bash
aws logs filter-log-events \
  --log-group-name /practica5/network-firewall \
  --region eu-west-1 \
  --filter-pattern "ALERT" \
  --query "events[].message" --output text
```

Busca en el resultado el campo `"alert"` con `"signature_id"` asociado a la regla de dominio, y el campo `"tls"` o `"http"` mostrando `example.com` como el host que disparó el bloqueo.

## Paso 8: Correlaciona con VPC Flow Logs

```bash
aws logs filter-log-events \
  --log-group-name /practica5/vpc-flow-logs \
  --region eu-west-1 \
  --filter-pattern "REJECT" \
  --query "events[].message" --output text
```

Cada línea tiene el formato `version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status`. Comprueba:

- **`action`**: si no aparece ningún `REJECT`, es el resultado esperado — el bloqueo lo hizo Network Firewall a nivel de dominio, no un Security Group/NACL a nivel de paquete.
- **`dstport`**: en las conexiones de prueba, verás tráfico hacia el puerto `443`.
- **`srcaddr`**: debe coincidir con la IP privada de tu instancia (`10.150.1.x`).

La evidencia real del bloqueo por dominio está en el log group `/practica5/network-firewall` del Paso 7, no en Flow Logs.

## Paso 9: Limpieza

```bash
aws ec2 delete-route --route-table-id "$PROTECTED_RT" --destination-cidr-block 0.0.0.0/0 --region eu-west-1
aws ec2 delete-route --route-table-id "$IGW_RT" --destination-cidr-block 10.150.1.0/24 --region eu-west-1

aws cloudformation delete-stack --stack-name Modulo9-Practica5-NFW --region eu-west-1
aws cloudformation wait stack-delete-complete --stack-name Modulo9-Practica5-NFW --region eu-west-1
```

💰 Network Firewall factura por hora de endpoint activo y por GB inspeccionado. Bórralo en cuanto termines.
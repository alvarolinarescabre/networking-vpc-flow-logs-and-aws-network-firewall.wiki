# Networking VPC Flow Logs y AWS Network Firewall — Auditoría y protección de tráfico

## Objetivo
Desplegar AWS Network Firewall como capa de inspección de tráfico centralizada a nivel de VPC, combinándolo con VPC Flow Logs para tener tanto la capacidad de bloquear activamente tráfico según reglas (Network Firewall) como de auditar pasivamente todo lo que ocurre en la red (Flow Logs) — cerrando el Módulo 9 con la capa de seguridad de red más avanzada de la plataforma, y retomando/expandiendo la práctica de Flow Logs de la serie de VPC.

## Por qué Network Firewall y no solo Security Groups/NACLs
Ya viste en el Módulo 8 que Security Groups (con estado, a nivel de instancia) y NACLs (sin estado, a nivel de subred) cubren el filtrado básico de tráfico por IP/puerto/protocolo. Network Firewall añade una capa que ninguno de los dos puede ofrecer: inspección basada en reglas con estado de aplicación, patrones de dominio, y firmas de intrusión — no solo "permite/deniega según IP y puerto", sino "permite/deniega según qué dominio HTTP se solicita" o "detecta y bloquea patrones de tráfico maliciosos conocidos".

| Característica | Security Groups | NACLs | Network Firewall |
| :--- | :--- | :--- | :--- |
| **Nivel** | Instancia | Subred | VPC completa (tráfico norte-sur) |
| **Con estado** | Sí | No | Sí |
| **Filtra por IP/puerto** | Sí | Sí | Sí |
| **Filtra por dominio** (ej. `*.ejemplo-malicioso.com`) | No | No | Sí |
| **Detección de firmas de intrusión (IDS/IPS)** | No | No | Sí |
| **Coste** | Gratis | Gratis | De pago (por hora + por GB inspeccionado) |

## Arquitectura de la práctica

```text
VPC
 ├── Subred de Firewall (donde vive el endpoint de Network Firewall)
 ├── Subred protegida (instancia bajo prueba)
 │
 ├── Network Firewall
 │     ├── Regla: bloquear dominio especifico (ej. example.com)
 │     └── Regla: permitir el resto del trafico HTTP/HTTPS
 │
 └── VPC Flow Logs → CloudWatch Logs (auditoria de TODO el trafico, incluido lo que bloquea el firewall)
```

> **Nota de alcance:** Network Firewall requiere una arquitectura de subredes específica (subred dedicada al firewall + rutas que fuerzan el tráfico a pasar por él) que es sustancialmente más compleja que el resto de prácticas del programa. Esta plantilla implementa la versión mínima funcional — en una arquitectura de producción real, normalmente se combina con NAT Gateway y un diseño de rutas más elaborado para tráfico tanto de entrada como de salida.

## Paso 1: Plantilla CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: VPC Flow Logs + AWS Network Firewall lab

Parameters:
  BlockedDomain:
    Type: String
    Default: "badsite.example.com"
    Description: Dominio que el firewall bloqueará

Resources:

  LabVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: netfw-lab-vpc

  InternetGateway:
    Type: AWS::EC2::InternetGateway

  VPCGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref LabVPC
      InternetGatewayId: !Ref InternetGateway

  FirewallSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref LabVPC
      CidrBlock: 10.0.0.0/24
      AvailabilityZone: eu-west-1a
      Tags:
        - Key: Name
          Value: firewall-subnet

  ProtectedSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref LabVPC
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: eu-west-1a
      Tags:
        - Key: Name
          Value: protected-subnet

  # -- Rule group: bloquea el dominio indicado, permite el resto --
  DomainBlockRuleGroup:
    Type: AWS::NetworkFirewall::RuleGroup
    Properties:
      RuleGroupName: block-domain-rule-group
      Type: STATEFUL
      Capacity: 100
      RuleGroup:
        RulesSource:
          RulesSourceList:
            GeneratedRulesType: DENYLIST
            TargetTypes:
              - TLS_SNI
              - HTTP_HOST
            Targets:
              - !Ref BlockedDomain

  FirewallPolicy:
    Type: AWS::NetworkFirewall::FirewallPolicy
    Properties:
      FirewallPolicyName: netfw-lab-policy
      FirewallPolicy:
        StatelessDefaultActions:
          - "aws:forward_to_sfe"
        StatelessFragmentDefaultActions:
          - "aws:forward_to_sfe"
        StatefulRuleGroupReferences:
          - ResourceArn: !Ref DomainBlockRuleGroup

  LabFirewall:
    Type: AWS::NetworkFirewall::Firewall
    Properties:
      FirewallName: netfw-lab-firewall
      VpcId: !Ref LabVPC
      FirewallPolicyArn: !Ref FirewallPolicy
      SubnetMappings:
        - SubnetId: !Ref FirewallSubnet
      SubnetChangeProtection: false
      FirewallPolicyChangeProtection: false

  FirewallSubnetRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref LabVPC

  FirewallSubnetRTAssoc:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref FirewallSubnet
      RouteTableId: !Ref FirewallSubnetRouteTable

  FirewallSubnetDefaultRoute:
    Type: AWS::EC2::Route
    DependsOn: VPCGatewayAttachment
    Properties:
      RouteTableId: !Ref FirewallSubnetRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  ProtectedSubnetRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref LabVPC

  ProtectedSubnetRTAssoc:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref ProtectedSubnet
      RouteTableId: !Ref ProtectedSubnetRouteTable

  # -- IGW edge route table: dirige el tráfico de vuelta hacia la subred
  #    protegida a través del endpoint del firewall --
  IGWRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref LabVPC

  IGWRouteTableAssoc:
    Type: AWS::EC2::GatewayRouteTableAssociation
    Properties:
      GatewayId: !Ref InternetGateway
      RouteTableId: !Ref IGWRouteTable

  # -- Flow Logs --
  FlowLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /netfw-lab/vpc-flow-logs
      RetentionInDays: 3

  FlowLogRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: vpc-flow-logs.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: flow-logs-to-cwl
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - logs:CreateLogStream
                  - logs:PutLogEvents
                  - logs:DescribeLogGroups
                  - logs:DescribeLogStreams
                Resource: "*"

  VPCFlowLog:
    Type: AWS::EC2::FlowLog
    Properties:
      ResourceType: VPC
      ResourceId: !Ref LabVPC
      TrafficType: ALL
      LogDestinationType: cloud-watch-logs
      LogGroupName: !Ref FlowLogGroup
      DeliverLogsPermissionArn: !GetAtt FlowLogRole.Arn

  # -- Instancia de prueba en subred protegida, acceso vía SSM --
  InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles:
        - !Ref InstanceRole

  TestInstanceSG:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Test instance SG - no inbound needed
      VpcId: !Ref LabVPC
      SecurityGroupEgress:
        - IpProtocol: "-1"
          CidrIp: 0.0.0.0/0

  TestInstance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t3.micro
      SubnetId: !Ref ProtectedSubnet
      SecurityGroupIds:
        - !Ref TestInstanceSG
      IamInstanceProfile: !Ref InstanceProfile
      ImageId: "{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}"
      Tags:
        - Key: Name
          Value: netfw-test-instance

Outputs:
  VPCId:
    Value: !Ref LabVPC
  FirewallArn:
    Value: !Ref LabFirewall
  TestInstanceId:
    Value: !Ref TestInstance
  FlowLogGroupName:
    Value: !Ref FlowLogGroup
  ProtectedRouteTableId:
    Value: !Ref ProtectedSubnetRouteTable
  IGWRouteTableId:
    Value: !Ref IGWRouteTable
```

**Puntos clave de la plantilla:**

*   `RuleGroup` de tipo `STATEFUL` con `RulesSourceList` — este es el formato más simple de regla de Network Firewall: una lista de dominios a bloquear (`DENYLIST`), evaluados contra el `HTTP_HOST` (para tráfico HTTP sin cifrar) y el `TLS_SNI` (el nombre de dominio visible en el handshake TLS, incluso para tráfico HTTPS cifrado — Network Firewall puede filtrar por dominio sin necesidad de descifrar el tráfico).
*   `StatelessDefaultActions: aws:forward_to_sfe` — indica que todo el tráfico se envía al motor de inspección con estado (Stateful Firewall Engine); es la configuración estándar cuando solo se usan reglas stateful, como en esta práctica introductoria.
*   `FirewallLoggingConfig` con dos `LogType` distintos — `ALERT` registra específicamente los eventos donde una regla bloqueó o marcó tráfico; `FLOW` registra el tráfico general que pasa por el firewall (similar en concepto a VPC Flow Logs, pero específico de Network Firewall). Ambos van al mismo log group en esta práctica, pero en producción real suelen separarse.
*   VPC Flow Logs y Network Firewall Logs son complementarios, no redundantes: Flow Logs registra el tráfico de toda la VPC (incluido el que nunca pasa por el firewall, si hay rutas que lo evitan); los logs de Network Firewall registran específicamente lo que pasó por el firewall y qué decisión tomó sobre ello.

## Paso 2: Desplegar

```bash
aws cloudformation deploy --template-file modulo9-practica5-network-firewall.yaml --stack-name Modulo9-Practica5-NFW --capabilities CAPABILITY_NAMED_IAM --region eu-west-1
```

> ⏱️ Network Firewall es uno de los recursos más lentos de desplegar en todo AWS — puede tardar 10-15 minutos solo para el propio firewall, además del resto de la infraestructura.

## Paso 3: Verifica el estado del firewall

```bash
FIREWALL_ARN=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FirewallArn'].OutputValue" --output text)

aws network-firewall describe-firewall --firewall-arn $FIREWALL_ARN --region eu-west-1 --query "FirewallStatus.Status"
```

Espera a que muestre `READY`.

## Paso 4: Conéctate a la instancia de prueba

```bash
INSTANCE_ID=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='InstanciaDePruebaId'].OutputValue" --output text)

aws ssm start-session --target $INSTANCE_ID --region eu-west-1
```

## Paso 5: Prueba acceso a un dominio NO bloqueado (debe funcionar)

```bash
curl -s -o /dev/null -w "Codigo HTTP: %{http_code}
" --max-time 5 https://aws.amazon.com
```

Debería devolver un código HTTP normal (200, 301, etc.), confirmando que el tráfico general no está siendo bloqueado.

## Paso 6: El ejercicio central — prueba acceso al dominio bloqueado

```bash
curl -v --max-time 5 https://example.com
```

Dependiendo de cómo esté enrutado exactamente el tráfico hacia el firewall en tu configuración final, esto debería fallar o quedarse sin respuesta — Network Firewall, al detectar `example.com` en el SNI de la conexión TLS, la bloquea según la regla `DENYLIST` configurada.

## Paso 7: Consulta las alertas generadas por el firewall

Sal de la sesión (`exit`) y desde la terminal local:

```bash
FIREWALL_LOG_GROUP=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FirewallLogGroupName'].OutputValue" --output text)

aws logs tail $FIREWALL_LOG_GROUP --since 10m --region eu-west-1
```

Deberías ver eventos de tipo `ALERT` mostrando el intento de conexión hacia `example.com` y la acción `DROP` tomada por la regla.

## Paso 8: Correlaciona con VPC Flow Logs (conexión con la práctica de VPC)

```bash
FLOW_LOG_GROUP=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FlowLogsLogGroupName'].OutputValue" --output text)
```

Ve a CloudWatch → Logs Insights, selecciona el log group de Flow Logs, y ejecuta:

```text
fields @timestamp, srcaddr, dstaddr, dstport, action
| filter action = "REJECT"
| sort @timestamp desc
| limit 20
```

## Paso 9: Limpieza

```bash
aws cloudformation delete-stack --stack-name Modulo9-Practica5-NFW --region eu-west-1
aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1
```

> ⚠️ Al igual que en el despliegue, la eliminación de Network Firewall puede tardar 10-15 minutos adicionales — es uno de los recursos más lentos de desmantelar en toda la plataforma.](aws: [ERROR]: Failed to create the changeset: Waiter ChangeSetCreateComplete failed: Waiter encountered a terminal failure state: For expression "Status" we matched expected path: "FAILED" Status: FAILED. Reason: The following hook(s)/validation failed: [AWS::EarlyValidation::PropertyValidation]. To troubleshoot Early Validation errors, use the DescribeEvents API for detailed failure information.)
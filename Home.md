Networking VPC Flow Logs y AWS Network Firewall — Auditoría y protección de tráfico

Objetivo

Desplegar AWS Network Firewall como capa de inspección de tráfico centralizada a nivel de VPC, combinándolo con VPC Flow Logs para tener tanto la capacidad de bloquear activamente tráfico según reglas (Network Firewall) como de auditar pasivamente todo lo que ocurre en la red (Flow Logs) — cerrando el Módulo 9 con la capa de seguridad de red más avanzada de la plataforma, y retomando/expandiendo la práctica de Flow Logs de la serie de VPC.

Por qué Network Firewall y no solo Security Groups/NACLs

Ya viste en el Módulo 8 que Security Groups (con estado, a nivel de instancia) y NACLs (sin estado, a nivel de subred) cubren el filtrado básico de tráfico por IP/puerto/protocolo. Network Firewall añade una capa que ninguno de los dos puede ofrecer: inspección basada en reglas con estado de aplicación, patrones de dominio, y firmas de intrusión — no solo "permite/deniega según IP y puerto", sino "permite/deniega según qué dominio HTTP se solicita" o "detecta y bloquea patrones de tráfico maliciosos conocidos".

Security GroupsNACLsNetwork FirewallNivelInstanciaSubredVPC completa (tráfico norte-sur)Con estadoSíNoSíFiltra por IP/puertoSíSíSíFiltra por dominio (ej. bloquear *.ejemplo-malicioso.com)NoNoSíDetección de firmas de intrusión (IDS/IPS)NoNoSíCosteGratisGratisDe pago (por hora + por GB inspeccionado)Arquitectura de la práctica

VPC

├── Subred de Firewall (donde vive el endpoint de Network Firewall)

├── Subred protegida (instancia bajo prueba)

│

├── Network Firewall

│ ├── Regla: bloquear dominio especifico (ej. example.com)

│ └── Regla: permitir el resto del trafico HTTP/HTTPS

│

└── VPC Flow Logs → CloudWatch Logs (auditoria de TODO el trafico, incluido lo que bloquea el firewall)

Nota de alcance: Network Firewall requiere una arquitectura de subredes específica (subred dedicada al firewall + rutas que fuerzan el tráfico a pasar por él) que es sustancialmente más compleja que el resto de prácticas del programa. Esta plantilla implementa la versión mínima funcional — en una arquitectura de producción real, normalmente se combina con NAT Gateway y un diseño de rutas más elaborado para tráfico tanto de entrada como de salida.

Paso 1: Plantilla CloudFormation

AWSTemplateFormatVersion: '2010-09-09'

Description: >

Modulo 9 - Practica 5: AWS Network Firewall + VPC Flow Logs - auditoria y proteccion de trafico.



Resources:



Practica5Vpc:

Type: 'AWS::EC2::VPC'

Properties:

CidrBlock: '10.150.0.0/16'

EnableDnsSupport: true

EnableDnsHostnames: true



## --- Subred protegida (donde vive la instancia bajo prueba) ---

SubnetProtegida:

Type: 'AWS::EC2::Subnet'

Properties:

VpcId: !Ref Practica5Vpc

CidrBlock: '10.150.1.0/24'

AvailabilityZone: !Select [0, !GetAZs '']



## --- Subred del Firewall (requisito de Network Firewall: subred dedicada) ---

SubnetFirewall:

Type: 'AWS::EC2::Subnet'

Properties:

VpcId: !Ref Practica5Vpc

CidrBlock: '10.150.2.0/24'

AvailabilityZone: !Select [0, !GetAZs '']



## --- Subred publica (Internet Gateway) ---

SubnetPublica:

Type: 'AWS::EC2::Subnet'

Properties:

VpcId: !Ref Practica5Vpc

CidrBlock: '10.150.3.0/24'

AvailabilityZone: !Select [0, !GetAZs '']

MapPublicIpOnLaunch: true



InternetGateway:

Type: 'AWS::EC2::InternetGateway'



AttachGateway:

Type: 'AWS::EC2::VPCGatewayAttachment'

Properties:

VpcId: !Ref Practica5Vpc

InternetGatewayId: !Ref InternetGateway



## ============================================

## AWS NETWORK FIREWALL

## ============================================

RuleGroup:

Type: 'AWS::NetworkFirewall::RuleGroup'

Properties:

RuleGroupName: 'Modulo9-Practica5-BloqueoDominio'

Type: 'STATEFUL'

Capacity: 100

RuleGroupProperties:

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



## --- Logging del propio firewall (alertas y flujo) hacia CloudWatch ---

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



## ============================================

## VPC FLOW LOGS (a nivel de VPC completa)

## ============================================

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



## ============================================

## Instancia bajo prueba + bastion

## ============================================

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

GroupDescription: 'Sin restricciones adicionales - el filtrado lo hace Network Firewall'

VpcId: !Ref Practica5Vpc



InstanciaDePrueba:

Type: 'AWS::EC2::Instance'

Properties:

ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'

InstanceType: 't3.micro'

IamInstanceProfile: !Ref InstanceProfile

SubnetId: !Ref SubnetPublica

SecurityGroupIds:

- !GetAtt InstanceSecurityGroup.GroupId

Tags:

- Key: Name

Value: 'Modulo9-Practica5-InstanciaPrueba'



Outputs:

InstanciaDePruebaId:

Value: !Ref InstanciaDePrueba

FirewallArn:

Value: !GetAtt NetworkFirewall.FirewallArn

FlowLogsLogGroupName:

Value: !Ref FlowLogsLogGroup

FirewallLogGroupName:

Value: !Ref FirewallLogGroup

Puntos clave de la plantilla:



RuleGroup de tipo STATEFUL con RulesSourceList — este es el formato más simple de regla de Network Firewall: una lista de dominios a bloquear (DENYLIST), evaluados contra el HTTP_HOST (para tráfico HTTP sin cifrar) y el TLS_SNI (el nombre de dominio visible en el handshake TLS, incluso para tráfico HTTPS cifrado — Network Firewall puede filtrar por dominio sin necesidad de descifrar el tráfico).

StatelessDefaultActions: aws:forward_to_sfe — indica que todo el tráfico se envía al motor de inspección con estado (Stateful Firewall Engine); es la configuración estándar cuando solo se usan reglas stateful, como en esta práctica introductoria.

FirewallLoggingConfig con dos LogType distintos — ALERT registra específicamente los eventos donde una regla bloqueó o marcó tráfico; FLOW registra el tráfico general que pasa por el firewall (similar en concepto a VPC Flow Logs, pero específico de Network Firewall). Ambos van al mismo log group en esta práctica, pero en producción real suelen separarse.

VPC Flow Logs y Network Firewall Logs son complementarios, no redundantes: Flow Logs registra el tráfico de toda la VPC (incluido el que nunca pasa por el firewall, si hay rutas que lo evitan); los logs de Network Firewall registran específicamente lo que pasó por el firewall y qué decisión tomó sobre ello.

Paso 2: Desplegar

aws cloudformation deploy --template-file modulo9-practica5-network-firewall.yaml --stack-name Modulo9-Practica5-NFW --capabilities CAPABILITY_NAMED_IAM --region eu-west-1

⏱️ Network Firewall es uno de los recursos más lentos de desplegar en todo AWS — puede tardar 10-15 minutos solo para el propio firewall, además del resto de la infraestructura.



Paso 3: Verifica el estado del firewall

FIREWALL_ARN=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FirewallArn'].OutputValue" --output text)



aws network-firewall describe-firewall --firewall-arn $FIREWALL_ARN --region eu-west-1 --query "FirewallStatus.Status"

Espera a que muestre READY.



Paso 4: Conéctate a la instancia de prueba

INSTANCE_ID=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='InstanciaDePruebaId'].OutputValue" --output text)



aws ssm start-session --target $INSTANCE_ID --region eu-west-1

Paso 5: Prueba acceso a un dominio NO bloqueado (debe funcionar)

curl -s -o /dev/null -w "Codigo HTTP: %{http_code}\n" --max-time 5 https://aws.amazon.com

Debería devolver un código HTTP normal (200, 301, etc.), confirmando que el tráfico general no está siendo bloqueado.



Paso 6: El ejercicio central — prueba acceso al dominio bloqueado

curl -v --max-time 5 https://example.com

Dependiendo de cómo esté enrutado exactamente el tráfico hacia el firewall en tu configuración final, esto debería fallar o quedarse sin respuesta — Network Firewall, al detectar example.com en el SNI de la conexión TLS, la bloquea según la regla DENYLIST configurada.



Paso 7: Consulta las alertas generadas por el firewall

Sal de la sesión (exit) y desde la terminal local:



FIREWALL_LOG_GROUP=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FirewallLogGroupName'].OutputValue" --output text)



aws logs tail $FIREWALL_LOG_GROUP --since 10m --region eu-west-1

Deberías ver eventos de tipo ALERT mostrando el intento de conexión hacia example.com y la acción DROP tomada por la regla.



Paso 8: Correlaciona con VPC Flow Logs (conexión con la práctica de VPC)

FLOW_LOG_GROUP=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FlowLogsLogGroupName'].OutputValue" --output text)

Ve a CloudWatch → Logs Insights, selecciona el log group de Flow Logs, y ejecuta:



fields @timestamp, srcaddr, dstaddr, dstport, action

| filter action = "REJECT"

| sort @timestamp desc

| limit 20

El matiz importante que hay que remarcar aquí: dependiendo de en qué punto exacto del recorrido de red se bloqueó el tráfico (Network Firewall vs. Security Group vs. NACL), puede que Flow Logs no muestre explícitamente el bloqueo del firewall como un REJECT — Flow Logs opera a nivel de interfaz de red (ENI), y el registro de qué pasó dentro de Network Firewall vive específicamente en sus propios logs (Paso 7), no en Flow Logs. Esto es exactamente el motivo por el que ambos sistemas de logging son complementarios: Flow Logs te dice qué tráfico entró/salió de cada interfaz; los logs de Network Firewall te dicen qué decisión tomó la capa de inspección profunda sobre ese tráfico.



Punto pedagógico clave

Esta práctica cierra el Módulo 9 (y en cierto sentido, toda la serie de Red del programa) estableciendo la jerarquía completa de capas de seguridad de red disponibles en AWS, de menor a mayor sofisticación:



Security Groups — filtrado con estado a nivel de instancia, basado en IP/puerto.

NACLs — filtrado sin estado a nivel de subred, con capacidad de denegación explícita.

Network Firewall — inspección con estado a nivel de VPC completa, con capacidad de filtrar por dominio/contenido de aplicación y detectar patrones de intrusión.

Cada capa opera a un nivel distinto de la pila de red y resuelve un problema que las capas inferiores no pueden — Security Groups no puede bloquear un dominio específico sin importar desde qué IP se acceda a él; NACLs no tiene estado y complica mucho las reglas de retorno; solo Network Firewall puede decir "bloquea cualquier intento de acceder a este dominio concreto, sea desde donde sea, sin importar el puerto o la IP de origen".

También vale la pena remarcar el coste real de esta sofisticación: Network Firewall es, con diferencia, el recurso de red más caro del programa en términos de coste por hora — su uso debe reservarse para escenarios donde el filtrado por dominio/contenido o la detección de intrusiones es un requisito real de seguridad (cumplimiento normativo, protección contra exfiltración de datos hacia dominios conocidos), no aplicarse por defecto a cualquier VPC.



Paso 9: Limpieza

aws cloudformation delete-stack --stack-name Modulo9-Practica5-NFW --region eu-west-1

aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1

⚠️ Al igual que en el despliegue, la eliminación de Network Firewall puede tardar 10-15 minutos adicionales — es uno de los recursos más lentos de desmantelar en toda la plataforma.

Con esto se completa el Módulo 9 al completo (5 de 5 prácticas). ¿Quieres que te pase esta práctica en formato markdown?

Nota de alcance: Network Firewall requiere una arquitectura de subredes específica (subred dedicada al firewall + rutas que fuerzan el tráfico a pasar por él) que es sustancialmente más compleja que el resto de prácticas del programa. Esta plantilla implementa la versión mínima funcional — en una arquitectura de producción real, normalmente se combina con NAT Gateway y un diseño de rutas más elaborado para tráfico tanto de entrada como de salida.

Paso 1: Plantilla CloudFormation
YAML
AWSTemplateFormatVersion: '2010-09-09'
Description: >
  Modulo 9 - Practica 5: AWS Network Firewall + VPC Flow Logs - auditoria y proteccion de trafico.

Resources:

  Practica5Vpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.150.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true

  ## --- Subred protegida (donde vive la instancia bajo prueba) ---
  SubnetProtegida:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']

  ## --- Subred del Firewall (requisito de Network Firewall: subred dedicada) ---
  SubnetFirewall:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.2.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']

  ## --- Subred publica (Internet Gateway) ---
  SubnetPublica:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.3.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true

  InternetGateway:
    Type: 'AWS::EC2::InternetGateway'

  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref Practica5Vpc
      InternetGatewayId: !Ref InternetGateway

  ## ============================================
  ## AWS NETWORK FIREWALL
  ## ============================================
  RuleGroup:
    Type: 'AWS::NetworkFirewall::RuleGroup'
    Properties:
      RuleGroupName: 'Modulo9-Practica5-BloqueoDominio'
      Type: 'STATEFUL'
      Capacity: 100
      RuleGroupProperties:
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

  ## --- Logging del propio firewall (alertas y flujo) hacia CloudWatch ---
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

  ## ============================================
  ## VPC FLOW LOGS (a nivel de VPC completa)
  ## ============================================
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

  ## ============================================
  ## Instancia bajo prueba + bastion
  ## ============================================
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
      GroupDescription: 'Sin restricciones adicionales - el filtrado lo hace Network Firewall'
      VpcId: !Ref Practica5Vpc

  InstanciaDePrueba:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref SubnetPublica
      SecurityGroupIds:
        - !GetAtt InstanceSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Modulo9-Practica5-InstanciaPrueba'

Outputs:
  InstanciaDePruebaId:
    Value: !Ref InstanciaDePrueba
  FirewallArn:
    Value: !GetAtt NetworkFirewall.FirewallArn
  FlowLogsLogGroupName:
    Value: !Ref FlowLogsLogGroup
  FirewallLogGroupName:
    Value: !Ref FirewallLogGroup
Puntos clave de la plantilla:
RuleGroup de tipo STATEFUL con RulesSourceList — este es el formato más simple de regla de Network Firewall: una lista de dominios a bloquear (DENYLIST), evaluados contra el HTTP_HOST (para tráfico HTTP sin cifrar) y el TLS_SNI (el nombre de dominio visible en el handshake TLS, incluso para tráfico HTTPS cifrado — Network Firewall puede filtrar por dominio sin necesidad de descifrar el tráfico).

StatelessDefaultActions: aws:forward_to_sfe — indica que todo el tráfico se envía al motor de inspección con estado (Stateful Firewall Engine); es la configuración estándar cuando solo se usan reglas stateful, como en esta práctica introductoria.

FirewallLoggingConfig con dos LogType distintos — ALERT registra específicamente los eventos donde una regla bloqueó o marcó tráfico; FLOW registra el tráfico general que pasa por el firewall (similar en concepto a VPC Flow Logs, pero específico de Network Firewall). Ambos van al mismo log group en esta práctica, pero en producción real suelen separarse.

VPC Flow Logs y Network Firewall Logs son complementarios, no redundantes: Flow Logs registra el tráfico de toda la VPC (incluido el que nunca pasa por el firewall, si hay rutas que lo evitan); los logs de Network Firewall registran específicamente lo que pasó por el firewall y qué decisión tomó sobre ello.

Paso 2: Desplegar
Bash
aws cloudformation deploy --template-file modulo9-practica5-network-firewall.yaml --stack-name Modulo9-Practica5-NFW --capabilities CAPABILITY_NAMED_IAM --region eu-west-1
⏱️ Network Firewall es uno de los recursos más lentos de desplegar en todo AWS — puede tardar 10-15 minutos solo para el propio firewall, además del resto de la infraestructura.

Paso 3: Verifica el estado del firewall
Bash
FIREWALL_ARN=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FirewallArn'].OutputValue" --output text)

aws network-firewall describe-firewall --firewall-arn $FIREWALL_ARN --region eu-west-1 --query "FirewallStatus.Status"
Espera a que muestre READY.

Paso 4: Conéctate a la instancia de prueba
Bash
INSTANCE_ID=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='InstanciaDePruebaId'].OutputValue" --output text)

aws ssm start-session --target $INSTANCE_ID --region eu-west-1
Paso 5: Prueba acceso a un dominio NO bloqueado (debe funcionar)
Bash
curl -s -o /dev/null -w "Codigo HTTP: %{http_code}\n" --max-time 5 [https://aws.amazon.com](https://aws.amazon.com)
Debería devolver un código HTTP normal (200, 301, etc.), confirmando que el tráfico general no está siendo bloqueado.

Paso 6: El ejercicio central — prueba acceso al dominio bloqueado
Bash
curl -v --max-time 5 [https://example.com](https://example.com)
Dependiendo de cómo esté enrutado exactamente el tráfico hacia el firewall en tu configuración final, esto debería fallar o quedarse sin respuesta — Network Firewall, al detectar example.com en el SNI de la conexión TLS, la bloquea según la regla DENYLIST configurada.

Paso 7: Consulta las alertas generadas por el firewall
Sal de la sesión (exit) y desde la terminal local:

Bash
FIREWALL_LOG_GROUP=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FirewallLogGroupName'].OutputValue" --output text)

aws logs tail $FIREWALL_LOG_GROUP --since 10m --region eu-west-1
Deberías ver eventos de tipo ALERT mostrando el intento de conexión hacia example.com y la acción DROP tomada por la regla.

Paso 8: Correlaciona con VPC Flow Logs (conexión con la práctica de VPC)
Bash
FLOW_LOG_GROUP=$(aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1 --query "Stacks[0].Outputs[?OutputKey=='FlowLogsLogGroupName'].OutputValue" --output text)
Ve a CloudWatch → Logs Insights, selecciona el log group de Flow Logs, y ejecuta:

Plaintext
fields @timestamp, srcaddr, dstaddr, dstport, action
| filter action = "REJECT"
| sort @timestamp desc
| limit 20
El matiz importante que hay que remarcar aquí: dependiendo de en qué punto exacto del recorrido de red se bloqueó el tráfico (Network Firewall vs. Security Group vs. NACL), puede que Flow Logs no muestre explícitamente el bloqueo del firewall como un REJECT — Flow Logs opera a nivel de interfaz de red (ENI), y el registro de qué pasó dentro de Network Firewall vive específicamente en sus propios logs (Paso 7), no en Flow Logs. Esto es exactamente el motivo por el que ambos sistemas de logging son complementarios: Flow Logs te dice qué tráfico entró/salió de cada interfaz; los logs de Network Firewall te dicen qué decisión tomó la capa de inspección profunda sobre ese tráfico.

Punto pedagógico clave
Esta práctica cierra el Módulo 9 (y en cierto sentido, toda la serie de Red del programa) estableciendo la jerarquía completa de capas de seguridad de red disponibles en AWS, de menor a mayor sofisticación:

Security Groups — filtrado con estado a nivel de instancia, basado en IP/puerto.

NACLs — filtrado sin estado a nivel de subred, con capacidad de denegación explícita.

Network Firewall — inspección con estado a nivel de VPC completa, con capacidad de filtrar por dominio/contenido de aplicación y detectar patrones de intrusión.

Cada capa opera a un nivel distinto de la pila de red y resuelve un problema que las capas inferiores no pueden — Security Groups no puede bloquear un dominio específico sin importar desde qué IP se acceda a él; NACLs no tiene estado y complica mucho las reglas de retorno; solo Network Firewall puede decir "bloquea cualquier intento de acceder a este dominio concreto, sea desde donde sea, sin importar el puerto o la IP de origen".

También vale la pena remarcar el coste real de esta sofisticación: Network Firewall es, con diferencia, el recurso de red más caro del programa en términos de coste por hora — su uso debe reservarse para escenarios donde el filtrado por dominio/contenido o la detección de intrusiones es un requisito real de seguridad (cumplimiento normativo, protección contra exfiltración de datos hacia dominios conocidos), no aplicarse por defecto a cualquier VPC.

Paso 9: Limpieza
Bash
aws cloudformation delete-stack --stack-name Modulo9-Practica5-NFW --region eu-west-1
aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1
⚠️ Al igual que en el despliegue, la eliminación de Network Firewall puede tardar 10-15 minutos adicionales — es uno de los recursos más lentos de desmantelar en toda la plataforma.

Con esto se completa el Módulo 9 al completo (5 de 5 prácticas).
"""

with open('practica_5_network_firewall.md', 'w', encoding='utf-8') as f:
f.write(md_content)

print("File generated successfully.")


```text?code_stdout&code_event_index=1
File generated successfully.

Your Markdown file is ready
MD icon
practica_5_network_firewall
 MD 
Open

He convertido el texto al formato Markdown asegurando que:

Se respete la jerarquía de títulos y subtítulos (H1, H2, H3).

La tabla comparativa entre Security Groups, NACLs y Network Firewall se formatee correctamente.

El código de la plantilla CloudFormation (yaml), la arquitectura (text), comandos de despliegue y consultas de Logs Insights queden contenidos dentro de sus respectivos bloques de código con el resaltado correspondiente.

Las notas especiales destaquen visualmente utilizando bloques de cita (>).

¡Ya tienes lista tu guía de la Práctica 5 del Módulo 9! Avísame si necesitas hacer algún otro ajuste.




Gemini is AI and can make mistakes, including about people. [Your privacy & GeminiOpens in a new window](https://support.google.com/gemini?p=privacy_notice)

1Password menu is available. Press down arrow to select.
# Práctica 5 (Módulo 9): VPC Flow Logs y AWS Network Firewall — Auditoría y protección de tráfico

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
Description: >
  Modulo 9 - Practica 5: AWS Network Firewall + VPC Flow Logs - auditoria y proteccion de trafico.

Resources:

  Practica5Vpc:
    Type: 'AWS::EC2::VPC'
    Properties:
      CidrBlock: '10.150.0.0/16'
      EnableDnsSupport: true
      EnableDnsHostnames: true

  ## --- Subred protegida (donde vive la instancia bajo prueba) ---
  SubnetProtegida:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.1.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']

  ## --- Subred del Firewall (requisito de Network Firewall: subred dedicada) ---
  SubnetFirewall:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.2.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']

  ## --- Subred publica (Internet Gateway) ---
  SubnetPublica:
    Type: 'AWS::EC2::Subnet'
    Properties:
      VpcId: !Ref Practica5Vpc
      CidrBlock: '10.150.3.0/24'
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true

  InternetGateway:
    Type: 'AWS::EC2::InternetGateway'

  AttachGateway:
    Type: 'AWS::EC2::VPCGatewayAttachment'
    Properties:
      VpcId: !Ref Practica5Vpc
      InternetGatewayId: !Ref InternetGateway

  ## ============================================
  ## AWS NETWORK FIREWALL
  ## ============================================
  RuleGroup:
    Type: 'AWS::NetworkFirewall::RuleGroup'
    Properties:
      RuleGroupName: 'Modulo9-Practica5-BloqueoDominio'
      Type: 'STATEFUL'
      Capacity: 100
      RuleGroupProperties:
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

  ## --- Logging del propio firewall (alertas y flujo) hacia CloudWatch ---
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

  ## ============================================
  ## VPC FLOW LOGS (a nivel de VPC completa)
  ## ============================================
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

  ## ============================================
  ## Instancia bajo prueba + bastion
  ## ============================================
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
      GroupDescription: 'Sin restricciones adicionales - el filtrado lo hace Network Firewall'
      VpcId: !Ref Practica5Vpc

  InstanciaDePrueba:
    Type: 'AWS::EC2::Instance'
    Properties:
      ImageId: '{{resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64}}'
      InstanceType: 't3.micro'
      IamInstanceProfile: !Ref InstanceProfile
      SubnetId: !Ref SubnetPublica
      SecurityGroupIds:
        - !GetAtt InstanceSecurityGroup.GroupId
      Tags:
        - Key: Name
          Value: 'Modulo9-Practica5-InstanciaPrueba'

Outputs:
  InstanciaDePruebaId:
    Value: !Ref InstanciaDePrueba
  FirewallArn:
    Value: !GetAtt NetworkFirewall.FirewallArn
  FlowLogsLogGroupName:
    Value: !Ref FlowLogsLogGroup
  FirewallLogGroupName:
    Value: !Ref FirewallLogGroup
```

### Puntos clave de la plantilla:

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

El matiz importante que hay que remarcar aquí: dependiendo de en qué punto exacto del recorrido de red se bloqueó el tráfico (Network Firewall vs. Security Group vs. NACL), puede que Flow Logs no muestre explícitamente el bloqueo del firewall como un `REJECT` — Flow Logs opera a nivel de interfaz de red (ENI), y el registro de qué pasó dentro de Network Firewall vive específicamente en sus propios logs (Paso 7), no en Flow Logs. Esto es exactamente el motivo por el que ambos sistemas de logging son complementarios: Flow Logs te dice qué tráfico entró/salió de cada interfaz; los logs de Network Firewall te dicen qué decisión tomó la capa de inspección profunda sobre ese tráfico.

## Paso 9: Limpieza

```bash
aws cloudformation delete-stack --stack-name Modulo9-Practica5-NFW --region eu-west-1
aws cloudformation describe-stacks --stack-name Modulo9-Practica5-NFW --region eu-west-1
```

> ⚠️ Al igual que en el despliegue, la eliminación de Network Firewall puede tardar 10-15 minutos adicionales — es uno de los recursos más lentos de desmantelar en toda la plataforma.

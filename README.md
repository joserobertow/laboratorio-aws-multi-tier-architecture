# Laboratório AWS — Arquitetura Multi-Tier

Projeto de aprendizado prático sobre construção de uma **arquitetura multi-tier** na AWS, integrando rede, aplicação e banco de dados com alta disponibilidade. O laboratório utiliza **AWS CloudFormation**, **Amazon Aurora (RDS)**, **Amazon EFS**, **Application Load Balancer** e **Auto Scaling** para implantar uma aplicação WordPress escalável.

> Este repositório documenta minha prática de estudo. Foi escrito com minhas próprias palavras e não reproduz conteúdo protegido do material original. Os prints incluídos são evidências da execução do laboratório e foram revisados antes da publicação.

## Objetivos

- Implantar uma rede virtual distribuída em múltiplas Zonas de Disponibilidade usando **CloudFormation**.
- Provisionar um banco de dados relacional gerenciado e altamente disponível com **Amazon Aurora**.
- Criar uma camada de armazenamento compartilhada com **Amazon EFS** para a camada de aplicação.
- Configurar um **Application Load Balancer** para distribuir tráfego na camada web.
- Criar servidores de aplicação escaláveis com **EC2 Auto Scaling** e validar a aplicação WordPress.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Multi-tier architecture** | Separação entre rede, aplicação e banco de dados |
| **Alta disponibilidade** | Recursos distribuídos em múltiplas AZs |
| **Infrastructure as Code** | Provisionamento de rede e launch template via CloudFormation |
| **Banco gerenciado** | Cluster Aurora MySQL com instância writer e réplica |
| **Armazenamento compartilhado** | EFS montado nas sub-redes de aplicação |
| **Escalabilidade** | Auto Scaling Group com políticas e health checks |
| **Balanceamento de carga** | Application Load Balancer com target group e health check |

## Cenário

A aplicação WordPress é implantada sobre uma VPC com sub-redes públicas, privadas de aplicação e privadas de banco de dados. O tráfego entra pela internet, passa pelo Application Load Balancer nas sub-redes públicas e é encaminhado para instâncias EC2 no Auto Scaling Group nas sub-redes privadas de aplicação. As instâncias compartilham conteúdo pelo Amazon EFS e persistem dados no cluster Amazon Aurora Multi-AZ.

## Arquitetura

### Visão geral do laboratório

![Visão geral da arquitetura multi-tier](images/01-cenario-laboratorio.png)

### Tarefa 1 — Rede com CloudFormation

![Arquitetura da tarefa 1 - rede](images/02-tarefa1-cenario.png)

### Tarefa 2 — Banco de dados Amazon Aurora

![Arquitetura da tarefa 2 - Aurora](images/03-tarefa2-cenario.png)

### Tarefa 3 — Sistema de arquivos Amazon EFS

![Arquitetura da tarefa 3 - EFS](images/04-tarefa3-cenario.png)

### Tarefa 4 — Application Load Balancer

![Arquitetura da tarefa 4 - ALB](images/05-tarefa4-cenario.png)

### Tarefa 6 — Auto Scaling e camada de aplicação

![Arquitetura da tarefa 6 - Auto Scaling](images/06-tarefa6-cenario.png)

## Pré-requisitos

- Ambiente de laboratório AWS com permissões para CloudFormation, VPC, EC2, RDS/Aurora, EFS, ALB e Auto Scaling.
- Acesso ao Console de Gerenciamento da AWS.
- Familiaridade básica com VPC, sub-redes, segurança e conceitos de alta disponibilidade.

## Passo a passo (resumo da prática)

### 1) Implantar a rede com CloudFormation

- Criar a stack `VPCStack` a partir do template fornecido.
- Provisionar VPC, sub-redes públicas/privadas, Internet Gateway, NAT Gateways, tabelas de rotas e grupos de segurança.
- Validar recursos e saídas da stack.

### 2) Criar o banco de dados Amazon Aurora

- Criar um **DB Subnet Group** (`AuroraSubnetGroup`) nas sub-redes de banco.
- Criar cluster Aurora compatível com MySQL, Multi-AZ, com instância `db.t3.medium`.
- Configurar acesso na `LabVPC`, grupo de segurança de RDS e banco inicial `WPDatabase`.
- Registrar endpoint do writer e credenciais necessárias para a aplicação.

### 3) Criar o Amazon EFS

- Criar sistema de arquivos `myWPEFS` com disponibilidade regional e throughput bursting.
- Configurar mount targets nas sub-redes de aplicação, nas AZs corretas.
- Associar o security group de mount target do EFS.
- Anotar o `FileSystemId`.

### 4) Criar o Application Load Balancer

- Criar target group `myWPTargetGroup` (HTTP, instâncias, `LabVPC`) com health check em `/wp-login.php`.
- Criar ALB `myWPAppALB` nas sub-redes públicas, com security group apropriado.
- Configurar listener HTTP encaminhando para o target group.
- Anotar o DNS do ALB.

### 5) Criar o Launch Template via CloudFormation

- Criar stack `WPLaunchConfigStack` usando o template da aplicação.
- Informar parâmetros: nome do banco, endpoint writer, usuário/senha, credenciais WordPress, DNS do ALB e ID do EFS.
- Revisar o user data e os recursos criados.

### 6) Configurar Auto Scaling e validar

- Criar Auto Scaling Group `WP-ASG` usando o launch template.
- Usar sub-redes privadas de aplicação, anexar ao target group e habilitar health check do ELB (grace period 300s).
- Definir capacidade desejada/mínima 2 e máxima 4, com política de scaling por alvo.
- Aguardar instâncias íntegras no target group e acessar `http://<ALB-DNS>/wp-login.php`.

## Evidência

### Login do WordPress via Application Load Balancer

![Tela de login do WordPress acessada pelo ALB](images/07-tarefa6-wordpress-login.png)

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Stack de rede | VPC, sub-redes, gateways e rotas criados com sucesso |
| Aurora | Cluster disponível com writer/replica em AZs diferentes |
| EFS | Sistema de arquivos disponível com mount targets nas sub-redes de app |
| ALB + Target Group | Listener encaminhando e health checks passando em `/wp-login.php` |
| Auto Scaling | Instâncias EC2 íntegras e escalando conforme política |
| Aplicação | Página de login do WordPress acessível pelo DNS do ALB |

## Boas práticas

- Separar camadas em sub-redes públicas e privadas para reduzir exposição.
- Distribuir componentes críticos em múltiplas AZs para alta disponibilidade.
- Usar grupos de segurança com regras mínimas necessárias entre camadas.
- Evitar expor banco de dados à internet; manter em sub-redes privadas.
- Usar CloudFormation/IaC para padronizar e reproduzir a infraestrutura.
- Não versionar credenciais, senhas, endpoints sensíveis ou dados de conta.
- Remover recursos do laboratório ao final para evitar custos.

## Limpeza / encerramento

- Excluir o Auto Scaling Group e aguardar término das instâncias.
- Remover o ALB, target group e recursos associados.
- Excluir stacks CloudFormation criadas no laboratório.
- Confirmar remoção de EFS, Aurora e recursos de rede, se aplicável.
- Encerrar o ambiente de laboratório.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    ├── 01-cenario-laboratorio.png
    ├── 02-tarefa1-cenario.png
    ├── 03-tarefa2-cenario.png
    ├── 04-tarefa3-cenario.png
    ├── 05-tarefa4-cenario.png
    ├── 06-tarefa6-cenario.png
    └── 07-tarefa6-wordpress-login.png
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

---

**Data da atividade:** 09 de outubro de 2026.

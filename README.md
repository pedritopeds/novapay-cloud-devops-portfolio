# NovaPay — Auditoria de Conta Cloud e Mapa de Custos na AWS conduzidos com Agentes de IA

**Função:** Cloud & DevOps Engineer · **Tipo:** projeto prático baseado num cenário real de fintech

Uma plataforma de pagamentos de um cenário real de fintech, implantada na minha própria conta AWS. Eu auditei o
que existe de verdade na conta, o que está gerenciado como código e quanto custa, dirigindo um time de agentes de IA
(Claude Code), em modo somente leitura.

![Arquitetura da solução](architecture.png)

## O problema
A regra do líder de engenharia: "Se não está em código, não existe." A pergunta: o que existe de verdade nessa conta, o
que está em código e quanto custa? O núcleo serverless foi criado por uma stack do CloudFormation; um servidor legado de
pagamentos em EC2, o security group dele e os discos foram criados à mão no console.

## O que eu fiz (dirigindo agentes de IA)
- Montei um time de agentes de função no Claude Code, cada um definido num arquivo em `.claude/agents/`, com um agente
  `cloud-engineer` somente leitura e uma identidade IAM própria e limitada.
- Pedi para o agente listar cada recurso com a tag `project=novapay` e comparar com os recursos da stack do
  CloudFormation, para separar a infraestrutura como código dos recursos criados à mão (o que ficou fora da stack).
- Pedi para ele desenhar o mapa da conta, calcular o preço de cada recurso com os preços públicos da AWS e escrever o
  inventário com o total por mês.
- Revisei cada plano antes de aprovar, conferi as evidências eu mesmo e decidi a ordem das correções.

## Resultados
- **Inventário:** cerca de 30 recursos criados pela stack, e **4 criados à mão, sem código**: o servidor legado, o
  security group dele, o disco raiz de 8 GB e um disco de 30 GB.
- **Custo:** $4,45 por mês, dos quais $2,40 é um disco
  ligado a nada.
- **3 riscos provados com evidência**, cada um com uma recomendação:
  1. Um **bucket S3 de recibos público** (Block Public Access desligado, uma bucket policy aberta para qualquer um):
     recibos de clientes que qualquer pessoa com o link consegue ler.
  2. **Parte da plataforma sem código do time:** não dá para revisar nem recriar do mesmo jeito.
  3. Um **disco EBS de 30 GB esquecido**, ligado a nada e cobrado todo mês.
- **Decisão:** Inicie primeiro por fechar o bucket de recibos, depois trazer a plataforma
  para infraestrutura como código, depois remover o disco sem uso, tudo por código revisado.

## O mapa da conta
![Mapa da conta: na stack (verde) vs criado à mão (laranja)](account-map.png)

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e a minha aprovação | ![plano](1-plan and go.png) |
| Os agentes e o CLAUDE.md no repositório | ![agentes](2-agents and claudemd.png) |
| O inventário com o custo por mês e o total | ![inventário](4-inventorymd.png) |
| Os riscos e a minha decisão | ![decisão](6-inventory github.png) |

## Como funciona
1. A NovaPay roda numa conta AWS, criada por uma stack do CloudFormation, mais recursos criados à mão.
2. O agente trabalha com uma identidade IAM própria, limitada e somente leitura.
3. O agente `cloud-engineer` lista a conta e compara com a stack; eu reviso o plano dele e aprovo.
4. Eu reviso o mapa, o inventário e os riscos, decido o que corrigir primeiro e faço o commit de tudo.

## O que eu aprendi
- Delegue ações aos agents, mas sempre com uma trava como: Planeje primeiro e aguarde o meu OK!
- A infra, se é criada por código, você tem facilidade para alterar ou destruir. E tudo facilmente controlado.
- Sempre tenha uma barreira de gastos para não ter surpresas de custos na cloud. Você pode definir um valor e ser avisado quando alcançar a metade e depois quando estiver próximo do limite, por exemplo.

## Tecnologias
AWS (CloudFormation, S3, IAM, CloudFront, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, EBS) · Claude
Code · agentes de IA · Mermaid · Git/GitHub

---
Pedrito Souza · https://www.linkedin.com/in/pedritosouza/

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).

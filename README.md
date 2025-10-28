<div align="center">
  
  <h1>☁️ Projeto de Infraestrutura Automatizada com AWS CloudFormation</h1>

  <p>
    Este repositório contém os templates (modelos) e scripts necessários para provisionar uma infraestrutura de aplicação completa na AWS usando o <strong>AWS CloudFormation</strong>.
    <br>
    O objetivo é garantir que o ambiente seja criado de forma <strong>rápida, repetível e consistente</strong> (Infraestrutura como Código).
  </p>

  <p>
    <img src="https://img.shields.io/badge/AWS-CloudFormation-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS CloudFormation Badge">
    <img src="https://img.shields.io/badge/IAC-Infra%20as%20Code-007396?style=for-the-badge&logo=terraform&logoColor=white" alt="IaC Badge">
    <img src="https://img.shields.io/badge/Language-YAML%2FJSON-CB179C?style=for-the-badge&logo=yaml&logoColor=white" alt="YAML/JSON Badge">
  </p>
</div>

<br>

<h2 id="arquitetura-provisionada">🚀 Arquitetura Provisionada</h2>

<p>O template principal (<code>main-stack.yaml</code>) provisiona a seguinte infraestrutura:</p>
<ul>
  <li><strong>VPC (Virtual Private Cloud):</strong> Rede isolada e segura.</li>
  <li><strong>Subnets:</strong> Sub-redes Públicas (para Load Balancer) e Privadas (para Servidores de Aplicação).</li>
  <li><strong>Internet Gateway &amp; NAT Gateway:</strong> Para permitir acesso de e para a internet.</li>
  <li><strong>Security Groups:</strong> Regras de firewall para as instâncias.</li>
  <li><strong>Instâncias EC2:</strong> Servidores web (exemplo).</li>
  <li><strong>Application Load Balancer (ALB):</strong> Para distribuir o tráfego.</li>
  <li><strong>CloudWatch Alarms:</strong> Monitoramento básico.</li>
</ul>

<h2 id="tecnologias-utilizadas">🛠️ Tecnologias Utilizadas</h2>

<table>
  <thead>
    <tr>
      <th>Tecnologia</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AWS CloudFormation</strong></td>
      <td>O orquestrador central para provisionamento de recursos.</td>
    </tr>
    <tr>
      <td><strong>YAML/JSON</strong></td>
      <td>Linguagens de definição dos templates do CloudFormation.</td>
    </tr>
    <tr>
      <td><strong>AWS CLI</strong></td>
      <td>Usado para implantar (deploy) as <em>stacks</em> a partir do seu terminal.</td>
    </tr>
    <tr>
      <td><strong>Shell Script</strong></td>
      <td>Scripts de <em>bootstrap</em> opcionais (<code>UserData</code>) para configurar as instâncias EC2 após o provisionamento.</td>
    </tr>
  </tbody>
</table>

<h2 id="estrutura-do-repositorio">📁 Estrutura do Repositório</h2>

<pre><code>.
├── templates/
│   ├── main-stack.yaml         # Template Principal da Infraestrutura
│   ├── network-components.yaml # (Opcional) Template aninhado para VPC/Subnets
│   └── application-servers.yaml # (Opcional) Template aninhado para EC2/ALB
├── scripts/
│   └── deploy.sh               # Script de shell para automatizar o deploy
├── parameters/
│   └── dev-parameters.json     # Arquivo de parâmetros para o ambiente de Desenvolvimento
└── README.md
</code></pre>

<h2 id="como-implantar-deploy-a-infraestrutura">⚙️ Como Implantar (Deploy) a Infraestrutura</h2>

<p>Para implantar esta infraestrutura em sua conta AWS, você precisará ter o <strong>AWS CLI</strong> configurado e credenciais válidas.</p>

<h3 id="preparacao">1. Preparação</h3>
<p>Certifique-se de que a AWS CLI está instalada e configurada com a região e credenciais corretas.</p>

<h3 id="execucao-do-deploy">2. Execução do Deploy</h3>

<p>O deploy é feito através do comando <code>aws cloudformation deploy</code>, que utiliza o arquivo <code>deploy.sh</code> para simplificar:</p>

<pre><code># SINTAXE: sh scripts/deploy.sh &lt;NOME-DA-STACK&gt; &lt;ARQUIVO-DE-PARÂMETROS&gt;

# Exemplo para ambiente de Desenvolvimento
sh scripts/deploy.sh MeuApp-Dev-Stack parameters/dev-parameters.json
</code></pre>

<h3 id="remocao-cleanup">3. Remoção (Cleanup)</h3>

<p>Para evitar cobranças, remova a <em>stack</em> quando não for mais necessária. O CloudFormation remove <strong>todos os recursos</strong> que ele criou:</p>

<pre><code>aws cloudformation delete-stack --stack-name MeuApp-Dev-Stack --region sa-east-1
</code></pre>

<h2 id="exemplo-de-template-cloudformation-main-stack-yaml">📄 Exemplo de Template CloudFormation (<code>main-stack.yaml</code>)</h2>

<p>Aqui está um trecho de como o template YAML pode ser estruturado, definindo os recursos e parâmetros:</p>

<pre><code>AWSTemplateFormatVersion: '2010-09-09'
Description: Template principal para a infraestrutura do MeuApp.

# Parâmetros que você pode passar no momento do deploy (ex: ambiente, tamanho da instância)
Parameters:
  EnvironmentName:
    Type: String
    Default: dev
    Description: Nome do ambiente (ex: dev, prod).
  InstanceType:
    Type: String
    Default: t2.micro
    Description: Tipo de instância EC2 para os servidores.

# Definição dos recursos da AWS
Resources:
  # Exemplo de Recurso: Security Group
  WebServerSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: !Sub "${EnvironmentName}-WebSG"
      GroupDescription: Enable HTTP access on port 80
      VpcId: 'VPC_ID_AQUI' # Geralmente referenciado de outro recurso ou Parâmetro
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: !Sub "${EnvironmentName}-WebSG"
...
</code></pre>

---

<h2 id="proximos-passos-evolucao-da-iac">💡 Próximos Passos (Evolução da IaC)</h2>

<ul>
  <li><strong>Custom Resources:</strong> Usar Lambdas para provisionar recursos não suportados nativamente.</li>
  <li><strong>Drift Detection:</strong> Monitorar e corrigir alterações manuais feitas fora do CloudFormation.</li>
  <li><strong>AWS CDK:</strong> Migrar templates estáticos para o <strong>AWS Cloud Development Kit</strong> para definir a infraestrutura usando linguagens de programação (TypeScript, Python, etc.) para maior poder e reutilização.</li>
</ul>

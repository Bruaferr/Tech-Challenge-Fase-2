<div align="center">
  <br/>
  <hr style="border: none; border-top: 1px solid #ED145B; width: 100%; margin: 0 auto"/>
</div>

![/.github/Logo-fiap.png](./Github/Logo-fiap.png)

# Tech Challenge Fase 2

Prosseguindo a aplicação "ToggleMaster", examinada como monolito na Fase 1, logo segue para a arquitetura de microsserviços, orquestração no kubernetes e escalabilidade em produção.

## Resultados da Fase 2

1. [**Demonstração (vídeo 20 minutos):**](https://youtu.be/teste)

2. **Divisão por Tópicos:**

- [Arquitetura de Microsserviços](#arquitetura-de-microsserviços);
- [Conteinerização](#conteinerização);
- [Orquestração com Kubernetes / EKS](#orquestração-com-kubernetes--eks);
- [Persistência de Dados](#persistência-de-dados);
- [Balanceamento de Carga](#balanceamento-de-carga);
- [Escalabilidade Automática](#escalabilidade-automática);
- [Segurança](#segurança);
- [Dificuldades Encontradas](#dificuldades-encontradas);
- [Diagrama de Arquitetura](#diagrama-de-arquitetura);
- [Observações](#Observações);

3. **Integrantes do Grupo:**

- [Rodrigo Augusto Hentz Alves](https://www.linkedin.com/in/rodrigohentz)
- [Bruno de Assis Fernandes](#)
- [Vinicius Kostriuba](https://www.linkedin.com/in/viniciuskostriuba)
- [Matheus Menezes Duarte](#)
- [Paulo Ricardo Ribeiro dos Santos](https://www.linkedin.com/in/paulo-ricardoribeiro8)

## Arquitetura de Microsserviços

Aplicação segregada em 5 Microsserviços:

| Serviço | Linguagem | Responsabilidade |
|---|---|---|
| `Autenticação de Serviços` | Go | Autenticação e emissão de credenciais |
| `Bandeiras de Serviços` | Python | Crud e definição de feature flags |
| `Segmentação de Serviço` | Python | Regras de segmentação/segmentação |
| `Avaliação de Serviços` | Go | Avaliação de flags em tempo de execução |
| `Análise de Serviços` | Python | Coleta e processamento de métricas de uso |

Cada serviço foi implantado de forma segregada no cluster **(EKS)**, permitindo deploys e escalabilidade isolada.

## Conteinerização

Cada microsserviço "deve possuir" seu **(dockerfile)** com imagens publicadas em um registro no **(ECR)**. Segue o roteiro:

1. Build da imagem local/CI.
2. Tag da imagem com o repositório do ECR.
3. Push da imagem para o ECR.
4. Referência da imagem no manifest Kubernetes do serviço correspondente.

As imagens "precisam ser" validadas local antes mesmo do deploy, o serviço "deve" possuir seu próprio **(docker-compose.yaml)** para os testes separados, além de um **docker-compose.yaml** consolidado, que starta todo o ambiente com um único comando. Os manifestos Kubernetes também "precisam ser" executados local **(Kind/Minikube)**, consumindo as imagens publicadas no **(ECR)**, conforme documentado nos scripts de start do repositório — permitindo equivalência entre o ambiente local e o cluster **(EKS)** antes de subir para produção.

## Orquestração de Kubernetes

O cluster EKS **tc-eks** "deve ser" provido com **eksctl**, considerando as restrições de permissões do ambiente **(Academy/Vocareum)**. Observação: sem acesso completo ao IAM.

Componentes principais no cluster:

- **Deployments e Services** Um dos 5 microsserviços.
- **NGINX Ingress Controller** ponto único de entrada.
- Integração com o **ECR** para pull das imagens, com tags imutáveis e versionamento seguindo o padrão [Semantic Versioning](https://semver.org).

## Persistência de Dados

- **RDS PostgreSQL**: "que será" usado pelos serviços "de" dados relacionais, transacionais "para" garantir a consistência **Autenticação-serviço**, **Avaliação de Serviços** e **Segmentação de Serviço**. São dados com relacionamento entre entidades (usuários, flags, regras de segmentação) e que "exigirão" integridade referencial e transações ACID. Seguindo o princípio de **database-per-service**, cada serviço "deverá possuir" sua própria instância RDS, evitando acoplamento pelo banco de dados — um dos pontos negativos identificados no monolito da Fase 1.

- **Redis**: "deve ser" usado como camada de cache e para dados de menor duração: resultado de avaliação de flags, contadores, onde a prioridade é latência baixa em vez de durabilidade. Conexão via TLS **rediss**, com acesso restrito por Security Group apenas ao cluster EKS.

- **DynamoDB**: "deve ser" usado pelo **análise de serviço** para armazenar eventos de uso e métricas. Esse tipo de dado tem alto volume de escrita, padrão de acesso simples (chave-valor / por partição) e não exige schema rígido nem joins — características em que o DynamoDB escala horizontal de forma nativa e sustenta picos de escrita sem o overhead de um banco relacional. Isso "permitirá" que o **análise de serviço** escale via KEDA sem gerar contenção em um banco relacional compartilhado.

## Balanceamento de Carga

O **NGINX Ingress Controller** "atuará" como reverse proxy e load balancer, distribuindo o tráfego entre os pods de cada serviço com base nos endpoints saudáveis. O self-healing (reinício e recriação de pods) é responsabilidade do Kubernetes (kubelet + liveness/readiness probes); o Ingress "realizará" o failover de roteamento, direcionando o tráfego para longe de pods não prontos ou indisponíveis.

## Escalabilidade Automática

"Implementando" autoscaling orientado a eventos com **KEDA**, escalando o **análise de serviço** com base na profundidade de uma fila **SQS**. A autenticação entre os pods e a AWS "será" feita via **IRSA (IAM Roles for Service Accounts)**, "evitando" credenciais estáticas nos containers.

## Segurança

- Regras de **Groupo de egurança** "restringirá" o acesso ao redis e ao RDS apenas ao cluster EKS.
- Uso de **IRSA** para autenticação do **análise de serviço** com a fila SQS e com o DynamoDB, sem chaves de acesso fixas.

## Dificuldades

- **Controle de custo:** Evitar consumo desnecessário de recursos AWS durante a fase da implantação/teste, exemplo, aumento de disco e memória, logo "deve-se" adotar provisionamento as dependências e integração para reduzir custo operacional.

- **Recursos não consumidos:** Remover objetos ou bibliotecas não usadas nas fases do projeto.

- **Controle de migração:** Versionar e aplicar as alterações de schema "dbo" de forma reprodutível em cada instância RDS, já que não foi utilizado o controle durante a execução dos scripts original.
  
## Diagrama de Arquitetura

![Diagrama de Arquitetura Fase 2](./Github/Diagrama.png)

## Observações

bla bla bla bla se houver..


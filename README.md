<div align="center">
  <br/>
  <hr style="border: none; border-top: 1px solid #ED145B; width: 100%; margin: 0 auto"/>
</div>

![/.github/Logo-fiap.png](./Github/Logo-fiap.png)

# Tech Challenge Fase 2

Prosseguindo a aplicação "ToggleMaster", examinada como monolito na Fase 1, logo segue para a arquitetura de microsserviços, orquestração no Kubernetes e escalabilidade em produção.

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

3. **Integrantes do Grupo:**

- [Rodrigo Augusto Hentz Alves](https://www.linkedin.com/)
- [Bruno de Assis Fernandes](#)
- [Vinicius Kostriuba](https://www.linkedin.com/)
- [Matheus Menezes Duarte](#)
- [Paulo Ricardo Ribeiro dos Santos](https://www.linkedin.com/)

## Arquitetura de Microsserviços

Aplicação segregada em 5 microsserviços:

| Serviço | Linguagem | Responsabilidade |
|---|---|---|
| `Análise de Serviços` | Python | Coleta e processamento de métricas de uso |
| `Autenticação de Serviços` | Go | Autenticação e emissão de credenciais |
| `Avaliação de Serviços` | Go | Avaliação de flags em tempo de execução |
| `Segmentação de Serviço` | Python | Regras de segmentação/targeting |
<<<<<<< HEAD
| `Bandeiras de Serviços` | Python | Crud e definição de feature flags |
=======
| `Bandeiras de Serviços` | Python | CRUD e definição de feature flags |
>>>>>>> 7dc38b031c4700b7b28a006f9eb3dd00b2e1c6d0

Cada serviço foi implantado de forma segregada no cluster **(EKS)**, permitindo deploys e escalabilidade isolada.

## Conteinerização

Cada microsserviço possui seu (Dockerfile), com imagens publicadas em um registro no **(ECR)**. Roteiro:

1. Build da imagem local/CI.
2. Tag da imagem com o repositório do ECR.
3. Push da imagem para o ECR.
4. Referência da imagem no manifest Kubernetes do serviço correspondente.

As imagens foram validadas local antes mesmo do deploy, o serviço possui seu próprio **(docker-compose.yaml)** para os testes separados, além de um **docker-compose.yaml** consolidado, que starta todo o ambiente com um único comando. Os manifestos Kubernetes também foram executados local **(Kind/Minikube)** consumindo as imagens publicadas no **(ECR)**, conforme documentado nos scripts de start do repositório — permitindo equivalência entre o ambiente local e o cluster **(EKS)** antes de subir para produção.

## Orquestração de Kubernetes

O cluster EKS **tc-eks** foi provido com **eksctl**, considerando as restrições de permissões do ambiente **(Academy/Vocareum)**. Observação: sem acesso completo ao IAM.

Componentes principais no cluster:

- **Deployments e Services** Um dos 5 microsserviços.
- **NGINX Ingress Controller** ponto único de entrada.
- Integração com o **ECR** para pull das imagens, com tags imutáveis e versionamento seguindo o padrão [Semantic Versioning](https://semver.org).

## Persistência de Dados

- **RDS PostgreSQL**: usado pelos serviços com dados relacionais, transacionais e garantias de consistência **auth-service**, **flags-service** e **targeting-service**. São dados com relacionamento entre entidades (usuários, flags, regras de segmentação) e que exigem integridade referencial e transações ACID. Seguindo o princípio de **database-per-service**, cada serviço possui sua própria instância RDS, evitando acoplamento pelo banco de dados — um dos pontos negativos identificados no monolito da Fase 1 (Fator IV).

- **Redis**: usado como camada de cache e para dados de menor duração: resultado de avaliação de flags, contadores, onde a prioridade é latência baixa em vez de durabilidade. Conexão via TLS **rediss**, com acesso restrito por Security Group apenas ao cluster EKS.

- **DynamoDB**: usado pelo **analytics-service** para armazenar eventos de uso e métricas. Esse tipo de dado tem alto volume de escrita, padrão de acesso simples (chave-valor / por partição) e não exige schema rígido nem joins — características em que o DynamoDB escala horizontal de forma nativa e sustenta picos de escrita sem o overhead de um banco relacional. Isso permite que o **analytics-service** escale via KEDA sem gerar contenção em um banco relacional compartilhado.

## Balanceamento de Carga

O **NGINX Ingress Controller** atua como reverse proxy e load balancer, distribuindo o tráfego entre os pods de cada serviço com base nos endpoints saudáveis. O self-healing (reinício e recriação de pods) é responsabilidade do Kubernetes (kubelet + liveness/readiness probes); o Ingress realiza o failover de roteamento, direcionando o tráfego para longe de pods não prontos ou indisponíveis.

## Escalabilidade Automática

Implementamos autoscaling orientado a eventos com **KEDA**, escalando o **analytics-service** com base na profundidade de uma fila **SQS**. A autenticação entre os pods e a AWS é feita via **IRSA (IAM Roles for Service Accounts)**, evitando credenciais estáticas nos containers.

## Segurança

- Regras de **Security Group** restringindo o acesso ao Redis e ao RDS apenas ao cluster EKS.
- Uso de **IRSA** para autenticação do **analytics-service** com a fila SQS e com o DynamoDB, sem chaves de acesso fixas.

## Dificuldades Encontradas

- **Controle de custo:** para evitar consumo desnecessário de recursos AWS durante o desenvolvimento, adotamos a estratégia de provisionar todas as dependências, validar a integração e rodar os primeiros testes consumindo **localhost**, subindo os recursos gerenciados na nuvem apenas quando o fluxo já estava estável.

- **Dependências não utilizadas:** identificamos bibliotecas declaradas nos projetos que não eram efetivamente usadas em nenhum ponto do código, e removemos para reduzir a superfície de imagem e o tempo de build.

- **Bibliotecas depreciadas ou inexistentes:** algumas dependências listadas estavam depreciadas ou não existiam mais nos registros públicos, exigindo substituição por alternativas mantidas.

- **Ausência de migrations:** os scripts de banco de dados originais não utilizavam controle de migrations. Criamos as classes de migration necessárias para versionar e aplicar as alterações de schema de forma reprodutível em cada instância RDS.

## Diagrama de Arquitetura

![Diagrama de Arquitetura Fase 2](/.github/toggle-master-arquitetura-distribuida.svg
)

## Observações

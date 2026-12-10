# Data Warehouse de atrasos aéreos

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-Core-FF694B?logo=dbt&logoColor=white) ![Airflow](https://img.shields.io/badge/Apache%20Airflow-3-017CEE?logo=apacheairflow&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![CI](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)

Projeto educacional de Engenharia de Dados que transforma informações sobre atrasos de voos comerciais nos Estados Unidos em modelos analíticos para investigar o desempenho de aeroportos, companhias aéreas e causas de atrasos.

O repositório reúne um pipeline ELT, modelagem dimensional com dbt, armazenamento em PostgreSQL, orquestração com Airflow e Cosmos e integração contínua com GitHub Actions. Também documenta os desafios de infraestrutura encontrados durante a execução e uma alternativa para computadores com memória limitada.

## Sumário

- [1. Objetivo e escopo](#1-objetivo-e-escopo)
- [2. Arquitetura e etapas](#2-arquitetura-e-etapas)
- [3. Tecnologias e decisões](#3-tecnologias-e-decisões)
- [4. Estrutura do repositório](#4-estrutura-do-repositório)
- [5. Escolha do ambiente e pré-requisitos](#5-escolha-do-ambiente-e-pré-requisitos)
- [6. Instalação e configuração](#6-instalação-e-configuração)
- [7. Execução simplificada com dbt](#7-execução-simplificada-com-dbt)
- [8. Execução completa com Airflow e Cosmos](#8-execução-completa-com-airflow-e-cosmos)
- [9. Alternativa com GitHub Codespaces](#9-alternativa-com-github-codespaces)
- [10. Validação e resultados](#10-validação-e-resultados)
- [11. Integração contínua](#11-integração-contínua)
- [12. Encerramento e segurança](#12-encerramento-e-segurança)
- [13. Troubleshooting](#13-troubleshooting)
- [14. Documentação e créditos](#14-documentação-e-créditos)

## 1. Objetivo e escopo

Organizar dados de atrasos aéreos em estruturas reutilizáveis para responder a perguntas como:

- Quais aeroportos e companhias apresentam maior incidência de atrasos?
- Como os indicadores variam ao longo dos meses?
- Quais causas contribuem para os atrasos e qual sua participação mensal?

O arquivo CSV `Airline_Delay_Cause` já integra o projeto dbt como seed. A carga é em lote, não uma ingestão em tempo real. O foco é a construção do warehouse; dashboards e publicação em produção não fazem parte do escopo implementado.

## 2. Arquitetura e etapas

```mermaid
flowchart LR
    A["CSV de origem"] --> B["Seed"]
    B --> C["Staging"]
    C --> D["Dimensões e fato"]
    D --> E["Data Marts"]
    E --> F["Consultas SQL / BI"]
    G["Airflow + Cosmos"] -. Orquestra .-> B
    G -. Orquestra .-> D
    classDef source fill:#475569,color:#fff,stroke:#334155
    classDef transform fill:#1d4ed8,color:#fff,stroke:#1e40af
    classDef analytics fill:#047857,color:#fff,stroke:#065f46
    classDef orchestration fill:#c2410c,color:#fff,stroke:#9a3412
    class A,B source
    class C,D transform
    class E,F analytics
    class G orchestration
```

A abordagem ELT carrega os dados de origem no banco antes de aplicar as transformações SQL. As camadas de dados residem no PostgreSQL 17. O Airflow utiliza outro PostgreSQL para seus metadados. A integração contínua roda separadamente em um ambiente temporário.

| Etapa | O que acontece | Por que existe |
|---|---|---|
| Seed | Carga do CSV para `Airline_Delay_Cause` | Disponibilizar a origem para processamento reproduzível |
| Staging | Preparação em `stg_airline_delay_cause`, materializado como view | Centralizar a padronização e evitar repetir lógica nos modelos seguintes |
| Intermediate | Dimensões de aeroporto, companhia e mês e fato de atrasos, materializados como tabelas | Organizar atributos e medidas para análise |
| Mart | Cinco modelos analíticos materializados como tabelas | Entregar estruturas voltadas a perguntas de negócio |
| Orquestração | Airflow e Cosmos coordenam o trabalho dbt | Respeitar dependências, acompanhar execuções e diagnosticar falhas |
| CI | GitHub Actions interpreta e executa o projeto dbt em PostgreSQL temporário | Verificar a construção sem depender do computador do desenvolvedor |

O desenho é conceitual; as dependências exatas entre modelos são definidas nos arquivos SQL e nas referências `ref()`. O consumo por BI é uma possibilidade, não um dashboard já conectado.

Veja os três diagramas detalhados em [Arquitetura técnica](docs/02_arquitetura.md).

## 3. Tecnologias e decisões

| Tecnologia | Por que foi utilizada |
|---|---|
| Python 3.13 | Executar as ferramentas e bibliotecas do ambiente standalone |
| uv | Resolver dependências e criar um ambiente virtual isolado |
| SQL | Expressar transformações e métricas no próprio banco |
| PostgreSQL 17 | Banco relacional para o Data Warehouse, com persistência em volume Docker |
| PostgreSQL 15 | Separar o estado e os metadados do Airflow dos dados analíticos |
| dbt Core / dbt-postgres | Modularizar SQL, declarar dependências, materializar modelos e gerar documentação |
| dbt-utils | Reutilizar macros de transformação e modelagem |
| dbt-expectations | Disponibilizar macros para testes de qualidade; sua instalação não comprova que testes foram definidos ou executados |
| Apache Airflow 3 | Agendar, orquestrar e monitorar o pipeline |
| Astronomer Cosmos | Integrar o grafo de modelos dbt à DAG do Airflow |
| Astro CLI | Construir, iniciar e parar o ambiente de desenvolvimento do Airflow |
| Docker e Compose | Isolar serviços, configurar rede e persistir dados |
| Git e GitHub | Versionar e compartilhar o código |
| GitHub Codespaces | Executar em ambiente remoto quando a memória local não é suficiente |
| GitHub Actions | Automatizar a validação da construção do projeto dbt |

No ambiente validado, o dbt standalone utilizou Core 1.12.8 e adapter PostgreSQL 1.11.0. O Dockerfile do Airflow usa Astro Runtime 3.1-8 e instala dbt-postgres 1.9.0 em um ambiente virtual próprio. Essa separação evita misturar as dependências do Airflow com as do dbt. As versões instaladas em uma reprodução podem variar conforme os arquivos de dependências, a resolução dos pacotes e as imagens disponíveis.

## 4. Estrutura do repositório

```text
projeto_data_warehouse_completo/
├── .devcontainer/                  # Ambiente de desenvolvimento remoto
├── .github/workflows/ci.yml        # Integração contínua
├── 1_local_setup/
│   ├── .env.example                # Modelo de configuração do warehouse
│   ├── docker-compose.yml          # Serviço PostgreSQL 17
│   └── pyproject.toml              # Dependências Python/dbt standalone
├── 2_data_warehouse/dw_dbt/
│   ├── dbt_project.yml             # Configuração e materializações
│   ├── packages.yml                # Pacotes dbt
│   ├── seeds/                      # CSV de origem
│   └── models/                     # Staging, intermediate e mart
├── 3_airflow/
│   ├── .env.example                # Configuração de concorrência
│   ├── .astro/config.yaml          # Configuração Astro e porta do banco de metadados
│   ├── Dockerfile                  # Runtime e ambiente dbt do Airflow
│   ├── requirements.txt           # Cosmos e provider PostgreSQL
│   ├── docker-compose.override.yml # Rede, montagem do dbt e URL da interface
│   ├── dags/                       # Definição da orquestração
│   └── dbt/dw_dbt/                 # Projeto dbt utilizado pelo Airflow
├── docs/
│   ├── 01_manual_operacional.md
│   ├── 02_arquitetura.md
│   └── 03_troubleshooting.md
├── .gitignore
└── README.md
```

A pasta `2_data_warehouse/dw_dbt` é a referência para execução standalone e CI. O Airflow utiliza a cópia em `3_airflow/dbt/dw_dbt`, montada nos containers pelo override. Ao evoluir modelos, mantenha as duas versões coerentes; não copie credenciais, ambientes virtuais ou artefatos gerados entre elas.

## 5. Escolha do ambiente e pré-requisitos

| Caminho | Recursos | Quando escolher |
|---|---|---|
| A — dbt standalone | 8 GB de RAM como referência inicial | Estudar SQL, modelagem e transformação sem toda a infraestrutura Airflow |
| B — Airflow completo | 16 GB de RAM recomendados para começar | Estudar orquestração e executar todos os serviços |
| C — Codespaces | 4 núcleos e 16 GB de RAM, configuração validada | Evitar sobrecarregar a máquina local |

Os números são referências práticas, não requisitos mínimos garantidos. A disponibilidade de RAM para Docker, disco, CPU e processos concorrentes também influencia a execução. No notebook de 8 GB, a orquestração completa apresentou falha por falta de memória.

### Pré-requisitos para execução local

- [Git](https://git-scm.com/downloads).
- [Docker](https://docs.docker.com/get-docker/) com Docker Compose v2 e daemon em execução.
- [Python 3.13](https://www.python.org/downloads/) e [uv](https://docs.astral.sh/uv/getting-started/installation/).
- Bash em Linux ou Ubuntu via [WSL2](https://learn.microsoft.com/windows/wsl/install). No Windows, habilite a integração do Docker Desktop com a distribuição WSL utilizada.
- Para o caminho B, [Astro CLI](https://www.astronomer.io/docs/cli/v1.44/install-cli), usando a distribuição Linux do CLI no ambiente Bash. A versão 1.48.0 foi utilizada no ambiente validado. A opção de executar o CLI nativamente no PowerShell não é coberta pelos comandos Bash deste guia.
- Conexão à internet para baixar imagens e dependências na primeira execução; espaço livre suficiente para as imagens, dados, ambientes e logs.

O caminho C não exige instalar Docker Desktop ou WSL no computador. Consulte a seção 9 antes de começar se optar pela nuvem.

## 6. Instalação e configuração

> Os comandos a seguir são para uma instalação nova, em Bash. Não sobrescreva arquivos `.env` ou volumes de uma instalação existente. Execute os blocos na ordem indicada e interrompa se algum comando falhar.

### 6.1. Clonar o repositório

```bash
git clone https://github.com/thainams/projeto_data_warehouse_completo.git
cd projeto_data_warehouse_completo
```

No Codespaces, o repositório já é disponibilizado: não clone novamente. A partir daqui, considere a pasta raiz do repositório como diretório de referência.

Verifique as ferramentas:

```bash
git --version
docker --version
docker compose version
docker info
python3 --version
uv --version
```

Se `uv` não estiver disponível, instale-o pelo link oficial da seção 5. Para Airflow, confira também `astro version`.

### 6.2. Instalar dependências Python

Na raiz:

```bash
cd 1_local_setup
uv sync --python 3.13
source .venv/bin/activate
dbt --version
cd ..
```

O `uv sync` prepara o ambiente a partir da configuração do projeto. Se o Python 3.13 não estiver disponível, `uv python install 3.13` permite instalá-lo. Não é necessário instalar um servidor PostgreSQL diretamente no sistema operacional.

### 6.3. Configurar credenciais do Data Warehouse

Na raiz, em uma instalação nova:

```bash
cp -n 1_local_setup/.env.example 1_local_setup/.env
```

Abra `1_local_setup/.env` em um editor de texto e preencha `DBT_PASSWORD` com uma senha própria, forte e exclusiva para o banco de desenvolvimento. Para facilitar o uso em Bash e Compose, prefira uma senha longa composta por letras e números. Mantenha as demais opções conforme o exemplo:

```dotenv
DBT_USER=postgres
DBT_PASSWORD=postgres
DBT_HOST=localhost
DBT_PORT=5433
DBT_THREADS=1
```

Para fins didáticos, o exemplo utiliza o usuário `postgres` e a senha `postgres`. Essa configuração deve ser utilizada exclusivamente em ambientes locais de estudo e desenvolvimento, sem exposição pública do banco de dados.

Para ambientes reais ou em nuvem, recomenda-se utilizar uma senha forte e exclusiva.

O arquivo `.env` é privado e não deve ser publicado no repositório. A senha inicial é aplicada quando o volume do PostgreSQL é criado pela primeira vez; alterar o `.env` posteriormente não altera automaticamente a senha de um banco existente.

### 6.4. Criar a rede Docker e iniciar PostgreSQL

A rede compartilhada precisa existir antes do Compose, pois foi declarada como externa.

```bash
docker network inspect engenharia_dados_network >/dev/null 2>&1 || docker network create engenharia_dados_network
cd 1_local_setup
docker compose config --quiet
docker compose up -d
docker compose ps
docker exec dbt_postgres pg_isready -U postgres -d dbt_db
cd ..
```

O resultado esperado de `pg_isready` contém `accepting connections`. Caso o banco ainda esteja inicializando, aguarde e repita a consulta. Se não iniciar, investigue `docker logs --tail 80 dbt_postgres` localmente.

| Acesso | Host | Porta |
|---|---|---:|
| dbt executado no terminal | localhost | 5433 |
| Airflow na rede Docker | dbt_postgres | 5432 |
| Banco de metadados do Airflow (host) | localhost | 5435 |

O Compose publica a porta 5433. Em ambiente local, utilize rede confiável e firewall; se precisar limitar o acesso à própria máquina, ajuste o mapeamento para `127.0.0.1:5433:5432` antes de iniciar o serviço. Não encaminhe publicamente portas de banco de dados.

### 6.5. Criar o perfil dbt standalone

Crie `2_data_warehouse/dw_dbt/profiles.yml` com o conteúdo abaixo (não sobrescreva um perfil existente):

```yaml
dw_dbt:
  target: dev
  outputs:
    dev:
      type: postgres
      host: "{{ env_var('DBT_HOST', 'localhost') }}"
      port: "{{ env_var('DBT_PORT', '5433') | int }}"
      user: "{{ env_var('DBT_USER', 'postgres') }}"
      password: "{{ env_var('DBT_PASSWORD') }}"
      dbname: dbt_db
      schema: public
      threads: "{{ env_var('DBT_THREADS', '1') | int }}"
```

O perfil conecta o projeto `dw_dbt` ao PostgreSQL. A senha é lida do ambiente e não precisa aparecer no YAML.

Na raiz, carregue as variáveis do arquivo `.env` que você criou e ativou para este projeto:

```bash
source 1_local_setup/.venv/bin/activate
set -a
source 1_local_setup/.env
set +a
cd 2_data_warehouse/dw_dbt
dbt debug --profiles-dir .
```

Use apenas o `.env` criado e revisado por você, porque `source` interpreta seu conteúdo como Bash. O resultado esperado é uma conexão bem-sucedida. Repita a ativação e a carga das variáveis quando abrir um novo terminal. Se a conexão falhar, confira a seção 13 antes de avançar.

## 7. Execução simplificada com dbt

Este caminho constrói o warehouse sem iniciar Airflow. É a opção inicial para máquinas com recursos limitados.

No diretório `2_data_warehouse/dw_dbt`, com o ambiente virtual e as variáveis da seção 6 ativos:

```bash
dbt deps --profiles-dir .
dbt parse --profiles-dir .
dbt seed --profiles-dir .
dbt build --profiles-dir . --exclude-resource-type seed
dbt docs generate --profiles-dir .
```

| Comando | Finalidade |
|---|---|
| `dbt deps` | Instalar pacotes declarados em `packages.yml` |
| `dbt parse` | Interpretar a estrutura e dependências do projeto |
| `dbt seed` | Carregar o CSV no banco |
| `dbt build` | Construir os modelos e executar testes configurados, se existirem; exclui a seed já carregada |
| `dbt docs generate` | Gerar catálogo e documentação técnica |

A carga inicial de aproximadamente 318 mil registros pode levar vários minutos. Não interrompa o processo apenas por estar demorando. Nas execuções de CI observadas, essa etapa foi a maior parte do tempo total.

Para explorar a documentação, opcionalmente execute:

```bash
dbt docs serve --profiles-dir . --port 8081
```

Abra `http://localhost:8081` em execução local ou encaminhe a porta 8081 de forma privada no Codespaces. Pressione `Ctrl+C` quando terminar. Os artefatos ficam em `target/`.

Para quem deseja apenas o Data Warehouse, siga agora para a seção 10 e depois para a seção 12. Não é necessário iniciar Airflow.

## 8. Execução completa com Airflow e Cosmos

Este caminho pressupõe o PostgreSQL funcionando e a preparação da seção 6. A execução standalone da seção 7 é opcional antes de usar Airflow. Não execute o dbt standalone simultaneamente com a DAG.

### 8.1. Preparar o projeto Airflow

A partir da raiz do repositório:

```bash
cd 3_airflow
cp -n .env.example .env
astro version
```

O projeto já possui Dockerfile, dependências e configuração Astro; não execute `astro dev init` sobre ele.

Confira se `3_airflow/.env` contém:

```dotenv
AIRFLOW__CORE__PARALLELISM=2
AIRFLOW__CORE__MAX_ACTIVE_TASKS_PER_DAG=1
AIRFLOW__CORE__MAX_ACTIVE_RUNS_PER_DAG=1
AIRFLOW_VAR_DBT_ENV=dev
AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION=True
```

Esses ajustes reduzem concorrência e evitam execução automática imediata de DAGs novas. O Dockerfile já define o ambiente dbt separado e `requirements.txt` declara Cosmos e o provider PostgreSQL.

Confira se `dbt/dw_dbt/dbt_project.yml`, `packages.yml`, seeds e models estão presentes na pasta `3_airflow`. O override monta essa cópia nos containers scheduler e dag-processor. Consulte o código em `dags/` para verificar a configuração do Cosmos, o perfil e a resolução das dependências. A conexão do Airflow substitui a configuração de acesso standalone quando o Cosmos usa o mapeamento de perfil por conexão; não reutilize um perfil com host `localhost` dentro do container.

### 8.2. Iniciar o ambiente

Ainda em `3_airflow`, para execução local:

```bash
export AIRFLOW__API__BASE_URL=http://localhost:8080
astro dev start --docker
astro dev ps
```

Para Codespaces, use a URL descrita na seção 9 no lugar da URL local, antes de iniciar. A primeira construção pode demorar devido à instalação das dependências e à obtenção das imagens.

Abra a interface em `http://localhost:8080` (local) ou na URL privada encaminhada (Codespaces). Utilize a autenticação de desenvolvimento indicada pelo Astro CLI. Não exponha a interface à internet sem proteção.

### 8.3. Configurar a conexão PostgreSQL no Airflow

Na interface do Airflow, abra a área de administração de conexões (Admin → Connections, conforme a interface disponível) e crie a conexão:

| Campo | Valor |
|---|---|
| Connection ID | docker_postgres_db |
| Connection Type | Postgres |
| Host | dbt_postgres |
| Database / Schema | dbt_db |
| Login | postgres |
| Password | Sua senha definida em `1_local_setup/.env` |
| Port | 5432 |

Salve a conexão. O banco analítico é `dbt_db`; o schema dos modelos dbt é `public`. A porta 5433 é para acesso a partir do terminal host, não para a comunicação entre containers.

Se a DAG não aparecer, consulte os erros de importação na interface ou use, na pasta `3_airflow`:

```bash
astro dev run dags list-import-errors
```

Caso os erros indiquem pacotes dbt ausentes ou incompatíveis, confira a configuração de instalação de dependências do Cosmos e o `packages.yml` da cópia utilizada pelo Airflow. Não altere versões ou replique perfis privados indiscriminadamente. O código da DAG é a referência para seu modo de carregamento.

### 8.4. Executar a DAG

1. Localize `dag_dw_dbt_dev` na interface.
2. Confira se não há execução ativa.
3. Habilite a DAG se necessário e dispare uma execução manual pelo botão Trigger DAG, verificando antes se o agendamento não iniciou outra execução.
4. Acompanhe as tarefas e seus logs na interface. O projeto tem agendamento diário, `catchup=False` e limite de uma execução simultânea.
5. Aguarde a conclusão e confira as contagens da seção 10.
6. Pause a DAG quando terminar os estudos para evitar novas execuções agendadas.

O Airflow coordena as tarefas; o dbt executa as transformações no PostgreSQL. Uma execução bem-sucedida não significa que todos os testes possíveis de qualidade estejam implementados.

## 9. Alternativa com GitHub Codespaces

A migração para Codespaces foi a solução adotada após falhas de memória durante a execução local do Airflow.

1. Abra o [repositório](https://github.com/thainams/projeto_data_warehouse_completo) no GitHub.
2. Caso queira editar o projeto sem acesso de escrita ao original, crie um fork.
3. Use **Code → Codespaces** para criar um ambiente e escolha a máquina de acordo com a disponibilidade e o orçamento. O pipeline completo foi validado com 4 núcleos e 16 GB de RAM; 2 núcleos e 8 GB foram usados para tarefas mais leves.
4. Aguarde a preparação do devcontainer. A configuração versionada inclui Ubuntu 24.04, Python 3.13 e Docker-in-Docker. Confira `docker info`, `uv --version` e, para Airflow, `astro version`. Instale apenas as ferramentas ausentes pelas instruções oficiais da seção 5.
5. Use o Bash do Codespace, na pasta raiz do repositório, e siga a seção 6. Não utilize o PowerShell local para os comandos Linux.
6. Escolha a execução dbt standalone (seção 7) ou completa (seção 8).

Antes de `astro dev start --docker`, na pasta `3_airflow`, configure a URL da interface:

```bash
export AIRFLOW__API__BASE_URL="https://${CODESPACE_NAME}-8080.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}"
```

Verifique se as variáveis do Codespaces existem e se a URL corresponde à porta 8080 na aba **Ports**. O override do projeto utiliza essa variável. Mantenha a porta privada e abra a interface pelo endereço encaminhado. Não coloque a URL de um Codespace específico no repositório.

> **Controle de custos:** a franquia e a cobrança dependem da conta, do tamanho da máquina e do armazenamento. Consulte [Billing do Codespaces](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces), configure um orçamento com bloqueio de gastos quando disponível e pare a máquina ao terminar. Fechar a aba do navegador não encerra necessariamente o Codespace. O armazenamento pode continuar sendo contabilizado enquanto a máquina estiver parada.

## 10. Validação e resultados

### 10.1. Consultar o Data Warehouse

Com PostgreSQL em execução, em qualquer diretório do Bash:

```bash
docker exec -it dbt_postgres psql -U postgres -d dbt_db -P pager=off
```

Dentro do `psql`, liste os objetos e consulte os indicadores mensais:

```sql
\dt public.*
\dv public.*
SELECT * FROM public.mart_monthly_kpis LIMIT 10;
```

Para verificar as contagens, execute:

```sql
SELECT 'Airline_Delay_Cause' AS objeto, COUNT(*) AS registros FROM public.airline_delay_cause
UNION ALL SELECT 'stg_airline_delay_cause', COUNT(*) FROM public.stg_airline_delay_cause
UNION ALL SELECT 'int_dim_airport', COUNT(*) FROM public.int_dim_airport
UNION ALL SELECT 'int_dim_carrier', COUNT(*) FROM public.int_dim_carrier
UNION ALL SELECT 'int_dim_month', COUNT(*) FROM public.int_dim_month
UNION ALL SELECT 'int_fct_flight_delays', COUNT(*) FROM public.int_fct_flight_delays
UNION ALL SELECT 'mart_airport_performance', COUNT(*) FROM public.mart_airport_performance
UNION ALL SELECT 'mart_carrier_performance', COUNT(*) FROM public.mart_carrier_performance
UNION ALL SELECT 'mart_delay_causes_long', COUNT(*) FROM public.mart_delay_causes_long
UNION ALL SELECT 'mart_delay_causes_share_month', COUNT(*) FROM public.mart_delay_causes_share_month
UNION ALL SELECT 'mart_monthly_kpis', COUNT(*) FROM public.mart_monthly_kpis;
```

Se a seed estiver registrada com nome entre aspas e letras maiúsculas, use o identificador exato mostrado por `\dt`, por exemplo `public."Airline_Delay_Cause"`. Saia com `\q`.

### 10.2. Resultados de referência

| Objeto | Registros |
|---|---:|
| Airline_Delay_Cause | 318.017 |
| stg_airline_delay_cause | 318.017 |
| int_dim_airport | 421 |
| int_dim_carrier | 30 |
| int_dim_month | 228 |
| int_fct_flight_delays | 318.017 |
| mart_airport_performance | 420 |
| mart_carrier_performance | 29 |
| mart_delay_causes_long | 1.590.085 |
| mart_delay_causes_share_month | 228 |
| mart_monthly_kpis | 228 |

Na execução completa observada em Codespaces, a DAG concluiu **11 de 11 tarefas em 21 minutos e 23 segundos**. As contagens foram comparadas com o ambiente anterior. Isso verifica quantidades, não equivalência integral dos valores. O objeto legado `my_first_dbt_model` não integra esta lista. Tempos e resultados podem mudar se os dados ou modelos forem alterados.

## 11. Integração contínua

```mermaid
flowchart LR
    A["Push / PR na main"] --> B["dbt-compile"]
    B --> C["dbt-build"]
    C --> D["PostgreSQL temporário"]
    D --> E["Debug / Seed / Build"]
    E --> F["Documentação dbt"]
    classDef ci fill:#7e22ce,color:#fff,stroke:#581c87
    class B,C,E ci
```

O [workflow](.github/workflows/ci.yml) é acionado por push e pull request para `main`, com execução manual também configurada. O primeiro job interpreta o projeto com `dbt deps` e `dbt parse`. O segundo prepara um PostgreSQL 17 temporário, verifica conexão, carrega dados, constrói modelos e gera documentação. Os artefatos `index.html`, `manifest.json` e `catalog.json` ficam disponíveis por sete dias.

Quatro execuções de CI foram validadas durante a implementação inicial. Para acompanhar uma nova execução, abra a aba **Actions** do GitHub e consulte os logs de cada job. O acionamento manual não foi validado no desenvolvimento original.

O workflow não executa o DAG do Airflow nem realiza deploy. Portanto, trata-se de CI, não de CD. Embora `dbt build` suporte testes, os logs observados não demonstraram execução de testes de dados dbt nas rodadas validadas.

## 12. Encerramento e segurança

Confirme que não há execução de DAG ou dbt em andamento. Se estiver utilizando Airflow, na pasta `3_airflow` execute:

```bash
astro dev stop
```

Depois, na pasta `1_local_setup`, execute:

```bash
docker compose stop
docker ps
```

Se utilizou somente dbt, basta encerrar o servidor de documentação (se estiver ativo) e parar o PostgreSQL. Para sair do ambiente virtual, use `deactivate` quando ele estiver ativo. No Codespaces, selecione **Stop codespace** no [painel de Codespaces](https://github.com/codespaces).

Os volumes devem ser preservados para reutilização. Não use `docker compose down -v`, `astro dev kill` ou limpeza indiscriminada de volumes se deseja manter os dados. Não publique arquivos `.env`, `profiles.yml` contendo credenciais, configurações privadas, backups ou chaves. Mantenha cópias externas protegidas quando precisar preservar o estado dos bancos.

## 13. Troubleshooting

| Sintoma | Diagnóstico / ação |
|---|---|
| `OOMKilled` no scheduler, exit 137 | Investigue falta de memória. Mantenha concorrência reduzida, pare serviços desnecessários e utilize o caminho standalone ou uma máquina maior. O código 137 isolado não comprova OOM. |
| Rede Docker externa inexistente | Crie `engenharia_dados_network` conforme seção 6.4. |
| Porta já em uso | Confira `docker ps` e os serviços locais. O projeto utiliza 5433, 5435 e 8080; ajuste os mapeamentos e clientes de forma consistente se necessário. |
| `dbt debug` falha | Verifique banco ativo, variáveis carregadas, perfil, senha e porta 5433. |
| Airflow não conecta ao warehouse | Confira `docker_postgres_db`, host `dbt_postgres`, porta 5432 e rede compartilhada. |
| DAG não aparece | Consulte erros de importação, montagem do projeto dbt, dependências Cosmos e configuração do perfil. |
| Interface do Codespaces não funciona | Confira a URL encaminhada e `AIRFLOW__API__BASE_URL`; mantenha a porta privada. |
| Seed demora | A carga inicial pode ser lenta. Acompanhe os logs e os recursos antes de interromper. |

Veja [Troubleshooting](docs/03_troubleshooting.md) para os casos enfrentados durante o desenvolvimento.

## 14. Documentação e créditos

- [Manual operacional](docs/01_manual_operacional.md): início e encerramento do ambiente já configurado.
- [Arquitetura técnica](docs/02_arquitetura.md): diagramas Mermaid, modelagem e infraestrutura.
- [Troubleshooting](docs/03_troubleshooting.md): problemas, diagnósticos e soluções.
- [Documentação dbt](https://docs.getdbt.com/), [Airflow](https://airflow.apache.org/docs/), [Cosmos](https://astronomer.github.io/astronomer-cosmos/) e [Docker](https://docs.docker.com/): referências das ferramentas.

**Autoria e créditos:** projeto desenvolvido por Thainá Oliveira durante o estudo do [Projeto Final — Manual da Engenharia de Dados, de Walter](https://github.com/Walterbiel/Projeto-Final-Manual-da-Eng-de-dados---Airflow-Docker-e-DBT). As contribuições deste repositório incluem adaptação de infraestrutura, migração para Codespaces, investigação de falhas, integração contínua, validação de contagens e documentação.

**Nota de reprodutibilidade:** o pipeline dbt, a execução completa do Airflow no ambiente de referência e a CI foram validados durante o desenvolvimento. Este guia de instalação a partir de um clone novo foi elaborado com base nas configurações versionadas e nos procedimentos observados, mas não foi reexecutado integralmente em uma máquina limpa. Não representa garantia de compatibilidade com todos os sistemas ou versões futuras. A restauração integral dos backups também não foi validada.

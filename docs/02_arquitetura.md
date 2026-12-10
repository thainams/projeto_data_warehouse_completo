
# Arquitetura técnica

## 1. Visão geral

O projeto implementa uma arquitetura de Engenharia de Dados voltada ao processamento, transformação e disponibilização de dados sobre atrasos aéreos em um Data Warehouse.

A solução segue uma abordagem ELT (Extract, Load and Transform), na qual os dados de origem são carregados no PostgreSQL e posteriormente transformados utilizando dbt.

A orquestração é realizada pelo Apache Airflow em conjunto com Astronomer Cosmos, enquanto o GitHub Actions é responsável pela integração contínua.

## 2. Arquitetura da infraestrutura

```mermaid
flowchart TD
    LOCAL["Ambiente local - Linux ou WSL2"]
    CLOUD["GitHub Codespaces"]
    DOCKER["Docker"]

    LOCAL --> DOCKER
    CLOUD --> DOCKER

    subgraph SERVICOS["Serviços conteinerizados"]
        AIR["Apache Airflow"]
        COS["Astronomer Cosmos"]
        DBT["dbt Core"]
        META[("PostgreSQL 15 - Metadados")]
        DW[("PostgreSQL 17 - Data Warehouse")]

        AIR --> COS
        COS --> DBT
        AIR --> META
        DBT --> DW
    end

    DOCKER --> AIR
    DOCKER --> META
    DOCKER --> DW

    CSV["CSV - Airline Delay Cause"]
    SQL["Consumo analítico - SQL e BI"]

    CSV -->|dbt seed| DW
    DW --> SQL

    classDef env fill:#475569,color:#fff,stroke:#334155
    classDef orchestration fill:#c2410c,color:#fff,stroke:#9a3412
    classDef database fill:#1d4ed8,color:#fff,stroke:#1e40af
    classDef analytics fill:#047857,color:#fff,stroke:#065f46

    class LOCAL,CLOUD,DOCKER,CSV env
    class AIR,COS,DBT orchestration
    class META,DW database
    class SQL analytics
```

Os serviços do Airflow e do Data Warehouse comunicam-se por meio de uma rede Docker compartilhada.

O PostgreSQL utilizado pelo Airflow armazena os metadados da orquestração, enquanto uma instância independente do PostgreSQL armazena os dados analíticos.

O GitHub Codespaces funciona como uma alternativa ao ambiente local, especialmente em máquinas com recursos computacionais limitados.

As ferramentas de BI representam uma possibilidade de consumo dos dados, não uma integração implementada neste projeto.

## 3. Fluxo de processamento dos dados

```mermaid
flowchart TD
    CSV["CSV - Airline Delay Cause"]

    SEED["Seed - Airline_Delay_Cause"]
    STG["Staging - stg_airline_delay_cause"]

    INT["Intermediate - Modelagem dimensional"]

    D1["Dimensão aeroporto"]
    D2["Dimensão companhia aérea"]
    D3["Dimensão mês"]
    F1["Fato de atrasos"]

    MART["Camada de Data Marts"]

    M1["Desempenho de aeroportos"]
    M2["Desempenho de companhias"]
    M3["Causas de atrasos"]
    M4["Participação mensal das causas"]
    M5["Indicadores mensais"]

    BI["Consumo analítico"]

    CSV --> SEED
    SEED --> STG
    STG --> INT

    INT --> D1
    INT --> D2
    INT --> D3
    INT --> F1

    D1 --> MART
    D2 --> MART
    D3 --> MART
    F1 --> MART

    MART --> M1
    MART --> M2
    MART --> M3
    MART --> M4
    MART --> M5

    M1 --> BI
    M2 --> BI
    M3 --> BI
    M4 --> BI
    M5 --> BI

    classDef source fill:#475569,color:#fff,stroke:#334155
    classDef staging fill:#1d4ed8,color:#fff,stroke:#1e40af
    classDef intermediate fill:#7e22ce,color:#fff,stroke:#581c87
    classDef analytics fill:#047857,color:#fff,stroke:#065f46

    class CSV,SEED source
    class STG staging
    class INT,D1,D2,D3,F1 intermediate
    class MART,M1,M2,M3,M4,M5,BI analytics
```

Este diagrama representa o fluxo conceitual entre as camadas. As dependências exatas entre os modelos devem ser consultadas nos arquivos SQL, nas referências `ref()` e na documentação gerada pelo dbt.

### 3.1. Seed

Responsável pela carga inicial dos dados provenientes do arquivo CSV para o PostgreSQL.

Objeto:

- `Airline_Delay_Cause`

### 3.2. Staging

Responsável pela preparação e padronização dos dados de origem para as etapas posteriores de transformação.

Objeto:

- `stg_airline_delay_cause`

### 3.3. Intermediate

Responsável pela organização dos dados em uma estrutura dimensional, separando dimensões e fatos para facilitar o consumo analítico.

Dimensões:

- `int_dim_airport`
- `int_dim_carrier`
- `int_dim_month`

Tabela fato:

- `int_fct_flight_delays`

### 3.4. Data Marts

Responsável pela disponibilização de dados orientados às necessidades analíticas.

| Modelo | Finalidade |
|---|---|
| `mart_airport_performance` | Análise do desempenho dos aeroportos |
| `mart_carrier_performance` | Análise do desempenho das companhias aéreas |
| `mart_delay_causes_long` | Análise das causas de atrasos |
| `mart_delay_causes_share_month` | Participação mensal das causas de atrasos |
| `mart_monthly_kpis` | Indicadores mensais de desempenho |

As definições exatas das métricas e granularidades estão presentes nos modelos SQL do projeto.

## 4. Tecnologias utilizadas e suas responsabilidades

| Tecnologia | Responsabilidade na arquitetura |
|---|---|
| Python | Ambiente de execução das ferramentas e bibliotecas |
| uv | Gerenciamento de dependências e ambientes virtuais |
| SQL | Transformação e modelagem dos dados |
| PostgreSQL | Armazenamento relacional dos dados e metadados |
| dbt Core | Organização, transformação e documentação dos modelos SQL |
| Apache Airflow | Agendamento, orquestração e monitoramento do pipeline |
| Astronomer Cosmos | Integração dos modelos dbt às tarefas do Airflow |
| Astro CLI | Gerenciamento do ambiente de desenvolvimento do Airflow |
| Docker | Isolamento e padronização dos serviços |
| Git | Controle de versão do código |
| GitHub | Hospedagem e colaboração no repositório |
| GitHub Codespaces | Ambiente de desenvolvimento e processamento em nuvem |
| GitHub Actions | Integração contínua e validação automatizada do pipeline |

## 5. Configuração técnica da infraestrutura

A tabela apresenta as configurações utilizadas no ambiente em que o pipeline foi executado com sucesso.

| Componente | Configuração |
|---|---|
| Ambiente | GitHub Codespaces |
| Infraestrutura | Docker-in-Docker |
| Python | 3.13.18 |
| Gerenciador de dependências | uv |
| Astro CLI | 1.48.0 |
| dbt Core standalone | 1.12.8 |
| Adapter PostgreSQL standalone | 1.11.0 |
| Adapter PostgreSQL no Airflow | 1.9.0 |
| Astro Runtime | 3.1-8 |
| Apache Airflow | 3.1.4+astro.1 |
| Executor | LocalExecutor |
| Data Warehouse | PostgreSQL 17.12 |
| Metadados do Airflow | PostgreSQL 15.20 |
| Banco analítico | dbt_db |
| Schema | public |
| Porta externa do Data Warehouse | 5433 |
| Porta interna do Data Warehouse | 5432 |
| Porta externa dos metadados | 5435 |
| Rede Docker | engenharia_dados_network |

Os volumes Docker permitem preservar os dados entre reinicializações dos containers.

Os nomes dos volumes podem variar conforme o ambiente e a configuração do projeto.

As credenciais e configurações privadas não são versionadas no repositório.

## 6. Orquestração do pipeline

O Apache Airflow é responsável pelo gerenciamento da execução do pipeline.

O Astronomer Cosmos integra o projeto dbt ao Airflow, permitindo representar os modelos e suas dependências como tarefas de uma DAG.

### Configurações da DAG

| Parâmetro | Configuração |
|---|---|
| DAG ID | dag_dw_dbt_dev |
| Agendamento | @daily |
| Catchup | False |
| Tentativas adicionais em caso de falha | 2 |
| Execuções simultâneas da DAG | 1 |
| Tarefas simultâneas por DAG | 1 |
| Paralelismo global do Airflow | 2 |
| Threads do dbt | 1 |

A redução do paralelismo foi utilizada como estratégia para limitar o consumo simultâneo de recursos computacionais.

## 7. Integração contínua (CI)

```mermaid
flowchart TD
    A["Push ou Pull Request na main"]
    B["GitHub Actions"]
    C["Job dbt-compile"]
    D["Instalação de dependências"]
    E["dbt deps e dbt parse"]

    F["Job dbt-build"]
    G[("PostgreSQL 17 temporário")]
    H["dbt debug"]
    I["dbt seed"]
    J["dbt build"]
    K["dbt docs generate"]
    L["Publicação dos artefatos"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    F --> G
    F --> H
    G --> H

    H --> I
    I --> J
    J --> K
    K --> L

    classDef git fill:#475569,color:#fff,stroke:#334155
    classDef ci fill:#7e22ce,color:#fff,stroke:#581c87
    classDef database fill:#1d4ed8,color:#fff,stroke:#1e40af
    classDef result fill:#047857,color:#fff,stroke:#065f46

    class A git
    class B,C,D,E,F,H,I,J,K ci
    class G database
    class L result
```

O workflow de integração contínua está disponível em:

`.github/workflows/ci.yml`

A execução utiliza Python 3.13, uv e uma instância temporária do PostgreSQL 17.

### Etapas da integração contínua

1. Instalação das dependências.
2. Resolução das dependências do dbt.
3. Validação da estrutura do projeto com `dbt parse`.
4. Inicialização do serviço PostgreSQL.
5. Validação da conexão com o banco.
6. Carga dos dados de origem.
7. Construção dos modelos dbt.
8. Geração da documentação.
9. Disponibilização dos artefatos.

Os artefatos gerados são mantidos por sete dias:

- `index.html`
- `manifest.json`
- `catalog.json`

A integração contínua é executada independentemente do Codespaces e não depende da infraestrutura local do desenvolvedor.

O workflow também possui acionamento manual configurado, embora essa modalidade não tenha sido validada.

### Limites da integração contínua

- Não executa a DAG do Apache Airflow.
- Não realiza implantação automática em produção.
- Os logs das execuções validadas não demonstraram execução de testes de dados dbt.

Portanto, a implementação caracteriza-se como integração contínua (CI), e não como um pipeline completo de CI/CD.

## 8. Limitações de infraestrutura

Durante a execução local, um notebook com 8 GB de memória RAM apresentou limitações ao executar simultaneamente os serviços necessários para a orquestração do pipeline.

O scheduler do Airflow sofreu encerramento por falta de memória, identificado como OOMKilled, com código de saída 137.

Foram adotadas as seguintes estratégias:

- Redução do paralelismo do Airflow.
- Limitação das threads utilizadas pelo dbt.
- Redução da quantidade de tarefas simultâneas.
- Migração do ambiente para o GitHub Codespaces.

A execução completa do pipeline foi validada no Codespaces utilizando uma máquina com 4 núcleos e 16 GB de memória RAM.

Essa configuração representa uma referência prática de execução bem-sucedida, não um requisito mínimo comprovado.

Para ambientes com recursos limitados, recomenda-se avaliar inicialmente a execução isolada do PostgreSQL e do dbt, sem iniciar toda a infraestrutura do Airflow.

## 9. Resultados da execução

| Objeto | Quantidade de registros |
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

A execução da DAG foi concluída com sucesso:

- Tarefas concluídas: 11 de 11.
- Tempo observado de execução: 21 minutos e 23 segundos.

As contagens dos registros foram comparadas entre o ambiente local e o ambiente migrado para o Codespaces.

Essa comparação valida a correspondência das quantidades de registros, não a equivalência integral de todos os valores.

O objeto legado `my_first_dbt_model` não faz parte das 11 contagens apresentadas.

## 10. Documentação complementar

- [README e instruções de utilização](../README.md)
- [Manual operacional](01_manual_operacional.md)
- [Troubleshooting](03_troubleshooting.md)

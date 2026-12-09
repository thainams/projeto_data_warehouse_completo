# Arquitetura técnica

## Visão lógica

```mermaid
flowchart TD
 S[CSV de atrasos aéreos] --> SE[Seed Airline_Delay_Cause]
 SE --> ST[stg_airline_delay_cause]
 ST --> I[Camada intermediária]
 I --> D[Dimensões aeroporto, companhia, mês]
 I --> F[Fato de atrasos]
 D --> M[Marts]
 F --> M
 A[Airflow e Cosmos] -. Orquestração dbt .-> I
 A --> P[(PostgreSQL 15: metadados)]
 SE -. Armazenamento .-> W[(PostgreSQL 17: warehouse)]
 M -. Armazenamento .-> W
```

Diagrama conceitual por camadas, não representação exata dos `ref()` de cada modelo.

## Camadas

| Camada | Objetos |
|---|---|
| Seed | Airline_Delay_Cause |
| Staging | stg_airline_delay_cause |
| Dimensões | int_dim_airport, int_dim_carrier, int_dim_month |
| Fato | int_fct_flight_delays |
| Marts | mart_airport_performance, mart_carrier_performance, mart_delay_causes_long, mart_delay_causes_share_month, mart_monthly_kpis |

O staging prepara os dados para transformação; dimensões e fato organizam a análise; marts disponibilizam visões analíticas por aeroporto, companhia, mês e causa. As definições exatas de métricas e granularidade devem ser consultadas nos arquivos SQL/dbt. O objeto legado `my_first_dbt_model` não faz parte das 11 contagens validadas.

## Infraestrutura

| Componente | Configuração observada |
|---|---|
| Ambiente | Codespaces, Docker-in-Docker |
| Python / CLI | Python 3.13.18, uv, Astro CLI 1.48.0 |
| dbt standalone | Core 1.12.8, adapter postgres 1.11.0 |
| dbt no Airflow | adapter postgres 1.9.0 |
| Airflow | Runtime Astro 3.1-8, Airflow 3.1.4+astro.1, Cosmos, LocalExecutor |
| Warehouse | PostgreSQL 17.12, dbt_db/public, dbt_postgres, 5433 externa/5432 interna |
| Metadados | PostgreSQL 15.20, porta externa 5435 |
| Rede | engenharia_dados_network |
| DAG | dag_dw_dbt_dev, @daily, catchup=False, max_active_runs=1, max_active_tasks=1, retries=2 |
| Recursos | paralelismo global 2, dbt threads 1 |

Volumes do ambiente existente: `1_local_setup_postgres_data`, `3-airflow_b6cbd0_postgres_data`, `3-airflow_b6cbd0_airflow_logs`. O nome dos volumes pode variar em instalações novas.

## CI

```mermaid
flowchart LR
 A[Push ou pull request main] --> B[dbt-compile: deps e parse]
 B --> C[dbt-build: PostgreSQL efêmero]
 C --> D[debug, seed e build]
 D --> E[docs generate]
 E --> F[Artefatos por 7 dias]
```

O workflow `.github/workflows/ci.yml` usa Python 3.13, uv e serviço PostgreSQL 17. Também possui acionamento manual configurado, não testado. Não é CD: não publica automaticamente um ambiente produtivo. Os logs verificados não demonstram execução de testes de dados dbt. O artefato reúne index.html, manifest.json e catalog.json. A integração contínua é independente do Codespace e não executa o DAG Airflow.

# Data Warehouse de atrasos aéreos

Projeto educacional de Engenharia de Dados que transforma registros de atrasos de voos em modelos analíticos para acompanhar desempenho de aeroportos, companhias aéreas e causas de atrasos.

## Objetivo

Construir um pipeline reproduzível de transformação de dados, com armazenamento relacional, modelagem dimensional, orquestração e integração contínua.

## Arquitetura

```mermaid
flowchart LR
 A[CSV Airline_Delay_Cause] --> B[dbt seed / PostgreSQL]
 B --> C[Staging]
 C --> D[Dimensões e fato]
 D --> E[Marts analíticos]
 F[Airflow + Cosmos] -. Orquestra .-> C
 G[GitHub Actions] -. Valida em ambiente independente .-> E
```

## Tecnologias

Python 3.13, uv, SQL, PostgreSQL 17, dbt Core, Apache Airflow 3, Astronomer Cosmos, Astro CLI, Docker, GitHub Codespaces e GitHub Actions. O PostgreSQL 15 armazena os metadados do Airflow, separadamente do warehouse.

## Resultados validados

| Objeto | Registros |
|---|---:|
| Seed Airline_Delay_Cause | 318.017 |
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

O DAG concluiu 11 de 11 tarefas em 21min23s. As contagens dos 11 objetos foram comparadas com o ambiente anterior; isso não constitui comparação integral dos valores. Quatro execuções de CI foram confirmadas com sucesso antes da última alteração de segurança do .gitignore. O fluxo de CI prepara o ambiente, interpreta o projeto dbt, carrega a seed, constrói modelos e gera documentação; não há implantação automática nem evidência de execução de testes de dados dbt nessas rodadas.

## Estrutura

- `1_local_setup/`: ambiente Python e PostgreSQL do warehouse.
- `2_data_warehouse/dw_dbt/`: projeto dbt.
- `3_airflow/`: configuração da orquestração.
- `.devcontainer/`: ambiente Codespaces.
- `.github/workflows/ci.yml`: integração contínua.
- `docs/`: documentação técnica e portfólio.

## Documentação

- [Manual operacional](docs/01_manual_operacional.md)
- [Backup e recuperação](docs/02_backup_e_recuperacao.md)
- [Arquitetura](docs/03_arquitetura.md)
- [Troubleshooting](docs/04_troubleshooting.md)
- [Apresentação para portfólio](docs/05_portfolio.md)

## Segurança e operação

Credenciais e backups não devem ser versionados. Consulte os arquivos de exemplo e o manual para configuração. O ambiente de referência é o GitHub Codespaces; o ambiente Windows/WSL original foi descontinuado. A execução completa da orquestração foi validada em máquina de 4 núcleos e 16 GB de RAM.

## Créditos

Projeto desenvolvido por Thainá Oliveira durante o estudo do [Projeto Final — Manual da Engenharia de Dados, de Walter](https://github.com/Walterbiel/Projeto-Final-Manual-da-Eng-de-dados---Airflow-Docker-e-DBT). As adaptações de infraestrutura, migração, validações, CI e documentação descrevem o trabalho realizado neste repositório. Não se trata de uma solução comercial em produção.

# Apresentação para portfólio

## Data Warehouse de atrasos aéreos — Engenharia de Dados

**Contexto:** projeto educacional orientado pelo Manual da Engenharia de Dados de Walter, com adaptações próprias de infraestrutura, orquestração e integração contínua.

**Problema:** transformar registros de atrasos de voos em dados organizados para análise de desempenho, com execução reproduzível e controle de dependências.

**Solução:** arquitetura em PostgreSQL e dbt, com camadas de staging, dimensões, fato e marts. Orquestração via Apache Airflow e Cosmos; ambiente Docker no GitHub Codespaces e validação automática com GitHub Actions.

**Minha contribuição:** adaptação de um ambiente local com limitações de memória para infraestrutura remota; diagnóstico de OOM, ajustes de concorrência, migração e conferência de contagens, implementação do workflow de CI, proteção de configurações e documentação operacional.

**Resultados:** 318.017 registros de origem; 1.590.085 registros no mart de causas em formato longo; 11 objetos com contagens validadas; DAG 11/11 em 21min23s; quatro execuções de CI confirmadas. Não houve teste integral de restauração dos backups nem deploy automatizado.

**Tecnologias:** SQL, Python, PostgreSQL, dbt, Airflow, Cosmos, Docker, Git, GitHub Actions e Codespaces.

[Repositório do projeto](https://github.com/thainams/projeto_data_warehouse_completo)

## Texto curto para o portfólio

Desenvolvi um Data Warehouse de atrasos aéreos como projeto de estudo em Engenharia de Dados, utilizando PostgreSQL, dbt, Airflow e Docker. Estruturei camadas de transformação e marts analíticos a partir de 318 mil registros. Diante das limitações do ambiente local, migrei a infraestrutura para GitHub Codespaces, validei a execução do pipeline e implementei integração contínua com GitHub Actions. O projeto evidencia minha capacidade de modelar dados, investigar falhas de infraestrutura e construir processos reproduzíveis.

## Roteiro de apresentação (6 slides)

1. Contexto e objetivo: transformar registros de atrasos em dados analíticos confiáveis e organizados.
2. Arquitetura: CSV → PostgreSQL/dbt → staging → dimensões/fato → marts; Airflow/Cosmos orquestram.
3. Modelagem: apresentar os cinco marts e as 318.017 linhas de origem, destacando a tabela longa de causas.
4. Desafio técnico: scheduler OOMKilled, diagnóstico e migração para Codespaces; explicar limites de recursos.
5. Resultados e CI: 11/11 tarefas, 21min23s, contagens equivalentes, quatro CI bem-sucedidas. Explicar o que não foi testado.
6. Aprendizados e próximos passos: documentação, reprodutibilidade, segurança e aplicação futura em projeto autoral de dados urbanos.

## Sugestões de evidências visuais (somente se já disponíveis)

Captura do DAG bem-sucedido, gráfico de dependências dbt, execução verde do Actions e diagrama da arquitetura. Oculte URLs privadas, credenciais, dados pessoais e tokens. Não é necessário iniciar o Codespace para criar novos prints agora.

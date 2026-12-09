# Troubleshooting — problemas, diagnóstico e soluções

| Problema observado | Diagnóstico | Solução aplicada | Evidência / limite |
|---|---|---|---|
| Scheduler interrompido durante seed no notebook de 8 GB | Exit 137 e OOMKilled=true | Migração WSL/Docker Desktop para Codespaces; máquina de 16 GB para execução integral | DAG 11/11, 21min23s |
| Necessidade de limitar consumo no Airflow | Concorrência e memória da infraestrutura | Paralelismo global 2, uma tarefa e uma execução ativa por DAG, dbt threads 1 | Pipeline bem-sucedido; não prova desempenho para outras cargas |
| Acesso à interface Airflow atrás do proxy | URL base inadequada ao encaminhamento HTTPS do Codespaces | AIRFLOW__API__BASE_URL no ambiente e override; export antes do start; porta privada | Acesso operacional na configuração utilizada |
| Migração dos dados | Risco de divergência entre ambientes | Dumps e comparação de contagens de 11 objetos | Contagens equivalentes, não comparação célula a célula |
| Aviso de Node.js 20 no Actions | Versões antigas das actions | checkout v5, setup-python v6, upload-artifact v6 via PR #1 | PR mesclado; quatro execuções bem-sucedidas antes do commit final de .gitignore |
| CI demorada | Seed domina duração | Medição do gargalo, sem otimização prematura | Primeira CI 20min06s; seed 18min53s (~94%) |
| Segurança das configurações privadas | Risco de perda ou exposição de credenciais | Backup criptografado e armazenamento externo ao repositório | Integridade e descriptografia validadas; restauração integral não testada |
| pg_restore ausente no Ubuntu local | Cliente não instalado | Uso das imagens PostgreSQL já disponíveis no Codespaces para listar catálogos | Quatro catálogos legíveis; restauração integral adiada |

## Diagnóstico rápido

`docker ps -a` para estado dos containers; `docker stats --no-stream` para consumo; `df -h / /workspaces` para disco; `docker exec dbt_postgres pg_isready -U postgres -d dbt_db` para disponibilidade do warehouse; `git --no-pager status` para estado do código. Para investigar OOM de um container específico, `docker inspect --format '{{.State.OOMKilled}} {{.State.ExitCode}}' NOME_DO_CONTAINER`. Evite imprimir todo o ambiente de containers, pois pode conter segredos.

## Aprendizados

Separar infraestrutura de dados e metadados, dimensionar recursos a partir de evidências, validar uma migração com medidas comparáveis, distinguir CI de CD e controlar arquivos privados. O commit `a885afc` reforça a exclusão de backups e arquivos GPG. O ambiente local antigo foi removido após inventário do projeto e preservação da versão atual; nenhuma restauração completa adicional foi realizada.

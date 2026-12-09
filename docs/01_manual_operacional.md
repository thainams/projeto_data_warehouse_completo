# Manual operacional — Codespaces

## Ambiente de referência

Repositório: https://github.com/thainams/projeto_data_warehouse_completo, branch main. Utilize o Codespace associado ao repositório. Raiz: `/workspaces/projeto_data_warehouse_completo`. Utilize o Bash do Codespace, não o PowerShell local. O ambiente antigo WSL/Docker Desktop foi descontinuado.

## Inicialização

1. Abra https://github.com/codespaces e inicie o Codespace existente (não crie outro sem necessidade). Para edição, 2 núcleos/8 GB; para pipeline completo, utilize a configuração validada de 4 núcleos/16 GB. Consulte a franquia e mantenha o bloqueio de gastos.
2. Na raiz, confira `git --no-pager status`, `docker ps -a` e `docker volume ls`. Não recrie volumes existentes.
3. Inicie o warehouse:

```bash
cd /workspaces/projeto_data_warehouse_completo/1_local_setup
docker compose config --quiet
docker compose up -d
docker exec dbt_postgres pg_isready -U postgres -d dbt_db
```

O resultado esperado é `accepting connections`. O perfil dbt standalone usa o acesso ao warehouse pela porta 5433; dentro da rede Docker, o host é `dbt_postgres` e a porta 5432.

4. Para executar dbt diretamente (opcional, não simultaneamente com o DAG):

```bash
cd /workspaces/projeto_data_warehouse_completo
source 1_local_setup/.venv/bin/activate
cd 2_data_warehouse/dw_dbt
dbt debug --profiles-dir .
```

O comando verifica configuração e conexão. Para reconstrução intencional, `dbt deps`, `dbt seed` e `dbt build --exclude resource_type:seed`, sempre com o perfil correto; a seed pode demorar. Não reconstrua se apenas deseja consultar dados.

5. Para iniciar Airflow:

```bash
cd /workspaces/projeto_data_warehouse_completo/3_airflow
export AIRFLOW__API__BASE_URL="https://${CODESPACE_NAME}-8080.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}"
astro dev start --docker
```

O export reproduz a configuração de URL usada no Codespace, dependendo das variáveis do ambiente. Confira se `.env` e o override de compose apontam para a URL atual. A porta 8080 deve permanecer privada. Abra a URL encaminhada na aba Ports do VS Code. A conexão `docker_postgres_db` deve apontar para `dbt_postgres:5432`. Use o DAG `dag_dw_dbt_dev`, atualmente mantido pausado ao final das validações. Para execução manual, confirme que não há execução ativa, habilite conforme necessário, dispare uma única execução e acompanhe os logs. Pause ao terminar para evitar execuções automáticas.

## Encerramento

Confirme que não existem tarefas em andamento. Na pasta `3_airflow`, use `astro dev stop` (procedimento de parada sem intenção de apagar volumes); na pasta `1_local_setup`, use `docker compose stop`. Confira `docker ps` e `docker ps -a`. Não utilize `docker compose down -v`, `astro dev kill` ou comandos de prune de volumes. Em seguida, use Stop codespace no GitHub. Fechar a aba do navegador não é equivalente a parar a máquina.

## Observações

O histórico comprova a execução do pipeline e a parada dos containers; a sequência acima foi organizada como manual e não foi reexecutada integralmente após sua redação. Em um Codespace novo, será necessário configurar as variáveis de ambiente, instalar as dependências e preparar os volumes antes de executar o pipeline.

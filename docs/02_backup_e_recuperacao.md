# Backup e recuperação

## Inventário em 09/12/2026

Local externo ao Codespace e ao OneDrive: pasta de backups do Windows, organizada por projeto e data.

| Arquivo | Finalidade | SHA-256 |
|---|---|---|
| backup_airflow_metadados.dump | Metadados anteriores | 74792296d1a49fa56f7b8b74114d502dd3162704dbaff2cd45014491e8146661 |
| backup_airflow_pos_sucesso.dump | Metadados finais | 97e5a384dd9d99046b7a0f1de51e6c10ecdc2686066e8d4903f5a760430082fb |
| backup_dbt_atualizado.dump | Warehouse anterior | f0a08580d21fb380a054549e918b46e69c381479be4083b294c1e64a259316a0 |
| backup_dbt_pos_airflow.dump | Warehouse final | daf3ee179a58efd70f750113fffb0d25f5b70349512e3430ac0c107833f4f13b |
| backup_configuracoes_privadas.tar.gpg | Configurações e chave Fernet | c847c8d23427b0df70549685efefefdc221627c56c982492bebd318ebe4492c7 |

**Segurança:** nunca publique dumps, senhas, chave Fernet ou arquivos de configuração reais.

## Evidências

Os cinco hashes coincidiram entre Linux e Windows. O GPG AES-256 foi descriptografado com sucesso no Ubuntu local, antes de sua remoção, listando `1_local_setup/.env`, `2_data_warehouse/dw_dbt/profiles.yml`, `3_airflow/.env` e `3_airflow/fernet_key.txt`. A chave Fernet foi conferida entre os serviços Airflow. Os quatro catálogos pg_restore foram legíveis nas versões correspondentes. A restauração integral dos dumps e a descriptografia efetiva de credenciais do banco restaurado foram adiadas deliberadamente. Os dumps não estão criptografados pelo GPG; mantenha acesso restrito.

## Como conferir quando necessário

No Windows, PowerShell: `Get-FileHash -Algorithm SHA256 -LiteralPath <caminho-do-arquivo>` (substitua o marcador por um caminho entre aspas). Em Linux, `sha256sum arquivo`. Para listar o conteúdo do arquivo criptografado em um ambiente confiável com GPG e tar:

```bash
export GPG_TTY=$(tty)
set -o pipefail
gpg --no-symkey-cache --decrypt backup_configuracoes_privadas.tar.gpg | tar -tf -
```

Não compartilhe a senha. Não grave o conteúdo descriptografado em repositórios públicos. A senha deve ser guardada separadamente do backup.

## Recuperação planejada (não executada integralmente)

1. Obtenha o código da main e os cinco arquivos externos; valide hashes.
2. Prepare PostgreSQL 17 para o warehouse e 15 para metadados, em containers e volumes novos, sem portas públicas. Configure roles e bancos de destino conforme as configurações recuperadas. Não sobrescreva bancos existentes.
3. Copie os dumps finais para os respectivos containers ou envie por stdin. Exemplo para um container temporário já pronto, com banco vazio e usuário postgres:

```bash
docker exec -i restore_test_dbt pg_restore -U postgres -d dbt_restore --no-owner --no-privileges --single-transaction --exit-on-error < backup_dbt_pos_airflow.dump
```

Para metadados, adapte nome do container, usuário, banco e arquivo para `backup_airflow_pos_sucesso.dump`. As opções evitam restaurar proprietários/privilégios antigos e interrompem em caso de erro; permissões necessárias à aplicação devem ser reconfiguradas.
4. Recupere os arquivos privados em local restrito com permissões adequadas; configure a chave Fernet original via configuração segura do Airflow antes de tentar acessar credenciais. Não imprima a chave ou os valores descriptografados. Use a versão compatível do Airflow e valide esquema, histórico e conexão.
5. Confira as 11 contagens registradas no README, histórico do DAG e acesso às credenciais sem expô-las. Só depois considere substituir um ambiente existente. A reconstrução via dbt/CI é uma alternativa para o warehouse, mas não recupera o histórico do Airflow.

A recuperação é um procedimento futuro, não uma certificação de restauração bem-sucedida.

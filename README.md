# Garion Projetos — WordPress Migration CLI

Scripts de linha de comando para auxiliar migrações de sites WordPress.

## Funcionalidades planejadas

- Exportação de banco de dados
- Compactação de arquivos
- Substituição segura de URLs (search-replace)
- Importação
- Validação de permissões
- Verificação de HTTPS
- Atualização de `wp-config.php`
- Backup antes da migração
- Checklist pós-migração

## Stack

- Bash
- PHP
- WP-CLI
- Docker (ambiente de teste da migração)

## Requisitos

- WP-CLI instalado
- Acesso SSH ao ambiente de origem/destino
- `mysqldump` / `mysql` disponíveis no PATH

## Estrutura

```
wordpress-migration-cli/
├── bin/
│   ├── export-db.sh
│   ├── import-db.sh
│   ├── search-replace.sh
│   └── backup.sh
├── scripts/
│   └── wp-config-updater.php
└── docker/
    └── docker-compose.test.yml
```

## Status

🚧 Em desenvolvimento inicial.

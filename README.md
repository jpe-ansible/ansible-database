# ansible-database

Deploys PostgreSQL and the vector store. This repository holds the playbooks, a thin inventory and our values. The roles come from collections.

## What it deploys

| App | Role | Tag |
| --- | --- | --- |
| Guest baseline | playbook `jacobpevans.platform.baseline` | `baseline` |
| Qdrant | `jacobpevans.qdrant.qdrant_docker` | `qdrant_docker` |
| Microsoft SQL Server | `jacobpevans.apps.mssql_docker` | `mssql_docker` |
| PostgreSQL, two clusters | `jacobpevans.platform.postgres` | `postgres`; the second cluster alone: `postgres_ai` |

## Layout

- `playbooks/site.yml`: every play of the group. One app: `--tags <tag>`.
- `playbooks/upgrade.yml`: upgrades the packages of our guests one after another and stops at the first that fails.
- `playbooks/tasks/postgres_secrets.yml`: reads the secrets that the clusters in the run need, and no others.
- `inventory/`: which groups of guests belong here, and our values in `group_vars/`. The loader comes from `homelab-contracts`.
- `requirements.yml`: the collections and their versions.

## Installation

Install the pinned collections in the Nix development shell:

```sh
nix develop --command ansible-galaxy collection install -r requirements.yml -p .ansible/collections
```

## Usage

Semaphore runs this repository with the templates `database-postgres` and `database-qdrant`. For a dry run, start a template with `--check --diff`.

A run reads these environment variables:

- `BAO_ADDR`, `BAO_CACERT`, `BAO_TOKEN`
- `CONVERGE_ROLE_ID` and `CONVERGE_SECRET_ID`: Qdrant's token publishing
- `OPENBAO_APPROLE_LOCAL_LLM_ROLE_ID` and `_SECRET_ID`
- `OPENBAO_APPROLE_APPS_ROLE_ID` and `_SECRET_ID`, `OPENBAO_APPROLE_SEMAPHORE_ROLE_ID` and `_SECRET_ID`
- `NETWORK_CIDR_AI`, `NETWORK_CIDR_APPS`, `NETWORK_CIDR_DATA`, `NETWORK_CIDR_SIEM`
- `POSTGRES_APPS_PRIMARY_HOST`, only for a failover
- `PROXMOX_SSH_KEY_PATH`, `TOFU_INVENTORY_PATH`, `TOFU_INVENTORY_S3_URI`

## Change it

Open a pull request against `main`. A change to a role belongs in its collection, a change to a value belongs here.

## Validate

```sh
nix develop --command env TOFU_INVENTORY_PATH="$PWD/tests/fixtures/inventory.json" ansible-playbook tests/verify_inventory.yml
nix develop --command ansible-lint
nix develop --command pre-commit run --all-files
```

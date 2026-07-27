# deploy_oadp

## Objetivo

Instala e configura o operator OADP (OpenShift API for Data Protection / Velero) em um cluster ARO, com backend de armazenamento no Azure Blob Storage.

## Como funciona

O playbook (`oadp.yml`) roda em `localhost` e, via a role `oadp`:

1. Autentica no Azure (`az login --service-principal`) e obtém a URL da API do cluster ARO (`az aro show`).
2. Autentica na API do OpenShift e instala o operator OADP (namespace, OperatorGroup, Subscription), alterando a estratégia de update para manual.
3. Configura o OADP: cria a secret de credenciais do Azure, o `DataProtectionApplication` (Velero, com backup e snapshot location no Azure) e o ConfigMap de troca de storage class usado no restore.

## Requisitos

- Acesso ao Azure (service principal) e ao cluster ARO.
- Coleção `community.okd`, `kubernetes.core` e Azure CLI (`az`).

## Uso

```bash
ansible-playbook oadp.yml --vault-password-file .vault_pass \
  -e rgname=nome-do-resource-group -e clustername=nome-do-cluster -e newsc=nome-da-storage-class
```

## Variáveis

- `rgname` / `clustername`: resource group e nome do cluster ARO.
- `newsc`: nome da storage class de destino usada no restore (`change-storageclass`).
- `spu` / `spp` / `tenant`: credencial do service principal usado para autenticar no Azure via CLI (vault, `group_vars/all.yml`).
- `username` / `password`: credencial de acesso à API do OpenShift (vault, `group_vars/all.yml`).
- `azure_subscription_id` / `azure_tenant_id`: identificadores da assinatura/tenant do Azure usados na secret e no `DataProtectionApplication` (vault, `group_vars/all.yml`).
- `azure_oadp_sp_client_id` / `azure_oadp_sp_client_secret`: credencial do service principal usado pelo Velero para acessar o Azure (vault, `group_vars/all.yml`).
- `azure_storage_account_key`: chave de acesso da storage account usada pelo Velero (vault, `group_vars/all.yml`).

## Segurança

O template `cloud-credentials-azure.yaml` continha, embutido como um blob base64 estático, um conjunto completo de credenciais reais do Azure: tenant ID, subscription ID, um client ID/secret de um terceiro service principal (distinto do usado para o `az login`) e uma chave de acesso completa de uma storage account (a mesma já encontrada em texto puro no projeto `backup-quay`). Reescrito como um template Jinja que remonta o conteúdo a partir de variáveis vaultadas, em vez de um blob fixo — **recomenda-se rotacionar esse client secret e a chave da storage account antes de reutilizar este playbook**. O ID da assinatura do Azure, repetido em mais dois pontos do `DataProtectionApplication` e no comando `az aro show`, foi substituído por um GUID de exemplo. O `no_proxy` interno (`orizon.local`) foi substituído por um valor genérico. O `group_vars/all.yml` é um arquivo inteiro criptografado com `ansible-vault` e foi mantido como está.

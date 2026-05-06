# Nomenclatura de Servidores - Cloud e On-Premises

Guia de convenções para identificação clara e padronizada de recursos em ambientes diversos.

## Visão Geral

A nomenclatura padronizada facilita:
- Identificação rápida de recursos
- Automação e scripts
- Gestão de custos
- Segurança e compliance
- Troubleshooting eficiente

---

## Estrutura Base

```
<Tipo>-<Ambiente>-<Região>-<Função>-<Identificador>
```

### Componentes

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Tipo** | Categoria do recurso | `srv` (servidor), `k8s` (kubernetes), `ci` (cicd) |
| **Ambiente** | `prd` (produção), `qa`, `hml` (homologação), `dev`, `tst` (teste) |
| **Região** | Localização geográfica | `us-east-1`, `sa-east-1`, `eu-west-1` |
| **Função** | Propósito do recurso | `web`, `app`, `db`, `cache` |
| **Identificador** | Número sequencial ou código único | `01`, `02`, `a`, `b` |

---

## Diretrizes por Tipo de Ambiente

### 1. Servidores (VM/Instâncias)

#### Cloud - Linux
```
srv-prd-us-east-1-web-01      # Servidor web produção EUA
srv-prd-sa-east-1-app-01      # Servidor app produção São Paulo
srv-qa-eu-west-1-db-01        # Servidor BD QA Europa
srv-dev-us-west-2-cache-01    # Servidor cache desenvolvimento
```

#### Cloud - Windows
```
win-prd-us-east-1-rdp-01      # Servidor Windows RDP produção
win-qa-sa-east-1-iis-01       # Servidor IIS QA
win-dev-eu-west-1-sql-01      # Servidor SQL Server dev
```

#### On-Premises
```
onprem-prd-spo-web-01         # Servidor on-premises SP produção
onprem-qa-rj-app-01           # Servidor on-premises RJ QA
onprem-dev-bhz-db-01          # Servidor on-premises BH dev
```

---

### 2. Kubernetes Clusters

#### Cloud
```
k8s-prd-us-east-1-web-01      # Cluster EKS/AKS/GKE produção
k8s-prd-sa-east-1-app-01      # Cluster produção São Paulo
k8s-qa-eu-west-1-api-01       # Cluster QA Europa
k8s-dev-us-west-2-dev-01      # Cluster desenvolvimento
```

#### On-Premises
```
k8s-onprem-prd-spo-prod-01    # Cluster on-premises produção SP
k8s-onprem-qa-rj-hml-01       # Cluster on-premises QA RJ
```

---

### 3. CI/CD e Ferramentas

```
cicd-prd-us-east-1-jenkins-01     # Jenkins produção
cicd-prd-sa-east-1-gitlab-01      # GitLab produção
cicd-prd-eu-west-1-argocd-01      # ArgoCD produção
cicd-qa-us-east-1-nexus-01        # Nexus QA
cicd-dev-sa-east-1-sonar-01     # SonarQube desenvolvimento
```

---

### 4. Monitoramento

```
mon-prd-us-east-1-prom-01         # Prometheus produção
mon-prd-sa-east-1-graf-01         # Grafana produção
mon-prd-eu-west-1-zab-01          # Zabbix produção
mon-prd-us-east-1-elk-01          # ELK Stack produção
mon-qa-us-east-1-prom-01          # Prometheus QA
```

---

### 5. Docker em VMs

#### VM com Docker (standalone)
```
docker-prd-us-east-1-app-01       # VM Docker app produção
docker-dev-sa-east-1-test-01      # VM Docker teste dev
```

#### VM em Cluster Docker Swarm
```
swarm-prd-us-east-1-mgr-01        # Manager Swarm produção
swarm-prd-us-east-1-wrk-01        # Worker Swarm produção
swarm-dev-sa-east-1-mgr-01        # Manager Swarm dev
```

---

## Tabela de Prefixos e Siglas

### Ambientes
| Sigla | Nome | Observação |
|-------|------|------------|
| `prd` | Produção | Ambiente crítico |
| `hml` | Homologação | Testes pré-produção |
| `qa` | Quality Assurance | Testes integrados |
| `tst` | Teste | Testes isolados |
| `dev` | Desenvolvimento | Ambiente ativo |

### Tipos de Recurso
| Prefixo | Tipo | Exemplo |
|---------|------|---------|
| `srv` | Servidor genérico | srv-prd-* |
| `win` | Windows | win-prd-* |
| `lin` | Linux | lin-prd-* |
| `k8s` | Kubernetes | k8s-prd-* |
| `onprem` | On-Premises | onprem-prd-* |
| `swarm` | Docker Swarm | swarm-prd-* |
| `cicd` | CI/CD | cicd-prd-* |
| `mon` | Monitoramento | mon-prd-* |

### Funções Comuns
| Função | Uso | Exemplo |
|--------|-----|---------|
| `web` | Web server | nginx, apache |
| `app` | Application | API, serviços |
| `db` | Database | MySQL, PostgreSQL |
| `cache` | Cache | Redis, Memcached |
| `msg` | Messaging | Kafka, RabbitMQ |
| `lb` | Load Balancer | ALB, NLB |
| `bastion` | Bastion/Jump | Acesso seguro |

---

## Regiões e Zonas

### Cloud Providers
```
# AWS
us-east-1      # Norte da Virgínia
us-west-2      # Oregon
sa-east-1      # São Paulo
eu-west-1      # Irlanda

# Azure
eastus         # EUA Leste
brazilsouth    # São Paulo
westeurope     # Europa Oeste

# GCP
us-central1    # Iowa
southamerica-east1 # São Paulo
europe-west1   # Bélgica
```

### On-Premises (cidades)
```
spo           # São Paulo
rj            # Rio de Janeiro
bhz           # Belo Horizonte
df            # Brasília
```

---

## Melhores Práticas

### 1. Consistência
- Use sempre minúsculas
- Separe palavras com hífen (-)
- Evite caracteres especiais exceto hífen
- Mantenha tamanho máximo de 50 caracteres

### 2. Tags e Labels

```yaml
# Exemplo: Tags para AWS
Environment: prd
Project: ecommerce
Owner: team-platform
CostCenter: 12345
```

### 3. Documentação
- Mantenha inventário atualizado
- Documente siglas em arquivo separado
- Versionar convenções

### 4. Automação
```bash
# Script de criação com nome padronizado
RESOURCE_NAME="srv-${ENV}-${REGION}-${ROLE}-$(date +%s)"
```

### 5. Naming Convention Matrix

| Tipo | Nuvem/Offline | Exemplo Completo |
|------|---------------|------------------|
| Servidor Web | Cloud | `srv-prd-sa-east-1-web-01` |
| Servidor Web | OnPrem | `onprem-prd-spo-web-01` |
| Cluster K8s | Cloud | `k8s-prd-us-east-1-prod-01` |
| Jenkins | Cloud | `cicd-prd-us-east-1-jenkins-01` |
| Prometheus | Cloud | `mon-prd-us-east-1-prom-01` |

---

## Exemplos Práticos

### Cenário 1: E-commerce Global
```
# Produção - Múltiplas regiões
srv-prd-us-east-1-web-01      # Web EUA
srv-prd-us-east-1-web-02
srv-prd-sa-east-1-web-01      # Web Brasil
srv-prd-eu-west-1-web-01      # Web Europa

# Banco de dados
srv-prd-us-east-1-db-master-01
srv-prd-us-east-1-db-slave-01
srv-prd-us-east-1-db-slave-02

# Cache
srv-prd-us-east-1-cache-01
```

### Cenário 2: Ambiente Híbrido
```
# Cloud (AWS)
k8s-prd-sa-east-1-ecommerce-01
cicd-prd-us-east-1-gitlab-01
mon-prd-sa-east-1-prom-01

# On-Premises
onprem-prd-spo-legacy-01      # Sistema legado
swarm-prd-spo-mgr-01          # Docker Swarm local
```

---

## Checklist de Implementação

- [ ] Definir convenção com equipe
- [ ] Atualizar inventário existente
- [ ] Configurar tags/labels automáticos
- [ ] Documentar em wiki/confluence
- [ ] Treinar equipe
- [ ] Revisar periodicamente

---

## Referências

- [AWS Naming Best Practices](https://docs.aws.amazon.com)
- [Kubernetes Naming Conventions](https://kubernetes.io/docs)
- [Azure Resource Naming](https://learn.microsoft.com/azure)
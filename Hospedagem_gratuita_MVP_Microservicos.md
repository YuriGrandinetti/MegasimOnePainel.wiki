# 🚀 Estratégia de Hospedagem Gratuita para Microserviços (MVP)

Ao construir um ERP SaaS com arquitetura de microserviços, o maior desafio não é apenas o código, mas a **infraestrutura**. Diferente de uma aplicação simples, um sistema que utiliza múltiplos contêineres consome uma quantidade considerável de memória RAM, e a maioria dos serviços gratuitos (Free Tier) é extremamente limitada nesse aspecto.

Este documento detalha as melhores opções para rodar uma estratégia de contêineres sem custo para o nosso MVP.

---

## 🏗️ O Desafio dos Recursos em Microserviços

Nossa arquitetura exige a execução simultânea de diversos componentes críticos:
* **Módulo Admin/Dashboard** (Monolito Modular em .NET).
* **Microserviço Fiscal** (Emissão de Notas em .NET).
* **Mensageria** (RabbitMQ para comunicação assíncrona).
* **Bancos de Dados** (PostgreSQL para dados mestres e tabelas espelho).

Cada instância de uma aplicação .NET em contêiner pode consumir entre **200MB a 500MB de RAM** em repouso, o que inviabiliza o uso de plataformas com limites baixos (como os 512MB do Render).

---

## 🏆 Opções de Hospedagem "Always Free"

### 1. Oracle Cloud Infrastructure (OCI) — **A Escolha Recomendada**
A Oracle oferece o plano gratuito mais generoso do mercado, sendo a única capaz de sustentar uma infraestrutura de microserviços completa em um só lugar.

* **Recursos:** Instâncias baseadas em ARM Ampere com até **4 vCPUs e 24 GB de memória RAM**.
* **Vantagem:** Permite instalar o Docker e o **Docker Compose** dentro de uma única VM potente, rodando todos os nossos microserviços e o RabbitMQ com folga.
* **Uso no Projeto:** Servidor central de contêineres e mensageria.

### 2. Render
Excelente para deploys rápidos e automáticos via GitHub, mas com restrições para processos de fundo (*background services*).

* **Vantagem:** Facilidade extrema de configuração (PaaS).
* **Limitação:** O contêiner "dorme" após 15 minutos de inatividade no plano gratuito. Isso pode atrasar o processamento de notas fiscais que dependem de filas.

### 3. Fly.io
Focado em rodar contêineres Docker de forma global e performática.

* **Vantagem:** Ótima experiência de desenvolvedor para deploy de imagens Docker.
* **Limitação:** A cota gratuita de RAM (256MB a 512MB) é muito apertada para aplicações .NET robustas.

---

## 📊 Comparativo de Provedores

| Provedor | RAM Disponível | Aceita Docker Compose? | Ideal para... |
| :--- | :--- | :--- | :--- |
| **Oracle Cloud (OCI)** | **24 GB** | **Sim** (via VM própria) | Infraestrutura centralizada de microserviços. |
| **Render** | 512 MB | Não (Individual) | APIs simples ou o Monolito Admin. |
| **Fly.io** | 256-512 MB | Não diretamente | Microserviços isolados e ultra-leves. |
| **Supabase** | (DB Gerenciado) | N/A | Banco de Dados principal (PostgreSQL). |

---

## 💡 Arquitetura Recomendada para o MVP

Para garantir resiliência e performance sem custos mensais, a configuração sugerida é:

1.  **Banco de Dados Central:** **Supabase** (Plano gratuito para o Módulo Admin).
2.  **Servidor de Aplicações:** Uma VM Ubuntu no **OCI (Oracle Cloud)**.
    * Dentro da VM, utilizamos o **Docker Compose** para orquestrar:
        * `erp-admin`: Nosso monolito modular.
        * `erp-fiscal`: O microserviço de emissão.
        * `erp-db-fiscal`: Banco PostgreSQL local (Tabelas Espelho).
        * `erp-rabbitmq`: O coração da nossa mensageria.

---

## 📝 Conclusão

A utilização da **Oracle Cloud** como host principal permite que o MVP tenha uma arquitetura idêntica à de produção, com isolamento real entre os serviços. Isso evita "gambiarras" técnicas causadas por falta de memória e garante que o sistema suporte o crescimento inicial de tenants.

# Segurança de Infraestrutura & Docker 🔒
> **Diretrizes de DevOps para o MegaSimone ERP**
> Como protegemos dados sensíveis em produção na Oracle Cloud.

## 🛡️ Os 7 Mandamentos da Segurança em Containers

Operar um sistema financeiro/fiscal exige rigor absoluto. Abaixo estão as regras "Hardcoded" para o nosso `docker-compose.yml` de produção.

---

### 1. Gestão de Segredos (No Hardcoded Passwords) 🚫
**Regra:** Jamais comite senhas, chaves de API ou connection strings no Git.
**Solução:** Utilize arquivos `.env` (adicionados ao `.gitignore`) para injetar variáveis de ambiente.

* **Errado (Inseguro):**
    ```yaml
    environment:
      - DB_PASSWORD=MinhaSenha123 # Vaza no GitHub
    ```
* **Correto (Seguro):**
    ```yaml
    env_file:
      - .env
    environment:
      - DB_PASSWORD=${POSTGRES_PASSWORD} # Lê do servidor
    ```

### 2. Isolamento de Rede (Network Isolation) 🚪
**Regra:** O Banco de Dados nunca deve estar exposto à internet pública.
**Solução:** Não mapeie portas (`ports`) no serviço do banco. Use redes internas do Docker.

* **Errado:** `ports: ["5432:5432"]` (Qualquer IP pode tentar conectar).
* **Correto:** O banco e a API conversam via `internal_net`. Apenas o Proxy Reverso (Caddy/Nginx) expõe as portas 80/443.

### 3. Princípio do Menor Privilégio (Non-Root User) 👑
**Regra:** Containers não devem rodar como `root` para evitar que uma invasão escale para o servidor host.
**Solução:** As imagens Docker (.NET 8, Postgres Alpine) devem ser configuradas para rodar com usuários limitados (`app` ou `postgres`).

### 4. Limites de Recursos (Anti-DDoS) 📉
**Regra:** Um container não pode sequestrar toda a RAM/CPU da máquina, travando o sistema operacional.
**Solução:** Defina limites rígidos (`deploy.resources.limits`) no Compose.

```yaml
deploy:
  resources:
    limits:
      cpus: '1.0'
      memory: 512M

5. HTTPS & Proxy Reverso 🔒
Regra: O servidor de aplicação (Kestrel) não deve ser a borda. Solução: Utilize o Caddy como Proxy Reverso.

Gerencia Certificados SSL (Let's Encrypt) automaticamente.

Bloqueia ataques básicos HTTP.

Repassa o tráfego limpo para a API na rede interna.

6. Imutabilidade de Versão (No "Latest") 💣
Regra: A tag :latest é imprevisível e pode quebrar a produção em atualizações automáticas. Solução: Faça "Pinning" de versão. Use postgres:16.1-alpine em vez de postgres:latest.

7. Persistência Segura (Volumes) 📂
Regra: Evite problemas de permissão de arquivo (Permission Denied) no Host. Solução: Utilize Named Volumes gerenciados pelo Docker em vez de Bind Mounts manuais, garantindo integridade e facilidade de backup.

Aqui está o documento de segurança pronto.

Você pode salvar este arquivo como INFRA_SECURITY.md na raiz do seu repositório e colocar um link no seu README.md principal apontando para ele, ou colar o conteúdo diretamente numa seção de "DevOps & Segurança".

Markdown

# Segurança de Infraestrutura & Docker 🔒
> **Diretrizes de DevOps para o MegaSimone ERP**
> Como protegemos dados sensíveis em produção na Oracle Cloud.

## 🛡️ Os 7 Mandamentos da Segurança em Containers

Operar um sistema financeiro/fiscal exige rigor absoluto. Abaixo estão as regras "Hardcoded" para o nosso `docker-compose.yml` de produção.

---

### 1. Gestão de Segredos (No Hardcoded Passwords) 🚫
**Regra:** Jamais comite senhas, chaves de API ou connection strings no Git.
**Solução:** Utilize arquivos `.env` (adicionados ao `.gitignore`) para injetar variáveis de ambiente.

* **Errado (Inseguro):**
    ```yaml
    environment:
      - DB_PASSWORD=MinhaSenha123 # Vaza no GitHub
    ```
* **Correto (Seguro):**
    ```yaml
    env_file:
      - .env
    environment:
      - DB_PASSWORD=${POSTGRES_PASSWORD} # Lê do servidor
    ```

### 2. Isolamento de Rede (Network Isolation) 🚪
**Regra:** O Banco de Dados nunca deve estar exposto à internet pública.
**Solução:** Não mapeie portas (`ports`) no serviço do banco. Use redes internas do Docker.

* **Errado:** `ports: ["5432:5432"]` (Qualquer IP pode tentar conectar).
* **Correto:** O banco e a API conversam via `internal_net`. Apenas o Proxy Reverso (Caddy/Nginx) expõe as portas 80/443.

### 3. Princípio do Menor Privilégio (Non-Root User) 👑
**Regra:** Containers não devem rodar como `root` para evitar que uma invasão escale para o servidor host.
**Solução:** As imagens Docker (.NET 8, Postgres Alpine) devem ser configuradas para rodar com usuários limitados (`app` ou `postgres`).

### 4. Limites de Recursos (Anti-DDoS) 📉
**Regra:** Um container não pode sequestrar toda a RAM/CPU da máquina, travando o sistema operacional.
**Solução:** Defina limites rígidos (`deploy.resources.limits`) no Compose.

```yaml
deploy:
  resources:
    limits:
      cpus: '1.0'
      memory: 512M
5. HTTPS & Proxy Reverso 🔒
Regra: O servidor de aplicação (Kestrel) não deve ser a borda. Solução: Utilize o Caddy como Proxy Reverso.

Gerencia Certificados SSL (Let's Encrypt) automaticamente.

Bloqueia ataques básicos HTTP.

Repassa o tráfego limpo para a API na rede interna.

6. Imutabilidade de Versão (No "Latest") 💣
Regra: A tag :latest é imprevisível e pode quebrar a produção em atualizações automáticas. Solução: Faça "Pinning" de versão. Use postgres:16.1-alpine em vez de postgres:latest.

7. Persistência Segura (Volumes) 📂
Regra: Evite problemas de permissão de arquivo (Permission Denied) no Host. Solução: Utilize Named Volumes gerenciados pelo Docker em vez de Bind Mounts manuais, garantindo integridade e facilidade de backup.

🏗️ Exemplo: O docker-compose.yml Blindado
Abaixo, a configuração padrão para o ambiente de produção na Oracle Cloud (OCI):

version: '3.8'

services:
  # -----------------------------------------------------------------
  # 1. BANCO DE DADOS (Invisível para a internet)
  # -----------------------------------------------------------------
  postgres:
    image: postgres:16.1-alpine
    restart: always
    environment:
      POSTGRES_USER: ${DB_USER}       # Variável do .env
      POSTGRES_PASSWORD: ${DB_PASS}   # Variável do .env
    volumes:
      - db_data:/var/lib/postgresql/data # Volume nomeado seguro
    networks:
      - internal_net
    deploy:
      resources:
        limits:
          memory: 2G # Reserva 2GB da Oracle (Temos 24GB total)

  # -----------------------------------------------------------------
  # 2. API BACKEND (Acessível apenas via Proxy)
  # -----------------------------------------------------------------
  api:
    image: megasimone-api:v1.0.2
    restart: always
    user: "app" # Executa como usuário não-root (Feature .NET 8)
    environment:
      # Conecta no banco usando o nome do serviço DNS interno 'postgres'
      ConnectionStrings__Default: "Server=postgres;Database=megasimone;User Id=${DB_USER};Password=${DB_PASS};"
    networks:
      - internal_net
    deploy:
      resources:
        limits:
          memory: 512M

  # -----------------------------------------------------------------
  # 3. PROXY REVERSO (A única porta aberta)
  # -----------------------------------------------------------------
  caddy:
    image: caddy:2.7-alpine
    restart: always
    ports:
      - "80:80"   # HTTP (Redireciona para HTTPS)
      - "443:443" # HTTPS Seguro
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
    networks:
      - internal_net

# Definição de Volumes Gerenciados
volumes:
  db_data:
  caddy_data:

# Definição de Rede Interna
networks:
  internal_net:
    driver: bridge

Aqui está o documento de segurança pronto.

Você pode salvar este arquivo como INFRA_SECURITY.md na raiz do seu repositório e colocar um link no seu README.md principal apontando para ele, ou colar o conteúdo diretamente numa seção de "DevOps & Segurança".

Markdown

# Segurança de Infraestrutura & Docker 🔒
> **Diretrizes de DevOps para o MegaSimone ERP**
> Como protegemos dados sensíveis em produção na Oracle Cloud.

## 🛡️ Os 7 Mandamentos da Segurança em Containers

Operar um sistema financeiro/fiscal exige rigor absoluto. Abaixo estão as regras "Hardcoded" para o nosso `docker-compose.yml` de produção.

---

### 1. Gestão de Segredos (No Hardcoded Passwords) 🚫
**Regra:** Jamais comite senhas, chaves de API ou connection strings no Git.
**Solução:** Utilize arquivos `.env` (adicionados ao `.gitignore`) para injetar variáveis de ambiente.

* **Errado (Inseguro):**
    ```yaml
    environment:
      - DB_PASSWORD=MinhaSenha123 # Vaza no GitHub
    ```
* **Correto (Seguro):**
    ```yaml
    env_file:
      - .env
    environment:
      - DB_PASSWORD=${POSTGRES_PASSWORD} # Lê do servidor
    ```

### 2. Isolamento de Rede (Network Isolation) 🚪
**Regra:** O Banco de Dados nunca deve estar exposto à internet pública.
**Solução:** Não mapeie portas (`ports`) no serviço do banco. Use redes internas do Docker.

* **Errado:** `ports: ["5432:5432"]` (Qualquer IP pode tentar conectar).
* **Correto:** O banco e a API conversam via `internal_net`. Apenas o Proxy Reverso (Caddy/Nginx) expõe as portas 80/443.

### 3. Princípio do Menor Privilégio (Non-Root User) 👑
**Regra:** Containers não devem rodar como `root` para evitar que uma invasão escale para o servidor host.
**Solução:** As imagens Docker (.NET 8, Postgres Alpine) devem ser configuradas para rodar com usuários limitados (`app` ou `postgres`).

### 4. Limites de Recursos (Anti-DDoS) 📉
**Regra:** Um container não pode sequestrar toda a RAM/CPU da máquina, travando o sistema operacional.
**Solução:** Defina limites rígidos (`deploy.resources.limits`) no Compose.

```yaml
deploy:
  resources:
    limits:
      cpus: '1.0'
      memory: 512M
5. HTTPS & Proxy Reverso 🔒
Regra: O servidor de aplicação (Kestrel) não deve ser a borda. Solução: Utilize o Caddy como Proxy Reverso.

Gerencia Certificados SSL (Let's Encrypt) automaticamente.

Bloqueia ataques básicos HTTP.

Repassa o tráfego limpo para a API na rede interna.

6. Imutabilidade de Versão (No "Latest") 💣
Regra: A tag :latest é imprevisível e pode quebrar a produção em atualizações automáticas. Solução: Faça "Pinning" de versão. Use postgres:16.1-alpine em vez de postgres:latest.

7. Persistência Segura (Volumes) 📂
Regra: Evite problemas de permissão de arquivo (Permission Denied) no Host. Solução: Utilize Named Volumes gerenciados pelo Docker em vez de Bind Mounts manuais, garantindo integridade e facilidade de backup.

🏗️ Exemplo: O docker-compose.yml Blindado
Abaixo, a configuração padrão para o ambiente de produção na Oracle Cloud (OCI):

YAML

version: '3.8'

services:
  # -----------------------------------------------------------------
  # 1. BANCO DE DADOS (Invisível para a internet)
  # -----------------------------------------------------------------
  postgres:
    image: postgres:16.1-alpine
    restart: always
    environment:
      POSTGRES_USER: ${DB_USER}       # Variável do .env
      POSTGRES_PASSWORD: ${DB_PASS}   # Variável do .env
    volumes:
      - db_data:/var/lib/postgresql/data # Volume nomeado seguro
    networks:
      - internal_net
    deploy:
      resources:
        limits:
          memory: 2G # Reserva 2GB da Oracle (Temos 24GB total)

  # -----------------------------------------------------------------
  # 2. API BACKEND (Acessível apenas via Proxy)
  # -----------------------------------------------------------------
  api:
    image: megasimone-api:v1.0.2
    restart: always
    user: "app" # Executa como usuário não-root (Feature .NET 8)
    environment:
      # Conecta no banco usando o nome do serviço DNS interno 'postgres'
      ConnectionStrings__Default: "Server=postgres;Database=megasimone;User Id=${DB_USER};Password=${DB_PASS};"
    networks:
      - internal_net
    deploy:
      resources:
        limits:
          memory: 512M

  # -----------------------------------------------------------------
  # 3. PROXY REVERSO (A única porta aberta)
  # -----------------------------------------------------------------
  caddy:
    image: caddy:2.7-alpine
    restart: always
    ports:
      - "80:80"   # HTTP (Redireciona para HTTPS)
      - "443:443" # HTTPS Seguro
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
    networks:
      - internal_net

# Definição de Volumes Gerenciados
volumes:
  db_data:
  caddy_data:

# Definição de Rede Interna
networks:
  internal_net:
    driver: bridge
📝 Checklist de Deploy (Go-Live)
[ ] Criar arquivo .env no servidor (não comitar!).

[ ] Configurar regras de Firewall na Oracle Cloud (Ingress Rules) liberando apenas portas 80 e 443.

[ ] Configurar DNS (A Record) apontando para o IP da Oracle.

[ ] Verificar se backups automatizados estão configurados para um Bucket externo (S3/R2).
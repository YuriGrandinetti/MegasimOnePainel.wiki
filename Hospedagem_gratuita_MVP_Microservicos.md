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
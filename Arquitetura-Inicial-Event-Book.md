# EventBook — Documentação de Arquitetura

> **Tipo de Projeto:** MVP Acadêmico  
> **Status:** Em Desenvolvimento  
> **Estrutura:** Monorepo  

---

## 1. Visão Geral

O **EventBook** é uma plataforma para gestão e consumo de eventos, desenvolvida como um MVP acadêmico. O sistema abrange todo o ciclo de vida de um evento: desde a publicação e gestão de lotes até a compra simulada de ingressos e a validação de acesso na portaria (check-in).

### Principais Capacidades

* **Gestão de Eventos:** Criação, publicação e controle de lotes de ingressos.
* **Venda Simulada:** Fluxo simplificado de reserva e confirmação fictícia de pedidos.
* **Controle de Acesso:** Validação de ingressos em tempo real para equipes de campo (*Staff*).

---

## 2. Tech Stack e Infraestrutura

| Camada | Tecnologia | Função / Responsabilidade | Hospedagem / Ambiente |
| :--- | :--- | :--- | :--- |
| **Frontend** | Angular | SPA (Single Page Application) e interface do usuário | Vercel |
| **Backend** | Java / Spring Boot | API RESTful, Regras de Negócio e Segurança | Oracle Cloud Infrastructure (OCI) |
| **Banco de Dados** | PostgreSQL | Armazenamento relacional e integridade transacional | Supabase |
| **Containers** | Docker / Docker Compose | Padronização do ambiente de desenvolvimento e deploy | Containers na OCI / Local |
| **CI/CD** | GitHub Actions | Automação de pipelines de integração e entrega contínuas | GitHub |

---

## 3. Diagrama de Arquitetura

O fluxo de comunicação entre as camadas do sistema está estruturado no diagrama abaixo:

```mermaid
flowchart TD
    subgraph Client ["Cliente (Navegador)"]
        UI["SPA Angular\n(Vercel)"]
    end

    subgraph Cloud ["Servidor de Aplicação (OCI)"]
        API["Spring Boot REST API\n(Docker Container)"]
    end

    subgraph Database ["Persistência (Supabase)"]
        DB[(PostgreSQL Database)]
    end

    UI -->|HTTPS / REST API| API
    API -->|JPA / JDBC| DB
```

---

## 4. Módulos do Sistema

| Módulo | Descrição e Escopo |
| :--- | :--- |
| **Users** | Cadastro, autenticação e perfis de acesso dos usuários. |
| **Events** | Cadastro, edição e listagem de eventos. |
| **Ticket Lots** | Gestão de lotes, preços e limite de quantidade por lote. |
| **Orders** | Processamento de ordens de compra e histórico de transações. |
| **Tickets** | Emissão e consulta de ingressos gerados para o comprador. |
| **Check-ins** | Registro e validação da entrada dos participantes no evento. |
| **Event Staff** | Vinculação e permissões da equipe operacional de cada evento. |

---

## 5. Perfis de Acesso (RBAC)

* **Comprador:** Navega por eventos, realiza compras/reservas simuladas e visualiza seus ingressos.
* **Organizador:** Cria e gerencia seus eventos, configura lotes de ingressos e acompanha vendas.
* **Staff:** Equipe de apoio responsável por validar ingressos e realizar check-ins na portaria.

---

## 6. Regras de Negócio Críticas

O sistema implementa rigorosamente as regras **RN-01 a RN-10** definidas no documento de especificação do desafio. Dentre elas, destacam-se:

* Controle de concorrência e limite de ingressos por lote.
* Impedimento de múltiplos check-ins com o mesmo ingresso.
* Validação de permissões por perfil de acesso em cada endpoint.

---

## 7. Estrutura do Monorepo

```text
eventbook/
├── .github/         # Workflows e automações do GitHub Actions
├── backend/         # API em Java / Spring Boot
├── frontend/        # Aplicação Web em Angular
├── infra/           # Scripts de infraestrutura, Dockerfiles e Docker Compose
└── docs/            # Documentações técnicas e materiais da Wiki
```

---

## 8. Decisões Arquiteturais e Observações

> [!NOTE]
> **Adequação da Stack Tecnológica:**  
> A escolha de **Angular** no frontend e **Spring Boot (Java)** no backend foi uma decisão tomada pela *squad* com base no conhecimento técnico e objetivos do time. Embora a documentação de referência original do desafio mencione outras tecnologias, o escopo funcional e as regras de negócio foram mantidos e integrados com sucesso na stack atual.
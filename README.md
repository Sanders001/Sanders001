# Erick Vasconcelos

Desenvolvedor Backend focado em Python, Dados e Arquitetura.

## Stack Técnica

Backend
- Python
- Flask
- FastAPI

Dados
- PostgreSQL
- MySQL
- Redis

Infraestrutura
- Docker
- Nginx
- Cloudflare

Legado e Integrações
- MSVBA

## Projeto principal

### Plataforma ALL-IN-ONE para dropshipping
#### Visão Arquitetural

A plataforma é construída como um Monólito Modular orientado a Domínios, utilizando princípios de DDD e EDA para reduzir acoplamento e permitir evolução gradual para uma arquitetura distribuída.

Principais domínios:

- ERP
- CRM
- Atendimento
- Chatbot
- Autenticação
- Governança de Dados

#### Objetivo
Centralizar a operação de dropshipping em uma única plataforma integrada, oferecendo gestão operacional, relacionamento com clientes, automação de atendimento, governança de dados e auditoria completa.

#### Princípios de Desenvolvimento
- Domain-Driven Design (DDD)
- Event-Driven Architecture (EDA)
- Clean Architecture
- Modular Monolith
- API First
- Security by Design
- Data Governance

#### Componentes em destaque
- Cognitive Layer
  - Responsável por interpretar linguagem natural, identificar intenções e transformar interações humanas em ações executáveis pela plataforma.
  - Possui mecanismos de classificação, recuperação de contexto e reutilização de conhecimento.
  - Tecnologias e conceitos:
  
    - NER (Named Entity Recognition)
    - NLP (Natural Language Processing)
    - FAISS (Vector Search)
    - REUSE Engine (motor interno de reaproveitamento de conhecimento)
    - 
- Workflow Studio
  - Ambiente visual para orquestração de processos orientados a eventos.
  - Permite separar fluxos intra-domínio e inter-domínio, facilitando auditoria, rastreabilidade e implementação de padrões SAGA.

- Chatbot Studio
  - Ambiente visual para treinamento e orquestração de conversas.
  - Permite criação de intents, gerenciamento de templates, treinamento supervisionado e construção de fluxos conversacionais guiados.
  - Possibilita alternar dinamicamente entre respostas livres e jornadas estruturadas sem impactar a experiência do usuário.

#### Desafios Técnicos Explorados

- Event Sourcing
- SAGA Pattern
- NLP aplicado a automação operacional
- Governança e classificação de dados
- Processamento assíncrono
- Busca vetorial e recuperação semântica
- Arquiteturas evolutivas

#### Roadmap do projeto: https://github.com/Sanders001/Operational_plataform_docs/blob/main/road_maps/latest

## Atualmente estudando

- Machine Learning
- NLP
- Arquitetura de Sistemas
- Governança de Dados

## Contato

LinkedIn
Email

# 🧪 Desafio Técnico – Fullstack Pleno (Tecnologia Esportiva)

> Prazo: até 5 dias
> Entrega: link para o repositório no GitHub + README com instruções de execução

## 🎯 Objetivo

Construir uma aplicação fullstack simples para gerenciar sócios-torcedores e programas de afiliação, permitindo visualizar, cadastrar e relacionar sócios aos planos disponíveis.

O propósito é avaliar qualidade técnica, arquitetura, organização, boas práticas e clareza de comunicação.

## 🧩 O Desafio
### 1. Backend (Nest.js + Node)

Crie uma API com três entidades:

```txt
Plan
- id
- nome
- preço mensal
- benefícios (texto curto)

Member (Sócio-torcedor)
- id
- nome
- email
- telefone
- planoId (relacionamento)

Affiliate (Afiliado)
- id
- nome
- código (string única, ex: “ABC123”)
- membersIndicados: array ou relação com Member
```

**Requisitos mínimos**
- CRUD completo de Plan, Member e Affiliate.
- Validação de dados (ex: e-mail válido, código único, etc).
- Banco relacional (PostgreSQL ou SQLite).
- Cada Member pertence a um Plan.
- Affiliate pode indicar vários Members (1:N).
- Documentação simples (Swagger opcional).

**Extras (opcionais)** 
- Endpoint para listar quantos sócios cada afiliado indicou.
- Endpoint com ranking de afiliados por número de indicações.
- Paginação simples.

### 2. Frontend (Next.js + TypeScript)

Crie uma interface simples com as seguintes telas:

_**Obrigatórias**_

- Lista de Planos
- Cadastro de plano
- Lista de Sócios-torcedores (Members)
- Cadastro de sócio (selecionando um plano)
- Lista de Afiliados
- Cadastro de afiliado

**Funcionalidades:**
- Visualizar detalhes de um plano.
- Visualizar membros associados a um plano.
- Visualizar membros indicados por um afiliado.
- Layout simples, funcional, responsivo.

**Pontos esperados:**

- Componentes bem organizados.
- Consumo correto dos endpoints.
- Boas práticas de React + TypeScript.

## Critérios de Avaliação

**Alta prioridade**

- Qualidade, legibilidade e consistência do código.
- Estrutura clara no backend e frontend.
- Correção no uso de TypeScript.
- Modelagem e relacionamentos do banco.
- Clareza e completude do README.

**Média prioridade**
- UX simples, funcional e sem ruído.
- Tratamento de erros, feedbacks, validações.
- Organização de arquivos e padrões de pastas.

**Bônus**
- Docker configurado (API + DB).
- Testes unitários básicos.
- Deploy simples (Vercel / Railway / Render).
- Scripts úteis (dev, build, lint).

## Entrega

Crie um repo privado e adicione `vctrodrigues` como colaborador. Envie uma mensagem no nosso Discord informando sobre a entrega com o link do repo em anexo.

## Dúvidas

Estamos sempre à disposição para tirar dúvidas, é só entrar em contato e chamar ;)
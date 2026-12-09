# Captalead

> Plataforma de prospecção B2B que encontra pequenos negócios locais sem presença digital e conduz todo o funil comercial, da captação ao fechamento.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Status](https://img.shields.io/badge/status-em_produção-2ea44f?style=flat-square)

> 🔒 **Código-fonte privado.** Este repositório é uma vitrine do projeto: descreve o produto, a arquitetura e as decisões de engenharia.

## O problema

Muitos profissionais e pequenos negócios (clínicas, escritórios, estúdios, prestadores de serviço) não têm site próprio, ou têm um site fora do ar. Encontrá-los manualmente, avaliar quem vale a pena abordar e acompanhar cada contato em planilhas é lento e gera retrabalho entre quem vende.

## A solução

O Captalead automatiza a parte repetitiva e deixa a decisão comercial com quem vende:

- **Captação por campanha:** busca negócios por categoria e cidade na Google Places API, com deduplicação por identificador do local e por telefone
- **Checagem do site:** verifica se o site existe e responde, e trata perfis de redes sociais e agregadores de links como "sem site próprio"
- **Qualificação automática:** pontuação de 0 a 100 com o motivo explicado, para priorizar quem está mais pronto para a abordagem
- **Funil comercial:** quadro kanban com arrastar e soltar, data do próximo contato definida a cada mudança de etapa e uma lista "Para hoje" no dashboard
- **Abordagem assistida:** gera a mensagem de primeiro contato, o follow-up e as respostas a objeções para envio humano, adaptadas ao estado do site do lead
- **Demonstração rastreável:** link de demo que conta as aberturas sem cookie, IP ou user-agent, e puxa para o dia quem abriu depois de ser abordado
- **Trabalho em equipe:** login por pessoa, campanhas com dono, trava para duas pessoas não abordarem o mesmo negócio e sugestão de nichos ainda livres em cada cidade
- **Resultados:** receita fechada, funil de conversão, exportação em CSV e histórico completo de cada lead

## Arquitetura

```mermaid
flowchart LR
    U[Painel React] -->|REST + JWT| A[API FastAPI]
    A --> S[Serviços de domínio<br/>captação · checagem · score · dedupe]
    S -->|Places API| G[(Google Places)]
    S -->|HEAD/GET| W[(Sites dos negócios)]
    A --> D[(PostgreSQL)]
    A -. contrato OpenAPI .-> U
```

- **Backend:** Python, FastAPI, SQLAlchemy e Alembic, com serviços de domínio separados das rotas
- **Frontend:** React 19, Vite, TypeScript em modo strict, Tailwind v4 e TanStack Query (cache no cliente e atualização otimista)
- **Contrato:** o `openapi.json` é gerado pela API e é a fonte dos tipos do frontend, então os dois lados não divergem
- **Infraestrutura:** frontend, API e banco em provedores de nuvem separados, com migrations aplicadas a cada deploy

## Engenharia

- **Testes no backend e no frontend:** pytest contra um Postgres real, com as APIs externas simuladas, e Vitest no painel
- **CI em todo push:** lint e formatação (ruff, oxlint), checagem de tipos, testes e `alembic check`, que falha se um modelo mudou sem a migration correspondente
- **Warnings tratados como erro:** um aviso novo quebra o build em vez de se acumular
- **Captura em segundo plano:** campanhas rodam sem bloquear o painel, e o progresso aparece em tempo real

## Conformidade

- **LGPD:** base legal documentada (legítimo interesse), opt-out por lead e exclusão com registro para não recapturar quem pediu para sair
- **Política do WhatsApp Business:** o disparo automático de primeiro contato foi **deliberadamente não implementado**, porque a política exige opt-in. O sistema apoia a escrita e o envio é sempre feito por uma pessoa.

---

Desenvolvido por [Rafael Rodrigues](https://github.com/rxfarodrigues) · [LinkedIn](https://www.linkedin.com/in/rafaelrodriguesc-)

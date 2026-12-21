# DIO Agent — Especialização em Cibersegurança

Projeto desenvolvido como desafio prático da **DIO**, evoluindo o repositório base [dio-agent](https://github.com/digitalinnovationone/dio-agent) para atuar como um mentor de cibersegurança e análise de vulnerabilidades.

## O que foi especializado e por quê
O agente foi adaptado apenas com arquivos Markdown (sem retreinamento de modelo) para deixar de dar respostas genéricas e passar a agir como um analista de segurança: **coletar o contexto do ambiente antes de sugerir comandos**, relacionar falhas ao **MITRE ATT&CK**, classificar riscos e orientar a correção defensiva.

## Melhoria escolhida
Padronização do formato de saída da análise de vulnerabilidades com **Impacto**, **Probabilidade** e **Severidade**, permitindo comparar cenários diferentes de forma consistente.

## Arquivos criados e alterados
* `skills/vulnerability-analysis/SKILL.md` — Roteiro defensivo seguido pelo agente (com `name` e `description`).
* `skills/vulnerability-analysis/README.md` — Documentação da skill para leitura humana.
* `agent/knowledge/security-basics.md` — Base de conhecimento com vulnerabilidade, ameaça, risco, tríade CIA e boas práticas.
* `agent/persona.md` — Ajuste de persona para atuar como mentor investigativo de cibersegurança.
* `AGENTS.md` — Inclusão da skill na tabela de roteamento do agente.

## Como rodar no Hermes
1. Clone este repositório e abra o terminal **na pasta raiz do projeto**.
2. Execute o `hermes` com o harness configurado.
3. Envie um código próprio (ex.: `app.py` com login vulnerável) ou descreva um cenário de laboratório (ex.: servidor Ubuntu exposto) e acompanhe as perguntas de contexto antes da análise.

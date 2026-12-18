# DIO Agent — Especialização em Cibersegurança

Repositório criado para o desafio prático da DIO, evoluindo o **DIO Agent** para atuar como um mentor de cibersegurança capaz de conduzir análises de vulnerabilidade com método — perguntando o contexto antes de sugerir qualquer comando ou correção.

> **Base do projeto:** Evolução inspirada no repositório oficial [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent).

---

## O Que Foi Adicionado ao Agente
Em vez de responder direto com comandos prontos, o agente foi especializado usando apenas arquivos Markdown para seguir um processo estruturado de análise defensiva.

### Arquivos criados ou alterados
- **`skills/vulnerability-analysis/SKILL.md`**: roteiro passo a passo que orienta o agente a coletar contexto, avaliar impacto, probabilidade e severidade e só depois propor mitigação.
- **`skills/vulnerability-analysis/README.md`**: resumo explicando o propósito da skill para leitura humana.
- **`agent/knowledge/security-basics.md`**: base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade CIA (Confidencialidade, Integridade e Disponibilidade) e boas práticas.
- **`agent/persona.md`**: trecho adicional definindo a postura de mentor de segurança (defensiva, didática e cautelosa).
- **`AGENTS.md`**: registro da nova skill `vulnerability-analysis` na tabela de habilidades do agente.

---

## Melhoria Escolhida
Para facilitar a comparação entre diferentes casos (ex: falha em código `app.py` vs. servidor de laboratório exposto), adicionei um **formato padronizado de saída** na skill: toda análise final traz **Impacto**, **Probabilidade**, **Severidade**, **Técnica relacionada (ex: MITRE ATT&CK)** e **Recomendação de correção/mitigação**.

---

## Como Rodar no Harness (Hermes)
1. Clone este repositório e abra um terminal **na raiz da pasta do projeto** (se abrir fora dela, o agente não carrega os arquivos).
2. Inicie o `hermes` seguindo a documentação oficial do DIO Agent.
3. Descreva um cenário de teste em ambiente de laboratório (ex: um código Python com consulta SQL sem parametrização ou um servidor Ubuntu de testes) e peça a análise.

---

## Exemplo de Fluxo Esperado
- **Cenário:** "Tenho um `app.py` de login que concatena o input do usuário direto na query SQL."
- **Comportamento do agente:** Primeiro pergunta sobre o contexto (banco de dados, ambiente de exposição, se há validação), depois aponta o risco de SQL Injection, referencia a técnica do MITRE ATT&CK e entrega a versão corrigida com consulta parametrizada.

# Exercício 5.1 — SQL por prompt

**Aluno:** Brena Dourado
**Disciplina:** IDP-TD 2026

## O que este exercício faz

Dado o schema da base W3Schools, escrevo prompts em português para que um LLM
gere a consulta SQL correta e a execute contra a base de dados.

## Tarefas

| # | Conceito | Descrição |
|---|---|---|
| 1 | SELECT + WHERE | ProductName e Price dos produtos com CategoryID = 1 |
| 2 | COUNT | quantos clientes têm Country = 'France' |
| 3 | SUM | soma de Price dos produtos com CategoryID = 1 |
| 4 | GROUP BY | para cada Country, a contagem de clientes |
| 5 | GROUP BY + SUM | para cada CategoryID, a soma dos Price dos produtos |

## Como validar

```bash
autograde validar 5.1
```

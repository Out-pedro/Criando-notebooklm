# 📚 Guia Completo de SQL com NotebookLM

![GitHub last commit](https://img.shields.io/github/last-commit/SEU-USUARIO/guia-completo-sql-notebooklm)
![GitHub repo size](https://img.shields.io/github/repo-size/SEU-USUARIO/guia-completo-sql-notebooklm)
![GitHub license](https://img.shields.io/github/license/SEU-USUARIO/guia-completo-sql-notebooklm)

---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio da DIO utilizando o NotebookLM para criar um caderno temático sobre SQL.

O objetivo foi utilizar Inteligência Artificial para organizar estudos, resumir conteúdos, criar materiais de revisão e documentar o processo de aprendizagem.

---

## 🎯 Objetivos

- Aprender SQL do básico ao avançado.
- Organizar um guia de consulta rápida.
- Desenvolver habilidades em Prompt Engineering.
- Utilizar o NotebookLM como ferramenta de aprendizagem.
- Compartilhar um material útil para outros estudantes.

---

## 📚 Conteúdo

- Introdução ao SQL
- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- INSERT
- UPDATE
- DELETE
- JOINs
- Subqueries
- Views
- CTEs
- Window Functions
- Índices

---

## 📖 Fontes Utilizadas

| Fonte | Link |
|-------|------|
| SQLBolt | https://sqlbolt.com |
| PostgreSQL | https://www.postgresql.org/docs |
| W3Schools | https://www.w3schools.com/sql |
| Microsoft Learn | https://learn.microsoft.com/training/ |
| Oracle Docs | https://docs.oracle.com |

---

## 🤖 Prompts Utilizados

### Prompt 1

> Explique o comando SELECT como se eu fosse iniciante.

### Prompt 2

> Compare INNER JOIN, LEFT JOIN, RIGHT JOIN e FULL JOIN.

### Prompt 3

> Gere cinco exercícios sobre SQL.

### Prompt 4

> Explique CTE utilizando exemplos.

### Prompt 5

> Faça um resumo em tópicos.

---

## ⚠ Aprendizados

Durante os testes foi possível perceber que:

- Prompts específicos geram respostas melhores.
- Solicitar exemplos melhora a compreensão.
- Pedir tabelas facilita comparações.
- Resumos ajudam na revisão.

---

## 📚 Miniguia SQL

### SELECT

Consulta dados.

```sql
SELECT *
FROM clientes;
```

---

### WHERE

Filtra registros.

```sql
SELECT *
FROM clientes
WHERE idade > 18;
```

---

### INNER JOIN

Une registros com correspondência entre duas tabelas.

```sql
SELECT *
FROM clientes
INNER JOIN pedidos
ON clientes.id = pedidos.cliente_id;
```

---

### GROUP BY

Agrupa registros.

```sql
SELECT cidade,
COUNT(*)
FROM clientes
GROUP BY cidade;
```

---

## 📖 Glossário

| Conceito | Definição |
|-----------|-----------|
| SELECT | Consulta dados |
| WHERE | Filtra linhas |
| JOIN | Une tabelas |
| GROUP BY | Agrupa registros |
| HAVING | Filtra grupos |
| CTE | Consulta temporária |
| VIEW | Consulta armazenada |
| INDEX | Melhora a performance |

---

## 💡 Prompts Reutilizáveis

- Explique este comando SQL.
- Crie exercícios sobre este tema.
- Faça um resumo em tópicos.
- Compare dois comandos SQL.
- Gere um mapa mental.
- Crie um quiz.
- Explique utilizando exemplos.

---

## 🚀 Tecnologias

- NotebookLM
- GitHub
- Markdown
- SQL

---

## 👨‍💻 Autor

Pedro Henrique Cordeiro de Carvalho

LinkedIn:

GitHub:

<p align="center">
  <img src="img/logo_brasileirao.webp" alt="Logo do Brasileirão" width="220">
</p>

<h1 align="center">Brasileirão 2026</h1>
<p align="center">TCA de Banco de Dados</p>

---

## Sobre o projeto

Trabalho de Conclusão de Ano (TCA) da disciplina de Banco de Dados. O projeto modela o
Campeonato Brasileiro em um banco **PostgreSQL**, hospedado no **Supabase**, e mostra os
resultados em um site feito com **HTML, CSS e JavaScript**.

O site lê o banco por meio de *views* e exibe tabelas de times, jogadores, jogos, clubes e
premiações, com um menu onde o usuário escolhe o que quer ver.

## O que o projeto tem

- **Banco de dados:** 8 tabelas principais (`estadio`, `clube`, `temporada`, `treinador`,
  `jogador`, `partida`, `gol` , `cartao` e `premios_posicao`), com chaves primárias, chaves estrangeiras e regras
  de validação (`CHECK`, `UNIQUE`).
- **Consultas SQL:** `JOIN`, `GROUP BY`, `HAVING`, subconsultas e views.
- **Site:** menu com abas, classificação, artilheiros, jogos por rodada, informações dos
  clubes e outras tabelas.

## Tecnologias

| Parte | Ferramenta |
|-------|------------|
| Banco de dados | PostgreSQL (Supabase) |
| Site | HTML, CSS e JavaScript |
| Acesso ao banco | Biblioteca `supabase-js` |

## Estrutura de arquivos

```
├── index.html                  página principal do site
├── css/                        estilos (geral, times, jogadores, jogos e clubes)
├── js/
│   ├── config.js               URL e chave do Supabase
│   └── script.js               busca os dados e preenche as tabelas
├── img/                        logos e escudos dos clubes
├── Brasileirao.sql             criação das tabelas
├── Inserts_brasileirao.sql     dados de exemplo
└── Consultas_brasileirao.sql   consultas e views
```

## Como executar

1. Crie um projeto no [Supabase](https://supabase.com).
2. No **SQL Editor**, rode os arquivos nesta ordem:
   1. `Brasileirao.sql`
   2. `Inserts_brasileirao.sql`
   3. `Consultas_brasileirao.sql`
3. Em **Connect**, copie a *Project URL* e a chave publicável (`sb_publishable_...`).
4. Cole os dois valores em `js/config.js`:
   ```js
   const SUPABASE_URL = 'sua-project-url';
   const SUPABASE_CHAVE = 'sua-chave-publicavel';
   ```
5. Abra o `index.html` no navegador.

## Sobre os dados

Os clubes, os estádios, os jogadores e os treinadores são reais. Os **placares, gols,
cartões e públicos são fictícios**, criados como dados de exemplo para o trabalho.

## Autor

**Jean Saraçol Feijó Junior** — 24/11/2026

# Data Lake Project

Projeto final de construção de um Data Lake

## Lakehouse com Neon (PostgreSQL) com dois datasets e-commerce (Olist) e Fórmula 1

Trabalho acadêmico que aplica a mesma arquitetura em dois datasets públicos do Kaggle:

- **Olist:** vendas, entregas e avaliações de um e-commerce brasileiro.
- **Fórmula 1 World Championship (1950-2020):** corridas, pilotos, equipes, circuitos e resultados.

## Arquitetura e conceito

CSV → Bronze (Parquet no Google Drive) → Silver (Neon) → Gold (Neon) → Gráficos

Por que separar em bronze, silver e gold? Para organizar o dado por estágio: bruto, tratado e pronto para análise. Assim é possível refazer o tratamento sem perder o original.

O que são a tabela fato e as dimensões? A fato é o centro do modelo estrela e guarda as métricas. As dimensões descrevem o contexto.

| Projeto | Fatos | Dimensões |
|---|---|---|
| Olist | `fato_vendas` (preço, frete, prazo, atraso, nota) | `dim_cliente`, `dim_produto`, `dim_vendedor`, `dim_data` |
| F1 | `fato_resultados` (grid, posição, pontos, abandono), `fato_sprints` | `dim_piloto`, `dim_equipe`, `dim_circuito`, `dim_corrida`, `dim_status`, `dim_data` |

Por que o Neon sozinho não é um lakehouse? Porque ele é um banco PostgreSQL, e um lakehouse também guarda arquivos em formato aberto num armazenamento separado. Neste projeto, a bronze está em Parquet no Google Drive, e a silver e a gold estão no Neon. É uma versão simplificada; formatos como Delta Lake ou Iceberg seriam um próximo passo.

## Tecnologias

Google Colab, Python, DuckDB, Neon PostgreSQL, Matplotlib

## Como executar

1. Baixei os datasets (Olist e Formula 1) no Kaggle.
   - Olist: CSVs em `lakehouse-mbapucsp/raw` no Drive.
   - F1: 14 CSVs convertidos para Parquet em `lakehouse-f1/bronze` no Drive.
2. Criei os schemas no Neon: `CREATE SCHEMA silver; CREATE SCHEMA gold;`
3. Criei o segredo `NEON_URL` no Colab.
4. Executei o notebook de cima para baixo: bronze → silver (DuckDB) → gold (psycopg2) → gráficos.

> **Atenção:** os dois projetos usam os mesmos schemas e ambos criam `gold.dim_data`. Rodar um depois do outro apaga a tabela do primeiro. Para manter os dois ao mesmo tempo, use schemas separados (por exemplo `silver_f1` e `gold_f1`).

## Perguntas de negócio

**Olist:** como as vendas, os prazos de entrega e as avaliações dos clientes variam por estado e categoria?

**F1:**
1. Como as vitórias, os pódios e os abandonos variam por equipe e por década?
2. Quanto a posição de largada influencia o resultado final, e isso mudou ao longo das décadas?
3. Quais equipes e pilotos converteram melhor as largadas em pontos em cada era?
4. Como a confiabilidade (abandonos por falha mecânica) evoluiu por equipe e por circuito?

## Principais resultados

**Olist**

- SP lidera as vendas.
- O prazo médio de entrega vai de cerca de 9 dias (SP) a 29 (RR).
- Nota média: cerca de 4,3 no prazo e 2,3 com atraso.
- Atraso causa nota baixa? Os dados mostram apenas uma associação. Para afirmar causa, seria preciso descartar outros fatores, como problemas com o produto ou o vendedor.

**F1**

- Volume carregado: 1.125 corridas, 26.759 resultados e 360 resultados de sprint, sem perda de linhas entre silver e gold.
- Nos anos 1950, a Ferrari foi a equipe com mais vitórias (30 em 361 largadas), e vários times abandonavam mais de 50% das corridas.
- Largada vs. chegada: [preencher com a correlação e o % de vitórias da pole por década]
- Maior conversão de largadas em pontos: [preencher com as equipes e pilotos por era]
- Confiabilidade: [preencher com a queda da taxa de falhas mecânicas por década]

## Limitações

**Olist:** dados históricos; geolocalização, pagamentos e tradução de categorias não foram usados na análise; a relação entre atraso e nota não prova causa.

**F1:**

- A pontuação mudou várias vezes ao longo das décadas, então comparar pontos entre eras exige cuidado.
- Pit stops existem só a partir de ~2011 e tempos de volta a partir de ~1996.
- A posição final só existe para quem terminou; nas décadas com muitos abandonos, a chegada média considera só os sobreviventes.
- Falha mecânica foi classificada por palavras-chave no campo `status`, então alguns casos podem ficar mal classificados.
- Equipes aparecem com nomes diferentes ao longo do tempo, e circuitos mudam de traçado.
- A década de 2020 é parcial.

## Team Members

| Name | Student ID (RA) |
|---|---|
| Gabriel Renato Silva de Carvalho  | 00376591 |
| Tamiris Coutinho de Oliveira      | 00374724 |

## Curso: MBA em Engenharia de Dados - PUC-SP
- Disciplina: Engenharia de Dados
- Professor(a): Daniel de Souza Carvalho

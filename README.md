# Projeto de DataLake 
Projeto final da aula de Engenharia de Dados contrução de um DataLake

# Lakehouse de e-commerce com Neon (PostgreSQL)

Trabalho acadêmico: análise de vendas, entregas e avaliações com o dataset público da Olist (Kaggle).

## Arquitetura e conceito
CSV → Bronze (Parquet no Google Drive) → Silver (Neon) → Gold (Neon) → Gráficos

Por que separar em bronze, silver e gold? Para organizar o dado por estágio: bruto, tratado e pronto para análise. Assim é possível refazer o tratamento sem perder o original.

O que são a tabela fato e as dimensões? A fato é o centro do modelo estrela e guarda os números das vendas (preço, frete, prazo, atraso e nota). As dimensões descrevem o contexto: cliente, produto, vendedor e data.

Por que o Neon sozinho não é um lakehouse? Porque ele é um banco PostgreSQL, e um lakehouse também guarda arquivos em formato aberto num armazenamento separado. Neste projeto, a bronze está em Parquet no Google Drive, e a silver e a gold estão no Neon. É uma versão simplificada; formatos como Delta Lake ou Iceberg seriam um próximo passo.

Atraso causa nota baixa? Os dados mostram apenas uma associação: pedidos atrasados têm nota média de cerca de 2,3, contra 4,3 no prazo. Para afirmar causa, seria preciso descartar outros fatores, como problemas com o produto ou o vendedor.


## Tecnologias
Google Colab, Python, DuckDB, Neon PostgreSQL, Matplotlib

## Como executar
1. Baixei o dataset da Olist e coloquei os CSVs em `lakehouse-mbapucsp/raw` no Drive.
2. Criei os schemas no Neon: `CREATE SCHEMA silver; CREATE SCHEMA gold;`
3. Criei o segredo `NEON_URL` no Colab.
4. Executei o notebook de cima para baixo.

## Principais resultados
- SP lidera as vendas.
- O prazo médio de entrega vai de cerca de 9 dias (SP) a 29 (RR).
- Nota média: cerca de 4,3 no prazo e 2,3 com atraso.

## Limitações
Dados históricos; geolocalização, pagamentos e tradução de categorias
não foram usados na análise; a relação entre atraso e nota não prova causa.

## Integrantes: 

## Integrantes

| Nome | RA |
|---|---|
| Gabriel Renato Silva de Carvalho  | ra00376591 |
| Tamiris Coutinho de Oliveira      | ra00374724 |

## Curso: MBA em Engenharia de Dados - PUC-SP
- Disciplina: Engenharia de Dados
- Professor(a): Daniel de Souza Carvalho

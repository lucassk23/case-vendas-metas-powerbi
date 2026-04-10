# Desafio Vendas x Metas

Dashboard desenvolvido em **Power BI** para análise da evolução do faturamento, comparação com metas e avaliação do desempenho entre **2017 e 2018**, com base no case **Desafio Vendas x Metas**.

## Objetivo

Construir um dashboard que permita:

- analisar o **faturamento total** e compará-lo com a **meta**
- identificar **categorias** e **subcategorias** de maior destaque
- comparar o desempenho entre **2017 e 2018**
- destacar variações relevantes e gerar **insights executivos**

---

## Estrutura do dashboard

O relatório foi organizado em **2 páginas**:

### 1. Visão Geral
Página voltada para a análise macro do período completo, contendo:

- faturamento total
- meta total
- % de atingimento da meta
- categoria com maior faturamento
- participação do faturamento por categoria
- top 3 subcategorias
- distribuição do faturamento por continente nas principais subcategorias

### 2. Comparativo 2017 x 2018
Página voltada para análise comparativa entre os anos, contendo:

- faturamento de 2017
- faturamento de 2018
- variação absoluta e percentual
- comparação do faturamento por categoria
- variação % por subcategoria
- análise específica da subcategoria **Desktops**
- top 3 subcategorias em 2018
- comparação com o ranking do período total
- bloco de insights com os principais destaques

---

## Fontes de dados utilizadas

O case foi desenvolvido a partir dos seguintes arquivos de origem:

- `Vendas.xlsx`
- `Metas.xlsx`
- `Cliente.xlsx`
- `Produto.csv`
- `Localizacao.csv`
- `Subcategoria.json`

> **Observação:** os arquivos de dados de origem **não foram publicados neste repositório** por segurança e para evitar compartilhamento indevido da base utilizada no case.

---

## Modelagem dos dados

O modelo foi estruturado com foco em análise dimensional, a partir das seguintes entidades principais:

- **Vendas**
- **Metas**
- **Cliente**
- **Produto**
- **Subcategoria**
- **Localização**
- **Calendário**

Também foi criada uma **tabela calendário** para suporte às análises temporais e comparações anuais.

Para mais detalhes:
- [`docs/medidas_dax.md`](docs/medidas_dax.md)
- [`docs/explicacao_modelagem.md`](docs/explicacao_modelagem.md)

---

## Principais métricas criadas

Entre as medidas desenvolvidas no Power BI, destacam-se:

- **Faturamento**
- **Meta**
- **% de Atingimento da Meta**
- **Faturamento 2017**
- **Faturamento 2018**
- **Variação 2018 vs 2017**
- **Variação % 2018 vs 2017**
- **% de Representatividade**
- **Variação % por Categoria**
- **Variação % por Subcategoria**

A documentação detalhada das medidas está disponível em:
- [`docs/medidas_dax.md`](docs/medidas_dax.md)

---

## Principais insights encontrados

### Visão geral do período
- O faturamento total do período foi de **R$ 171,38 Mi**
- A meta total foi de **R$ 205,02 Mi**
- O atingimento da meta foi de **83,59%**
- A categoria **Computers** foi responsável pela maior parte do faturamento
- As 3 subcategorias com maior faturamento foram:
  - **Projectors & Screens**
  - **Laptops**
  - **Desktops**

### Comparativo 2017 x 2018
- O faturamento cresceu **27,19%** em 2018 em relação a 2017
- Nem todas as subcategorias tiveram crescimento
- **Desktops** apresentou queda no período
- A **Europa** foi o principal continente responsável pela queda de faturamento em **Desktops**
- **Computers** foi a categoria com maior faturamento em 2018
- O top 3 de subcategorias em 2018 foi o mesmo do período total

---

## Estrutura do repositório

```text
.
├── README.md
├── .gitignore
├── images/
│   ├── pagina1_visao_geral.png
│   └── pagina2_comparativo_2017_2018.png
└── docs/
    ├── Desafio_Vendas_x_Metas.pdf
    ├── medidas_dax.md
    └── explicacao_modelagem.md
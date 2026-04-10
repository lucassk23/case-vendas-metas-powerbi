# explicacao_modelagem.md

## Explicação da modelagem — Desafio Vendas x Metas

Este documento descreve a lógica de modelagem adotada no dashboard em Power BI para o case **Desafio Vendas x Metas**.

---

## 1. Objetivo da modelagem

A modelagem foi construída para permitir:

- análise consolidada de faturamento e meta
- comparação entre 2017 e 2018
- análise por categoria e subcategoria
- análise por cliente e localização
- avaliação do desempenho por continente

O foco foi montar um modelo simples, limpo e adequado para responder às perguntas do case.

---

## 2. Fontes de dados utilizadas

Foram utilizados os seguintes arquivos:

- `Vendas.xlsx`
- `Metas.xlsx`
- `Cliente.xlsx`
- `Produto.csv`
- `Localizacao.csv`
- `Subcategoria.json`

Cada arquivo foi tratado no Power Query antes de entrar no modelo final.

---

## 3. Tabelas do modelo

### 3.1 Vendas
Tabela fato principal do modelo.

**Campos principais:**
- Data da Venda
- Data de Envio
- ID Produto
- ID Cliente
- Número da Venda
- Custo Unitário
- Preço Unitário
- Quantidade
- Desconto
- Valor Venda
- Valor Custo

**Papel no modelo:** concentrar o histórico transacional e servir de base para as análises de faturamento.

---

### 3.2 Metas
Tabela de metas de faturamento.

**Campos principais:**
- Ano
- Continente
- Categoria
- Valor Meta

**Papel no modelo:** permitir comparação entre o faturamento realizado e as metas estabelecidas.

**Observação importante:** a tabela de metas não possui data completa, apenas `Ano`. Por isso, a filtragem foi tratada por medida DAX com `TREATAS`, e não apenas por relacionamento físico tradicional.

---

### 3.3 Cliente
Tabela dimensão de clientes.

**Campos principais:**
- ID Cliente
- Tipo Cliente
- Nome
- ID Localização

**Tratamento realizado:**
- criação do campo `Nome`
- junção de `Primeiro Nome` + `Sobrenome` para pessoas físicas
- uso de `Nome Empresa` para clientes corporativos

**Papel no modelo:** permitir segmentações e análises ligadas ao cadastro de clientes.

---

### 3.4 Produto
Tabela dimensão de produtos.

**Campos principais:**
- ID Produto
- Produto
- Marca
- ID Subcategoria
- Categoria
- Subcategoria

**Tratamento realizado:**
- limpeza do CSV
- identificação da marca
- extração do ID do produto
- extração do nome do produto
- vínculo com a tabela de subcategoria

**Papel no modelo:** permitir análises por categoria, subcategoria e produto.

---

### 3.5 Subcategoria
Tabela auxiliar de classificação.

**Campos principais:**
- ID Subcategoria
- Subcategoria
- Categoria

**Papel no modelo:** complementar a dimensão produto e facilitar a classificação dos itens.

---

### 3.6 Localizacao
Tabela dimensão geográfica.

**Campos principais:**
- ID Localização
- Cidade
- Estado
- País
- Continente

**Papel no modelo:** permitir análises geográficas, especialmente por continente.

---

### 3.7 Calendario
Tabela dimensão de tempo.

**Campos principais:**
- Date
- Ano
- Mês
- Número do Mês
- AnoMes
- Trimestre
- Dia

**Papel no modelo:** suportar filtros de tempo, comparações anuais e ordenação cronológica.

---

## 4. Estrutura da modelagem

A modelagem seguiu a lógica de **modelo estrela**, com:

- **tabela fato principal:** `Vendas`
- **dimensões:** `Cliente`, `Produto`, `Subcategoria`, `Localizacao`, `Calendario`
- **tabela complementar de metas:** `Metas`

### Relacionamentos principais
- `Vendas[ID Produto]` → `Produto[ID Produto]`
- `Vendas[ID Cliente]` → `Cliente[ID Cliente]`
- `Cliente[ID Localização]` → `Localizacao[ID Localização]`
- `Produto[ID Subcategoria]` → `Subcategoria[ID Subcategoria]` *(caso mantida separada)*
- `Vendas[Data da Venda]` → `Calendario[Date]`

---

## 5. Tratamento específico da tabela Metas

A tabela `Metas` não possuía uma data completa no nível diário, mas sim:
- `Ano`
- `Categoria`
- `Continente`

Por isso, sua filtragem exigiu uma abordagem diferente da utilizada em `Vendas`.

### Solução adotada
Foi utilizada uma medida com `TREATAS` para aplicar o contexto de:
- ano
- categoria
- continente

Exemplo:

```DAX
Meta Ajustada =
CALCULATE(
    SUM(Metas[Valor Meta]),
    TREATAS(VALUES(Calendario[Ano]), Metas[Ano]),
    TREATAS(VALUES(Produto[Categoria]), Metas[Categoria]),
    TREATAS(VALUES(Localizacao[Continente]), Metas[Continente])
)
```

### Vantagem dessa abordagem
- evita relacionamentos ambíguos
- respeita o contexto dos filtros da página
- melhora a consistência dos visuais comparando faturamento e meta

---

## 6. Tabela calendário

A tabela calendário foi criada em DAX e cobre o intervalo necessário para o case.

### Exemplo de criação
```DAX
Calendario =
ADDCOLUMNS(
    CALENDAR(DATE(2017,1,1), DATE(2019,12,31)),
    "Ano", YEAR([Date]),
    "MesNumero", MONTH([Date]),
    "Mes", FORMAT([Date], "MMMM"),
    "AnoMes", FORMAT([Date], "YYYY-MM"),
    "Trimestre", "T" & FORMAT([Date], "Q"),
    "Dia", DAY([Date])
)
```

### Cuidados adotados
- a tabela foi marcada como **tabela de datas**
- a coluna `Mes` foi classificada por `MesNumero`

---

## 7. Lógica analítica do dashboard

### Página 1 — Visão Geral
Objetivo:
- mostrar o panorama macro do período completo
- comparar faturamento e meta
- destacar categorias e subcategorias líderes

Principais elementos:
- cards de faturamento, meta e atingimento
- participação do faturamento por categoria
- top 3 subcategorias
- distribuição por continente nas principais subcategorias

---

### Página 2 — Comparativo 2017 x 2018
Objetivo:
- comparar o desempenho entre os anos
- destacar crescimento, queda e mudança de representatividade
- identificar a origem da queda da subcategoria Desktops

Principais elementos:
- cards com faturamento 2017, faturamento 2018, variação absoluta e variação percentual
- gráfico de faturamento por categoria
- gráfico de variação % por subcategoria
- gráfico de Desktops por continente
- top 3 subcategorias
- bloco de insights

---

## 8. Decisões de modelagem

As principais decisões tomadas foram:

### Uso de `Valor Venda` na fato
Em vez de recalcular o faturamento em todos os visuais, o modelo utilizou a coluna `Valor Venda` da tabela `Vendas` para simplificar as medidas.

### Separação entre medidas base e medidas analíticas
Foram criadas medidas base, como `Faturamento` e `Meta`, e medidas derivadas para:
- variação
- atingimento
- representatividade
- comparação anual

### Uso de filtros temporais pela tabela calendário
Todas as comparações anuais usam `Calendario[Ano]`, evitando inconsistências vindas de colunas de ano espalhadas em várias tabelas.

### Meta tratada por medida, não por relacionamento complexo
Como a tabela `Metas` tinha granularidade diferente da tabela `Vendas`, a melhor solução foi controlar o contexto via DAX.

---

## 9. Benefícios da modelagem adotada

A estrutura escolhida trouxe as seguintes vantagens:

- boa legibilidade do modelo
- flexibilidade para filtros por ano, categoria e continente
- facilidade para comparação entre anos
- suporte adequado aos visuais do dashboard
- consistência na comparação entre faturamento e meta

---

## 10. Considerações finais

A modelagem foi construída com foco em:
- responder diretamente ao enunciado do case
- manter simplicidade estrutural
- facilitar a manutenção das medidas
- garantir clareza na interpretação dos resultados

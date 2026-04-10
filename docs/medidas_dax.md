# medidas_dax.md

## Medidas DAX do projeto — Desafio Vendas x Metas

Este documento reúne as principais medidas utilizadas no dashboard em Power BI.

> Observação: os nomes de tabelas e colunas abaixo seguem a estrutura usada no projeto. Caso o modelo tenha nomes ligeiramente diferentes, basta ajustar os identificadores no Power BI.

---

## 1. Medidas base

### Faturamento
```DAX
Faturamento =
SUM(Vendas[Valor Venda])
```

**Objetivo:** somar o valor total vendido no contexto atual do relatório.

---

### Meta
```DAX
Meta =
SUM(Metas[Valor Meta])
```

**Objetivo:** somar a meta total no contexto atual.

> Esta medida simples funciona bem quando a tabela de metas já está corretamente filtrada pelo contexto do visual.

---

### Meta por Ano
```DAX
Meta por Ano =
CALCULATE(
    SUM(Metas[Valor Meta]),
    TREATAS(VALUES(Calendario[Ano]), Metas[Ano])
)
```

**Objetivo:** aplicar o filtro de ano da tabela calendário na tabela de metas.

**Quando usar:** visuais anuais, especialmente quando a tabela `Metas` possui apenas a coluna `Ano`, e não uma data completa.

---

### Meta Ajustada
```DAX
Meta Ajustada =
CALCULATE(
    SUM(Metas[Valor Meta]),
    TREATAS(VALUES(Calendario[Ano]), Metas[Ano]),
    TREATAS(VALUES(Produto[Categoria]), Metas[Categoria]),
    TREATAS(VALUES(Localizacao[Continente]), Metas[Continente])
)
```

**Objetivo:** fazer a meta respeitar simultaneamente os filtros de:
- ano
- categoria
- continente

**Quando usar:** comparações de meta em gráficos e páginas com filtros cruzados.

---

## 2. Indicadores de desempenho

### % de Atingimento da Meta
```DAX
% de Atingimento da Meta =
DIVIDE([Faturamento], [Meta Ajustada])
```

**Objetivo:** medir o quanto do objetivo foi alcançado.

---

### Diferença entre Meta e Faturamento
```DAX
Diferença entre Meta e Faturamento =
[Faturamento] - [Meta Ajustada]
```

**Objetivo:** mostrar o valor absoluto acima ou abaixo da meta.

> Caso prefira exibir “quanto faltou para a meta”, basta inverter a ordem:
```DAX
Diferença para Meta =
[Meta Ajustada] - [Faturamento]
```

---

## 3. Medidas para comparação anual

### Faturamento 2017
```DAX
Faturamento 2017 =
CALCULATE(
    [Faturamento],
    Calendario[Ano] = 2017
)
```

---

### Faturamento 2018
```DAX
Faturamento 2018 =
CALCULATE(
    [Faturamento],
    Calendario[Ano] = 2018
)
```

---

### Variação 2018 vs 2017
```DAX
Variação 2018 vs 2017 =
[Faturamento 2018] - [Faturamento 2017]
```

**Objetivo:** mostrar a diferença absoluta entre os dois anos.

---

### Variação % 2018 vs 2017
```DAX
Variação % 2018 vs 2017 =
DIVIDE(
    [Variação 2018 vs 2017],
    [Faturamento 2017]
)
```

**Objetivo:** mostrar o crescimento ou queda percentual entre 2017 e 2018.

---

## 4. Medidas de participação e representatividade

### % Faturamento Categoria
```DAX
% Faturamento Categoria =
DIVIDE(
    [Faturamento],
    CALCULATE([Faturamento], ALL(Produto[Categoria]))
)
```

**Objetivo:** calcular a participação da categoria no total faturado.

---

### % Faturamento Subcategoria
```DAX
% Faturamento Subcategoria =
DIVIDE(
    [Faturamento],
    CALCULATE([Faturamento], ALL(Produto[Subcategoria]))
)
```

**Objetivo:** calcular a participação da subcategoria no total faturado.

---

### Faturamento Desktops
```DAX
Faturamento Desktops =
CALCULATE(
    [Faturamento],
    Produto[Subcategoria] = "Desktops"
)
```

**Objetivo:** isolar o faturamento da subcategoria Desktops.

---

### % Representatividade Desktops
```DAX
% Representatividade Desktops =
DIVIDE(
    [Faturamento Desktops],
    [Faturamento]
)
```

**Objetivo:** calcular a participação de Desktops no faturamento total do ano ou contexto selecionado.

---

### Variação de Representatividade Desktops
```DAX
Variação de Representatividade Desktops =
CALCULATE([% Representatividade Desktops], Calendario[Ano] = 2018)
-
CALCULATE([% Representatividade Desktops], Calendario[Ano] = 2017)
```

**Objetivo:** mostrar a mudança de participação de Desktops entre 2017 e 2018.

> O resultado é melhor interpretado em **pontos percentuais (p.p.)**.

---

## 5. Medidas de variação por categoria e subcategoria

### Variação % Categoria 2018 vs 2017
```DAX
Variação % Categoria 2018 vs 2017 =
DIVIDE(
    CALCULATE([Faturamento], Calendario[Ano] = 2018) -
    CALCULATE([Faturamento], Calendario[Ano] = 2017),
    CALCULATE([Faturamento], Calendario[Ano] = 2017)
)
```

**Objetivo:** calcular a variação percentual do faturamento de cada categoria entre 2017 e 2018.

---

### Variação % Subcategoria 2018 vs 2017
```DAX
Variação % Subcategoria 2018 vs 2017 =
DIVIDE(
    CALCULATE([Faturamento], Calendario[Ano] = 2018) -
    CALCULATE([Faturamento], Calendario[Ano] = 2017),
    CALCULATE([Faturamento], Calendario[Ano] = 2017)
)
```

**Objetivo:** calcular a variação percentual do faturamento de cada subcategoria entre 2017 e 2018.

> A diferença entre as duas medidas acima está no **campo usado no visual**:
- para categoria: `Produto[Categoria]`
- para subcategoria: `Produto[Subcategoria]`

---

## 6. Medidas auxiliares para análise visual

### Meta %
```DAX
Meta % = 1
```

**Objetivo:** criar uma linha de referência de 100% em gráficos de atingimento percentual.

---

### Ranking de Subcategoria
```DAX
Ranking Subcategoria =
RANKX(
    ALL(Produto[Subcategoria]),
    [Faturamento],
    ,
    DESC
)
```

**Objetivo:** apoiar filtros de Top N e análises de ranking.

---

## 7. Tabela calendário

### Tabela Calendário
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

**Objetivo:** suportar comparações temporais e organização cronológica do dashboard.

---

## 8. Observações finais

- Sempre marcar a tabela `Calendario` como **tabela de datas**.
- Para a coluna `Mes`, utilizar **Classificar por coluna** com `MesNumero`.
- Em visuais de comparação anual, utilizar preferencialmente `Calendario[Ano]` como eixo.
- Para a tabela `Metas`, o uso de `TREATAS` foi importante porque o arquivo possuía **Ano**, e não uma data completa.

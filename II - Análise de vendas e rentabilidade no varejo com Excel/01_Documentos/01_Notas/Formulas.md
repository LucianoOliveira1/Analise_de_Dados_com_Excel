- - - - - - - - - - - - - - - - - - - - - -

##### **Power Query > Colunas Condicionais**

- - - - - - - - - - - - - - - - - - - - - -

* Coluna: Discount Range *(criada em 27/11, na Consulta 02_Base_Tratada)*

```
each
    if [Discount] > 0 and [Discount] <= 0.2 then "Low"
    else if [Discount] > 0.2 and [Discount] <= 0.4 then "Moderate"
    else if [Discount] > 0.4 and [Discount] <= 0.6 then "High"
    else if [Discount] > 0.6 then "Very High"
    else "No Discount"
```

* Coluna: Financial Result *(criada em 01/12, na Consulta 02_Base_Tratada)*

```
each
    if [Profit] > 0 then "Profit"
    else if [Profit] < 0 then "Loss"
    else "Break-Even"
```

- - - - - - - - - - - - - - - - - - - - - -

##### Modelo de Dados > Medidas DAX

- - - - - - - - - - - - - - - - - - - - - -

*(criadas em 03/12, a partir da Consulta 02_Base_Tratada carregada no modelo)*

* Total de Registros:

`Total de Registros:=COUNTROWS('02_Base_Tratada')`

* Vendas Totais:

`Vendas Totais:=SUM('02_Base_Tratada'[Sales])`

* Qtd. Vendida:

`Qtd. Vendida:=SUM('02_Base_Tratada'[Quantity])`

* Lucro Total:

`Lucro Total:=SUM('02_Base_Tratada'[Profit])`

* Margem de Lucro:

`Margem de Lucro:=DIVIDE([Lucro Total];[Vendas Totais])`

* Desconto Médio:

`Desconto Médio:=AVERAGE('02_Base_Tratada'[Discount])`

* Desconto Mediano:

`Desconto Mediano:=MEDIAN('02_Base_Tratada'[Discount])`

* Registros com Prejuízo:

`Registros com Prejuizo := CALCULATE(COUNTROWS('02_Base_Tratada');'02_Base_Tratada'[Financial Result] = "Loss")`

* Taxa Registros com Prejuízo:

`Taxa Registro com Prejuizo:=DIVIDE([Registros com Prejuizo];[Total de Registros])`



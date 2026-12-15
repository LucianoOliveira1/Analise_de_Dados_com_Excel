### Códigos do Power Query

##### Coluna Condicional

###### Discount Range

```
each
    if [Discount] > 0 and [Discount] <= 0.2 then "Low"
    else if [Discount] > 0.2 and [Discount] <= 0.4 then "Moderate"
    else if [Discount] > 0.4 and [Discount] <= 0.6 then "High"
    else if [Discount] > 0.6 then "Very High"
    else "No Discount"
```

###### Financial Result

```
each
    if [Profit] > 0 then "Profit"
    else if [Profit] < 0 then "Loss"
    else "Break-Even"
```

---

### Medidas DAX

##### Medidas de Totais

###### Registros

Contagem do total de Linhas na tabela

`Registros := Countrows('02_Base_Tratada')`

###### Faturamento

Soma de todos os valores da coluna Sales

`Faturamento := Sum('02_Base_Tratada'[Sales])`

###### Qtd. Vendida

Soma de todos os valores da coluna Quantity

`Qtd. Vendida := Sum('02_Base_Tratada'[Quantity])`

###### Lucro

Soma de todos os valores da coluna Profit, incluindo os valores negativos

`Lucro := Sum('02_Base_Tratada[Profit]')`

###### Margem de Lucro

$$
\text{Margem = }\frac{\text{Lucro Total}}{{Faturamento Total}}
$$

` Margem := Divide([Lucro];[Faturamento])`

###### Receita Med. Unid.

$$
\text{Receita Média por Unidade = }\frac{\text{Faturamento}}{\text{Qtd. Vendida}}
$$

`Receita Med. Unid := [Faturamento]/[Qtd. Vendida]`

###### Lucro Pos. Ac.

Lucro positivo acumulado = Soma de todos os valores de Profit > 0

`Lucro Pos. Ac := Calculate(Sum('02_Base_Tratada'[Profit]);'02_Base_Tratada'[Profit] > 0)`

---

##### Medidas de Desconto

###### Reg. Desconto

Total de Registros com Discount > 0

`Reg. Desconto := Calculate(Registros;'02_Base_Tratada'[Discount] > 0)`

###### % Reg. com Desconto

Porcentagem dos registros que possuem algum tipo de desconto

`% Reg. Desconto := Divide([Reg. Desconto];[Registros])`

###### Desconto Médio e Mediano

`Desconto Medio := Avarege('02_Base_Tratada'[Discount])`

`Desconto Mediano := Median('02_Base_Tratada'[Discount])`

###### Fat. com Desconto

Soma dos valores de Sales que possuem desconto

`Fat. com Desconto := Calculate([Faturamento];'02_Base_Tratada'[Discount] > 0)`

###### % Fat. em Reg. Desconto

Porcentagem do Faturamento em registros com desconto

`% Fat. em Reg. Desconto := Divide([Fat. com Desconto];[Faturamento])`

---

##### Medidas de Lucro

###### Reg. com Lucro

Total de registros com lucro (Profit > 0)

`Reg. com Lucro:=CALCULATE(COUNTROWS('02_Base_Tratada');'02_Base_Tratada'[Profit] > 0)`



###### Tx Reg. com  Lucro

Taxa de registros com lucro

`Tx Reg. com Lucro:=DIVIDE([Reg. com Lucro];[Registros])`



###### Lucro Medio e Mediano

`Lucro Medio:=CALCULATE(AVERAGE('02_Base_Tratada'[Profit]);'02_Base_Tratada'[Profit] > 0)`

`Lucro Mediano:=CALCULATE(MEDIAN('02_Base_Tratada'[Profit]);'02_Base_Tratada'[Profit] > 0)`



###### Lucro Pos. Ac.

Lucro positivo acumulado = Soma de todos os valores de Profit > 0

`Lucro Pos. Ac:=CALCULATE(SUM('02_Base_Tratada'[Profit]);'02_Base_Tratada'[Profit]>0)`

##### Medidas de Prejuizo

###### Reg com Prejuizo

Total de registros na coluna Profit < 0

`Reg. com Prejuizo := Calculate(Countrows('02_Base_Tratada');'02_Base_Tratada'[Profit] < 0)`

###### Tx Reg. Prejuizo

Taxa de registros com prejuizo

$$
\text{Taxa de Prejuizos = }\frac{\text{Total de Registros com Prejuizo}}{\text{Total de Registros}}
$$

`Tx Reg. Prejuizos := Divide([Reg. com Prejuizos];[Registros])`

###### PJZ Médio e Mediano

Prejuizo médio e mediano

`Pjz Medio := Calculate(avarege('02_Base_Tratada'[Profit]);'02_Base_Tratada'[Profit] < 0)`

`Pjz Mediano := Calculate(Median('02_Base_Tratada'[Profit]);'02_Base_Tratada'[Profit] < 0)`

###### PJZ Acumulado

Prejuizo acumulado

`Pjz Acumulado := Caclculate(Sum('02_Base_Tratada'[Profit]);'02_Base_Tratada'[Profi] < 0)`

###### Part. Pjz no Lucro

Participaçãos dos prejuizos no lucro

`Part. Pjz no Lucro := Divide(Abs([Pjz Acumulado]); [Lucro Pos. Ac])`

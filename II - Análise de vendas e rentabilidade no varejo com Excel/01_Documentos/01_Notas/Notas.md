# 27/11/2026

### **Pasta de Trabalho**

* Criação da Guia 01\_Leia-Me;
* Importação dos dados do dataset SampleSuperstore.csv para o power query sem detecção automática de tipo de dados;

### **Power Query**

* Consulta de importação renomeada para "Base\_Original"

##### Consulta - Base\_Original

* Primeira linha transformada em cabeçalho;
* Mantida apenas como consulta (não carregada na pasta de trabalho), para não pesar o arquivo;
* Consulta duplicada como referencia para tratamento e limpeza dos dados e renomeada como "Base\_Tratada";

##### Consulta - Base\_Tratada

* Alteração dos tipos de dados:
  * Quantity = Número Inteiro;
  * Sales, Discount e Profit = Número Decimal (localidade Inglês - Estados Unidos);
* Colunas removidas (não necessárias para responder às perguntas de negócio): Ship Mode, Country, City, State, Postal Code;
* Coluna criada: "Discount Range" (faixa de desconto);
* Consulta carregada para a pasta de trabalho e guia renomeada para 02\_Base\_Tratada;

### **Pasta de Trabalho**

##### Guia 02\_Base\_Tratada

###### Tabela Base\_Tratada

* Sales e Profit formatadas como Moeda (2 casas decimais);
* Discount formatada como Porcentagem (sem casas decimais);
* Formatação condicional em Profit: vermelho claro (< 0), amarelo claro (= 0), verde (> 0);

# 01/12/2026

### **Pasta de Trabalho**

* Criação da Guia 03\_Analise

### **Power Query**

##### Consulta - Base\_Tratada

* Coluna criada: "Financial Result" (status do resultado financeiro: Profit / Loss / Break-Even);

### **Pasta de Trabalho**

##### Guia 02\_Base\_Tratada

###### Tabela Base\_Tratada

* Formatação condicional aplicada à coluna Financial Result;

##### Guia 03\_Analise

* Criação da Tabela Dinâmica Analise\_Categoria com base na tabela Base\_Tratada;
* Criação da Tabela Dinâmica Analise\_SubCategoria com base na tabela Base\_Tratada;
* Criação da Tabela Dinâmica Analise\_Desconto com base na tabela Base\_Tratada;

# 02/12/2026

### **Pasta de Trabalho**

* Criação da Guia 04\_Dashboard

##### Guia 03\_Analise

* Criação da Tabela Dinâmica regiao\_segmento com base na tabela Base\_Tratada;

##### Guia 03\_Analise

###### Tabela Dinamica Analise\_Desconto

* Colunas adicionadas, fora da tabela:
  * % = Qtd. de Lucros Negativos da Faixa / Total de Lucros Negativos → % geral de lucro negativo por faixa;
  * % de Lucro Negativo = Qtd. de Lucros Negativos da Faixa / Total de Valores da Faixa → % de valores da faixa que são lucro negativo;

# 03/12/2026

### **Repositório**

* Atualização do documento de definição do projeto: passa a prever o uso do Power Pivot na análise;

### **Power Query**

* Consulta 02\_Base\_Tratada carregada para o Modelo de Dados;

### **Modelo de Dados**

* Medidas criadas (ver fórmulas DAX em Formulas.md):
  * Total de Registros;
  * Vendas Totais;
  * Qtd. Vendida;
  * Lucro Total;
  * Margem de Lucro;
  * Desconto Médio;
  * Desconto Mediano;
  * Registros com Prejuízo;
  * Taxa Registros com Prejuízo;

### **Pasta de Trabalho**

> ***Observação:** as guias 03\_Analise e 04\_Dashboard são recriadas nesta etapa, agora baseadas no Modelo de Dados / Power Pivot (substituindo as tabelas dinâmicas criadas em 01/12 e 02/12).*

##### Guia 03\_Analise

- Criação das Tabelas Dinamicas:

  - Categoria

  - Sub\_Categoria

  - Faixa\_Desconto

  - Regiao\_Segmento

*Fonte: Consulta 02\_Base\_Tratada (modelo de dados) — células vazias preenchidas com 0;*

##### Guia 04_Dashboard

- Criação dos Cartões:

  - Faturamento Total;

  - Lucro Total;

  - Margem de Lucro;

  - Quantidade Vendida;

- Inclusão de icones e formatação de cores e tamanhos dos cartões;

# 04/12/2026

### **Pasta de Trabalho**

##### Guia 04_Dashboard

- Criação de area para segmentação de dados/filtros:

  - Region;

  - Segment;

  - Category;

  - Sub-Category;

  - Discount Range;

  - Financial Result;

# 08/12/2026

### <span style="color:White">Pasta de Trabalho</span>

##### Guia 04_Dashboard

- Criação dos Graficos das perguntas de Negócio:

  - Desempenho comercial

    - Total de Vendas por Categoria + % de Participação no Total;

    - Sub Categorias MAIS Vendidas;

    - Sub Categorias MENOS Vendidas;

    - % de no Total de Vendas por Sub Categoria;

    - Total de Vendas por Sub Categoria;

  - Rentabilidade

    - Lucro por Categoria e Sub Categoria;

    - Margem de Lucro por Categoria;

    - Taxa de Registros com Prejuizo por Categoria;

    - Lucro e Margem por Regiões;

    - Margem de Lucro por Sub Categoria;

  - Descontos

    - Margem e Lucro Total por Faixa de Desconto;

    - Total de Registros com Prejuizo por Faixa de Desconto;

    - Taxa de Registros com Prejuizo por Faixa de Desconto;

#  09/12/2026

### <span style="color:White">Pasta de Trabalho</span>

##### Guia 04_Dashboard

- Criação dos Graficos das perguntas de Negócio:

  - Descontos

    - Faixa de Desconto e Margem de Lucro por Categoria;

    - Faixa de Desconto e Margem de Lucro por Sub Categoria;

#  10/12/2026

### <span style="color:White">Pasta de Trabalho</span>

##### Guia 03_Analise

- Tabelas dinamicas de analise refeitas;

- Criado tabelas auxiliares de totais;

##### Guia 04_Dashboard

- Dashboard refeito até a primeira pergunta da categoria de desconto;



#  11/12/2026

### <span style="color:White">Pasta de Trabalho</span>

##### Guia 04_Dashboard

- Finalizado a seção de Descontos;
- Iniciado a seção de Região e Segmento, estando pendente de realização as visualizações das perguntas 2 e 3 do item 4.4;

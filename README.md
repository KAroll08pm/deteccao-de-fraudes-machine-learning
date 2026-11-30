# Detecção de Fraudes em Cartões de Crédito

Projeto de Ciência de Dados e Machine Learning para identificar
transações potencialmente fraudulentas em uma base de operações com
cartão de crédito.

> Projeto desenvolvido para fins de estudo e portfólio. Os resultados
> são experimentais e não representam garantia de desempenho em ambiente
> financeiro real.

## Visão geral

O objetivo é comparar duas abordagens de aprendizado de máquina:

-   **Random Forest:** modelo supervisionado de classificação.
-   **Isolation Forest:** método não supervisionado de detecção de
    anomalias.

A base contém **284.807 transações**, das quais **492 são fraudes**.
Isso representa aproximadamente **0,1727%** de transações fraudulentas,
caracterizando um forte desbalanceamento entre as classes.

## Objetivos

-   Explorar a distribuição e a qualidade dos dados;
-   preparar os atributos para treinamento;
-   lidar metodologicamente com o desbalanceamento das classes;
-   comparar um modelo supervisionado e um método não supervisionado;
-   avaliar os modelos com precisão, recall, F1-score e matriz de
    confusão.

## Tecnologias

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   Google Colab / Jupyter Notebook

## Estrutura dos dados

A variável-alvo é `Class`:

  Valor   Significado
  ------- -----------------------
  `0`     Transação normal
  `1`     Transação fraudulenta

A base possui 31 colunas, incluindo `Time`, `Amount`, variáveis
anonimizadas (`V1` a `V28`) e a variável-alvo `Class`.

Na preparação, foi criada a variável `Amount_Log` a partir de `Amount`
usando `log1p`. A coluna original `Amount` foi retirada dos atributos
após essa transformação.

## Metodologia

1.  Carregamento da base;
2.  análise exploratória, incluindo valores ausentes, duplicatas e
    distribuição da classe;
3.  criação de `Amount_Log`;
4.  divisão estratificada em treinamento (60%), validação (20%) e teste
    (20%);
5.  ajuste do `StandardScaler` de `Time` somente com os dados de
    treinamento;
6.  treinamento do Random Forest e do Isolation Forest;
7.  seleção da taxa `contamination` do Isolation Forest com base no
    F1-score da classe fraude na validação;
8.  comparação dos modelos na validação;
9.  treinamento final com treino + validação e avaliação no conjunto de
    teste.

A auditoria dos índices confirmou que não há sobreposição entre os
conjuntos de treinamento, validação e teste.

## Resultados

Resultados calculados no conjunto de teste da execução registrada no
notebook:

  Modelo               Precisão (fraude)   Recall (fraude)   F1-score (fraude)
  ------------------ ------------------- ----------------- -------------------
  Random Forest                   0,9600            0,7347              0,8324
  Isolation Forest                0,2655            0,3061              0,2844

O **Random Forest** apresentou o melhor resultado nas três métricas
utilizadas para avaliar a classe minoritária.

### Matriz de confusão --- Random Forest

                  Predito normal   Predito fraude
  ------------- ---------------- ----------------
  Real normal             56.861                3
  Real fraude                 26               72

No conjunto de teste, o Random Forest identificou corretamente **72 das
98 fraudes**. Foram registradas **26 fraudes não identificadas** e **3
transações normais sinalizadas incorretamente como fraude**.

### Isolation Forest

A taxa de contaminação escolhida na validação foi `0.002`, com F1-score
de `0.2212` para a classe fraude. No teste, o método obteve precisão de
`0.2655`, recall de `0.3061` e F1-score de `0.2844`.

## Qualidade dos dados e pontos de atenção

A análise exploratória registrou:

-   284.807 linhas e 31 colunas;
-   nenhum valor ausente nas colunas verificadas;
-   1.081 linhas duplicadas identificadas.

As duplicatas foram contabilizadas, mas não removidas automaticamente
nesta versão. É necessário investigar sua origem e avaliar o impacto de
uma eventual remoção antes de alterar a base.

## Conclusão

Nesta execução, o Random Forest apresentou desempenho superior ao
Isolation Forest na identificação da classe fraude, alcançando F1-score
de **0,8324**, precisão de **0,9600** e recall de **0,7347** no conjunto
de teste.

O resultado indica um bom equilíbrio entre a proporção de alertas
corretos e a capacidade de recuperar fraudes, dentro das condições deste
experimento. Ainda assim, o modelo deixou de identificar 26 das 98
fraudes do teste. Em aplicações reais, esse tipo de erro pode ter
impacto financeiro e precisa ser avaliado em conjunto com o custo de
falsos positivos.

O Isolation Forest foi mantido como referência de comparação não
supervisionada, mas apresentou métricas inferiores nesta configuração.

## Limitações e próximos passos

-   Investigar as 1.081 linhas duplicadas e documentar a decisão de
    tratamento;
-   testar estratégias adicionais para lidar com o desbalanceamento;
-   avaliar limiares de classificação e custos de falsos positivos e
    falsos negativos;
-   realizar validação temporal, caso o objetivo seja prever transações
    futuras;
-   avaliar estabilidade e generalização em dados mais recentes;
-   monitorar mudanças nos padrões das transações antes de qualquer uso
    operacional.

## Como executar

1.  Abra o notebook `projeto_deteccao_fraudes_profissional.ipynb` no
    Google Colab ou Jupyter.
2.  Execute as células em ordem, do início ao fim.
3.  A célula de carregamento utiliza a URL definida no próprio notebook
    para obter a base `creditcard.csv`.

As métricas deste README correspondem à execução do notebook enviada
para revisão. Se o código, os dados ou a divisão forem alterados,
execute novamente o notebook e atualize os resultados documentados.

## Autoria

**Carolina** --- Projeto de estudo em Ciência de Dados e Machine
Learning.

cat >> README.md <<'EOF'

## 📊 Resultados dos modelos

### Comparação dos modelos — conjunto de teste

![Comparação dos modelos](imagens/comparacao-modelos.png)

### Matrizes de confusão — conjunto de teste

![Matrizes de confusão](imagens/matriz-confusao-modelos.png)
EOF
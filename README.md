# Autuações ambientais do IBAMA (1996 a 2026)

## O projeto

Esse é o Projeto II da disciplina Análise de Dados, na UFF, com o professor Guilherme Veloso. A proposta é fazer um dashboard interativo em Quarto e R para ver, explorar e interpretar dados. Ele precisa ter abas, cards, gráficos interativos e controles do Shiny, e ser publicado no Posit Connect Cloud.

## A base escolhida

Escolhi a base de autos de infração do IBAMA. Meu tema são as autuações ambientais contra empresas.

Quero mostrar onde elas acontecem, quando, por qual tipo de infração e quanto valem as multas. Também quero ver como a reincidência muda por região, estado e tempo desde a última autuação.

Os dados vêm do [Portal de Dados Abertos do IBAMA](https://dadosabertos.ibama.gov.br/), no arquivo de 27/11/2026. São 170.816 autuações, de 1996 a novembro de 2026. Comecei em 1996 porque é quando o número de registros salta. Autos da mesma empresa no mesmo dia contam como uma autuação só.

## Principais variáveis

Uso a data, o ano, a região, o estado, o município, o tipo de infração, o valor da multa e o tempo desde a última autuação. A empresa é identificada pelo CNPJ.

A variável resposta é a reincidência, quando a empresa é autuada de novo em até 3 anos. Calculo até 27/11/2023, porque depois disso ainda não passaram 3 anos.

## O dashboard

A aba **Sobre** apresenta o tema, a base e as variáveis.

A aba **Visão geral** tem os totais, a parcela de empresas autuadas mais de uma vez e a evolução por ano.

A aba **Panorama** tem o mapa por estado, a série por região, os tipos de infração, os municípios e o valor das multas.

A aba **Reincidência** mostra se a empresa voltou a ser autuada em até 3 anos, pelo tempo desde a última autuação, por região, por estado e por ano.

## Interatividade

Os gráficos usam ggiraph, plotly e echarts4r. Dá para passar o mouse para ver os valores, e alguns permitem zoom ou escolher um intervalo de anos.

Com o Shiny, a pessoa escolhe o período, a região e o tipo de infração. Os quadros e gráficos das três últimas abas mudam junto, e a escolha continua valendo quando se troca de aba.

## Como rodar

Com o R e o Quarto instalados, rode isto na pasta do projeto.

```
quarto serve index.qmd
```

Os pacotes são shiny, dplyr, ggplot2, ggiraph, plotly, echarts4r, sf, bslib, bsicons, knitr, stringr e RColorBrewer.

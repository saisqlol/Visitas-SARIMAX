# Relatório de Projeto: Modelo de predição de visitas utilizando o método SARIMAX

## Objetivo
Este trabalho desenvolve uma ferramenta de predição de visitas com base nos dados passados de dia e quantidade de usuários que entraram na plataforma, as variáveis utilizadas foram dia e visitas passadas.

## Resultados obtidos

O modelo obteve um RMSE de 0,47.

Comparando a outros modelos:
- ARIMA: 0,51;
- DES (Douple Exponential Smoothing): 181,70;
- ES (Exponential Smoothing): 186,53;
- Naive: 195,06

Diante dos modelos em que testei o SARIMAX foi o mais eficiente, cabe aqui notar que talvez com a adição de mais variáveis para explicar a variável dependente talvez esse RMSE possa cair mais ou aumentar.

O resumo do statsmodels também mostra que o modelo possuí resultados bons.

![Tabela de resultados statsmodels](assets/resultados%20estatisticos%20SARIMAX.jpg)

Nos resultados de teste podemos perceber que o modelo performou muito bem e podemos concluir que a taxa de erro baixa faz sentido apenas ao observar o gráfico.

![Resultado Previsões SARIMAX](assets/Resultado%20previsoes%20SARIMAX.png)

E por fim os resultados com dados novos e no horizonte das próximas 30 horas.

![Resultados de validação SARIMAX](assets/previsoes%20com%20os%20dados%20novos.png)

![Resultados no horizonte das próximas 30 horas](assets/Previsoes%20no%20horizonte%20de%2030%20horas.png)





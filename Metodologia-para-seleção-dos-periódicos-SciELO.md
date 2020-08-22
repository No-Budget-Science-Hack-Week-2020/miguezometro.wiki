# Método de Filtragem de Journals

1. Site da Scielo: https://scielo.org/pt
1. Clicar em “Periódicos”
1. Filtrar por “Ciências Biológicas”
1. Filtrar por “Periódicos ativos”
1. Realizar download da lista
1. Gerou arquivo .csv com 138 journals
1. Convertido para .xlsx 
1. Upload para Google Sheets
1. Filtrar revistas brasileiras
1. Foram obtidas 38 revistas brasileiras

# Método de extração dos artigos/links

* Inicialmente estávamos extraindo apenas as edições mais antigas, isso demonstrou alguns problemas pois algumas revistas as edições mais antigas são dos anos 70, 50. Então não faria sentido para o nosso propósito extrair. 

* Dado isso, agora estamos extraindo apenas artigos de 2010 e, caso não haja uma edição de 2010 de uma determinada revista, extraímos da edição mais antiga.

* Do total de 38 periódicos brasileiros de Ciências Biológicas do SciELO, conseguimos raspar e testar 32.

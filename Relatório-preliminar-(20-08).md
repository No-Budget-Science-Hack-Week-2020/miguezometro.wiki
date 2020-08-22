# Grupo dados pseudo abertos

* Componentes:
  * Bruna Carvalho
  * Camila Chaves
  * Cristal Villalba
  * Gabriel Lencioni Lovate
  * João Vitor F. Cavalcante
  * Thayne Kowalski
  * Thiago de Morais 


* Monitoria:
  * Tiago Lubiana


* Resumo
  * [1.0 Introdução](https://github.com/gabriellovate/miguezometro/wiki/Relat%C3%B3rio-preliminar-(20-08)#10-introdu%C3%A7%C3%A3o)
  * [2.0 Problema](https://github.com/gabriellovate/miguezometro/wiki/Relat%C3%B3rio-preliminar-(20-08)#20-problema-investigado)
  * [3.0 Objetivos](https://github.com/gabriellovate/miguezometro/wiki/Relat%C3%B3rio-preliminar-(20-08)#30-objetivos)
  * [4.0 Metodologia e Resultados preliminares](https://github.com/gabriellovate/miguezometro/wiki/Relat%C3%B3rio-preliminar-(20-08)#40-metodologia-e-dados-preliminares)

## Resumo

Este projeto teve início no evento No Budget Science, e seu objetivo principal é identificar quais revistas brasileiras possuem política de dados abertos e disponibilidade desses dados a fim de incentivar a reprodutibilidade na ciência. Boa parte dos dados abertos disponíveis em periódicos científicos é acessível por meio de URLs. Dessa forma, o primeiro ponto que a equipe resolveu explorar é a disponibilidade efetiva de links por meio de um script em Python que checa a funcionalidade de links. A etapa seguinte será avaliar as revistas brasileiras indexadas no Scielo, de acordo com as diretrizes para implementação dessas revistas na plataforma TopFactor <https://www.cos.io/our-services/top-guidelines>, gerando uma avaliação mais abrangente da qualidade dos dados disponibilizados pelas publicações brasileiras de acesso aberto. O Top factor é uma iniciativa que visa a transparência e melhoria na definição das métricas de revistas com relação a sua política de dados abertos. para que seja feita a atribuição de pontuações para as métricas estabelecidas em suas diretrizes, a instituição depende de contribuições voluntárias da comunidade científica.

## 1.0 Introdução

Breve síntese da revisão de literatura sobre reprodutibilidade, top factor e literatura de links quebrados 


## 2.0 Problema Investigado


## 3.0 Objetivos


* Confeccionar e aplicar um questionário informal para averiguar o uso e disponibilização de dados abertos pelos participantes da Hackweek
* Avaliar a política editorial de revistas brasileiras da subárea de ciências biológicas indexadas na base Scielo de acordo com as métricas do score Top factor 
* Submeter as avaliações ao banco de dados do site oficial da iniciativa Top factor
* Estabelecer um código python para extração de textos de periódicos da base Scielo 
* Testar de forma automática os links presentes nos textos da retirados da plataforma
* Identificar em artigos palavras-chaves que levam a políticas suspeitas de compartilhamento de dados e com isso criar uma extensão para navegador que identifica na PubMed artigos com potencial pseudocompartilhamento de dados 
* Fazer registro do hackathon?? Journal of brief ideas??

## 4.0 Metodologia e dados preliminares


### 4.1 Escolha das revistas a serem analisadas

 Para executar o trabalho no prazo do evento limitamos nossa investigação aos periódicos brasileiros ativos indexados na subárea de ciências biológicas. Inicialmente procedemos uma busca na plataforma que nos retornou todos os periódicos ativos da subárea. A identificação dos publicadores brasileiros se deu de forma manual, resultando em 38 periódicos.


        
### 4.2 Análise de “apodrecimento de links” em periódicos brasileiros indexados no SciELO


Uma das frentes do nosso grupo foi extrair o conteúdo de artigos publicados em 2010 por 38 diferentes periódicos brasileiros, indexados no SciELO, da categoria Ciências Biológicas. 


Nosso trabalho se dá com a utilização de códigos escritos na linguagem de programação Python, presentes [nesse repositório](https://github.com/gabriellovate/miguezometro/tree/master/scielo_scraper). O procedimento geral foi:


* O input inicial do identificador ISSN de um periódico retorna uma lista de todas as edições do periódico no SciELO, separadas por ano de publicação.
* Escolhemos publicações do ano de 2010.
* Raspamos o conteúdo completo de todos os artigos presentes na edição escolhida.
* Extraímos os links do conteúdo raspado e os testamos. 


Assim que testarmos a nossa coleção completa de links, poderemos visualizar a quantidade de links quebrados nessas publicações, ilustrando a volatilidade da informação na web, e enfatizando a importância de repositórios centralizados e o uso de ferramentas como [RobustLinks](https://robustlinks.mementoweb.org/tools/) e o [Internet Archive](https://archive.org/web/).


Nosso software, por essencialmente extrair o conteúdo de artigos, pode ser facilmente desmembrado em uma ferramenta (biblioteca Python) de uso comum para mineração de texto no SciELO, algo que ainda não existe.

### 4.3 Extensão para navegador Migué-Detector

Uma atividade complementar que nosso grupo tem desenvolvido é uma extensão ou add-on para navegador. Essa ferramenta roda em background enquanto você visita páginas de artigos do Pubmed Central (PMC), extraindo o conteúdo do artigo e detectando palavras-chave no artigo que podem indicar indisponibilidade dos dados ou dados pseudo abertos. 

Detectadas as palavras-chave, a extensão avisa, por meio da interface do próprio website, uma possível indisponibilidade:
  

![Demonstração - Migué-Detector](https://i.imgur.com/Ye0v1ag.png)

**Figura 1**: funcionalidade da extensão de navegador que detecta palavras relacionadas a dados pseudo abertos.


A ferramenta ainda está em estágio pré-alfa e a documentação ainda é escassa, algo que iremos trabalhar ainda dentro da hack week. Como objetivo futuro, temos em mente expandir o vocabulário da ferramenta, detectar possíveis justificações para a indisponibilidade (Como restrições éticas), expandir para que funcione em outros sites, e também detectar aspectos positivos, como disponibilização de dados/código em repositórios externos (Zenodo, Github, Dryad, Figshare).
[Código para a extensão](https://github.com/jvfe/migue-detector/tree/master)


### 4.4 Identificação de palavras e frases relacionadas a dados abertos e escore Top Factor para periódicos brasileiros


Outro ponto interessante que o grupo abordou foi identificar quais palavras ou frases os periódicos brasileiros utilizam nas suas instruções ao autor para falar sobre ciência aberta. Os dados foram coletados a partir de revistas brasileiras vinculadas ou não a alguma sociedade específica. Essas palavras nos ajudam a definir se aquela revista incentiva o uso de dados abertos e o compartilhamento dos dados obtidos para o artigo em questão. A busca dessas palavras foi baseada nos 8 tópicos principais levantados pelo Top Factor para avaliar e promover uso transparente de dados: adequação das citações do artigo, transparência de métodos, transparência dos dados, transparência no delineamento experimental do estudo, registro prévio do estudo, registro prévio dos métodos, reprodutibilidade dos dados e encorajamento para compartilhar os dados. Com base nesses tópicos e nas políticas de submissão de artigos e guias para os autores, levantamos as seguintes palavras, que podem ser acrescentadas posteriormente na nossa extensão para navegador previamente citada:
 
  
![Wordcloud-dados abertos](https://i.imgur.com/7VLzuQM.png)

**Figura 2**: Nuvem de palavras relacionadas a dados abertos nos periódicos brasileiros indexados no Scielo.


Algumas frases foram destacadas:

* Data are an important product of research and must be preserved for decades;
* Data have be archived in public data repositories such as the SinBiota, Dryad Digital Repository - Dryad, TreeBASE Web, GenBank, Figshare, Sistema de Informação sobre a Biodiversidade Brasileira/SiBBr or another repository selected by the author, that provides comparable access and guaranteed preservation;
* Material and Methods should be described with sufficient details to allow others to replicate and build on published results.;
* Data, computer code, and protocols associated with the publication available to readers. Please disclose at the submission stage any restrictions on the availability of materials or information in the cover letter;
* Recommendations for the Conduct, Reporting, Editing and Publication of Scholarly Work in Medical Journals;
* Please note that preprints can be shared anywhere at any time, in line with Elsevier's sharing policy;
* Clinical trials registry;
* Find out how you can share your research;
* The material and methods used must be carefully described to allow the study repetition and to determine if the results were possible and correct;
* The comparisons of interest, a justification of that test, the alpha level for all tests, whether the tests were over two-tailes, and the actual p-value for each test;
* Clearly labeled measure of variability (such as the standard deviation or range
* Data linking;
* Made your research data available in a data repository;
* Database linking page;
* Supported data repositories;
* To foster transparency, we encourage you to state the availability of your data in your submission;
* Report all measurements in Système International, SI;
* Other data will be linked to the article and will be fully accessible;
* Protocols for new methods should be included, but well-established protocols may simply be referenced;
* We encourage authors to submit, as separate files, detailed protocols for newer or less well-established methods;

A maioria das revistas não descreve e não menciona aspectos para tornar dados abertos, ou para registrar previamente a metodologia e protocolos empregados, mas algumas revistas (5/38) fornecem links para algumas páginas / repositórios, tais como:
* Dryad
* Figshare
* Declaration of Helsinki
* ARRIVE guidelines
* EU Directive 2010/63/EU for animal experiments
* clinicaltrials.gov
* NIH uniform requirements
* Sense About Science
* National research council's guide
* REBEC platform
* ABNT (NBR-6023/2002) 
*  Resolution 196/96
* Committee on Publication Ethics, COPE


Um resumo do Top  Factor score das 38 revistas selecionadas pode ser observado no gráfico a seguir:

![Escore Top Factor](https://i.imgur.com/i1LRQ2R.png)

**Figura 3**: Escore do Top Factor gerado para as 38 revistas brasileiras indexadas no Scielo.

### 4.5 Questionário sobre conhecimento e aplicação de dados abertos

Uma outra frente do nosso projeto foi a elaboração de um questionário visando conseguir informações sobre o conhecimento e aplicação de dados livres por pesquisadores brasileiros. Ele foi feito através da plataforma google forms e conta com 7 perguntas curtas e objetivas que abrangem tópicos como informação, utilização e disponibilidade de dados, área do conhecimento em que o pesquisador está inserido e posição no grupo de pesquisa.

A ideia inicial foi espalhar o questionário de um jeito mais informal a princípio, como uma enquete, para conseguir uma visão geral da questão. Se conseguirmos resultados interessantes com esse piloto poderíamos então refina-lo e correr atrás de autorização de comitê de ética para transformá-lo em algo mais sério e passível de ser publicado.
# Revisão bibliográfica e materiais interessantes

## Materiais diversos

[Apodrecimento de links - Wikipédia](https://pt.wikipedia.org/wiki/Apodrecimento_de_links)

[Hiberlink](http://hiberlink.org/)

[What Counts as Scientific Data? A Relational Framework](https://ore.exeter.ac.uk/repository/bitstream/handle/10871/17586/PSA%202014.pdf;jsessionid=16AF62297FB7FCB3251892D38696DA08?sequence=2)

[20 Years of Persistent Identifiers – Which Systems are Here to Stay?](https://datascience.codata.org/articles/10.5334/dsj-2017-009/)

## Artigos

### Ferramentas

[Layout-aware text extraction from full-text PDF of scientific articles](https://scfbm.biomedcentral.com/articles/10.1186/1751-0473-7-7)

### Apodrecimento de links 

#### [Use it or lose it: citations predict the continued online availability of published bioinformatics resources](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5397159/)

Pega voltado para bioinformática, mas faz um trabalho legal de compilar as referências da área. Vale ver pelo menos na diagonal.

Interessante ler a parte que está no material suplementar que descreve a metodologia super detalhada do procedimento de análise dos links. A parte de links que são realocados (ex. Uma ferramenta que muda de um domínio/servidor para outro). Seria legal se a gente apurasse essas informações que eles coletaram: A URL encontrada pelo pipeline foi vincula a:

1) Um recurso de análise de dados científicos? 
2) Um repositório de dados? 
3) Outro 
4) Não há URL no texto

#### [Scholarly Context Not Found: One in Five Articles Suffers from Reference Rot](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0115253)

Bem interessante, faz uma introdução mais elaborada que o primeiro.  O artigo foi até base de um comentário na Nature, que é mais rápido de ler: The trouble with reference rot


Gostei da escolha do delineamento dos anos para analisar os artigos: 1997 a 2012, 1997 porque o primeiro arquivo do internet archive foi de 1996, e 2012 para ter um “tempo de apodrecimento de links” como cutoff.


#### [Challenges and recommendations to improve the installability and archival stability of omics computational tools](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6605654/)

Mais de “nicho” para biologia computacional. O bom é que tem autores brasileiros no meio aí, então talvez desse para fazer um contato. Todo o pipeline que eles utilizam para esse trabalho está neste github. Gostei muito das dicas do Box 1 de como manter as ferramentas. Os autores estabeleceram palavras-chave que poderiam estar pŕoximas dos links, como por exemplo "here," "pipeline," "code," "software," "available," "publicly," "tool," "method," "algorithm," "download," "application," "apply," "package," and "library" com aproximadamente 75 caracteres de distância.

### Dados pseudo abertos

#### [Chasing down the data you need](https://www.sciencemag.org/careers/2014/04/chasing-down-data-you-need)

Estudo de caso de realmente mandar emails para quem disponibiliza os dados “upon request”. 

* O que ocorre quando o pesquisador que diz que “data are available upon reasonable request” morre? Esse dado científico, que comprova sua publicação, é perdido. Este texto mostra um destes casos.
* A importância de usar repositórios centralizados de disponibilização de dados, o texto ilustra alguns, aqui vai alguns que eu conheço:
   * [Dryad](http://datadryad.org)
   * [Zenodo](https://zenodo.org/)
   * [OSF](https://osf.io/)
   * [Figshare (Para imagens)](https://figshare.com/)
   * [OpenNeuro](https://openneuro.org/)
* Quando solicitando acesso aos dados publicados, busque descrever suas intenções, isto é importante para casos onde o dado pode ser, do ponto de vista do pesquisador, usado inapropriadamente.
* Se autores disponibilizam livremente os dados após solicitação, sugira-os disponibilizar o dado livremente.
* Autores que compartilham dados devem ser considerados co-autores do trabalho que o solicitador está realizando?
* Adição de incentivos, como co-autoria, menções nos agradecimentos e uma possível forma de citar dados diretamente podem auxiliar na iniciativa de abrir os dados.


#### [The Availability of Research Data Declines Rapidly with Article Age](https://www.cell.com/current-biology/fulltext/S0960-9822(13)01400-0)

O artigo discute como dados científicos se tornam significativamente mais inacessíveis de acordo com a idade de publicação.

* “Available upon request” mata a chance de um dataset estar disponível a longo prazo: Emails mudam, tecnologia muda, pesquisadores perdem acesso a repositórios institucionais.
* De 516 artigos com dados, 121 possuíam dados que estavam totalmente indisponíveis. 
* “Responses included authors being sure that the data were lost (e.g., on a stolen computer) or thinking that they might be stored in some distant location (e.g., their parent’s attic) to authors having some degree of certainty that the data are on a Zip or floppy disk in their possession but no longer having the appropriate hardware to access it.” - Importância do uso de repositórios centralizados
* Policies mandating data archiving at publication are clearly needed

#### [Data publication consensus and controversies](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4097345/)

O artigo discute o conceito/paradigma de publicação de dados. O conceito expande além da prática de compartilhamento de dados. Publicar dados reforça iniciativas de reprodutibilidade e reuso de dados, possibilitando a validação de análises ou dinamicidade no processo científico. Ainda que seja trabalhoso e às vezes custoso publicar dados, o trabalho e custo é sempre menor que o custo de gerar o dado novamente.
Um dado publicado deve ter algumas propriedades, segundo a revisão:
* Disponível
* Documentado
* Citável
Além de ter as propriedades anteriormente descritas, existe discussão em relação à necessidade de uma quarta propriedade.
* Validado
A disponibilização de dados mediante solicitação mina o critério de disponibilidade de dados publicados, uma vez que adiciona uma barreira subjetiva ao processo de obtenção de um dado previamente gerado.
Os dados devem ser depositados em um repositório confiável, algumas organizações oferecem certificações para tal:
* https://www.crl.edu/
* datasealofapproval.org
* http://www.trusteddigitalrepository.eu
* https://www.din.de/en
* https://www.worlddatasystem.org/
Repositórios administrados por governos ou grandes universidades são provavelmente considerados confiáveis (embora os efeitos da paralisação do governo dos EUA em 2013 no banco de dados de artigos biomédicos PubMed seja um episódio importante para se ter em mente).
O review categoriza ainda as diferentes formas de publicar dados:
* Dados publicados em suplementos de artigo (material suplementar)
* Dados como assunto de um artigo, ou seja dados são publicados como um artigo que descreve os dados publicados.
* Conjunto de dados documentado de forma independente, que também pode ser descrito por um artigo de de dados ou apoiar qualquer número de artigos tradicionais.


#### [Researcher Perspectives on Publication and Peer Review of Data](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0117619)

Artigo elabora uma pesquisa com cientistas, analisando a percepção geral deles quanto ao impacto e os benefícios de data sharing

* Ironicamente, os dados do paper não estão mais disponíveis, link está quebrado: https://dash.ucop.edu/stash/dataset/doi:10.5060/D8RP4V 
   * O código utilizado para análise dos dados não me foi claramente achável, porém ainda está disponível https://zenodo.org/record/13121 (Felizmente foi compartilhado pelo zenodo). Porém sem os dados originais, não serve de muita coisa.
* O dado seria relevante pro trabalho que estamos realizando no questionário, pois o artigo discute basicamente a mesma ideia.
* Pesquisadores não esperam peer-review dos dados, mas é algo que daria mais confiança ao trabalho.
* Peer-review de dados deve acompanhar análise da documentação do dado: Um dado não documentado apropriadamente é menos confiável.
* Porque pesquisadores que apoiam dados abertos não abrem eles mesmos os dados de suas pesquisas?
   * Principalmente: Preparar e documentar dados para disponibilizá-los dá muito trabalho e leva bastante tempo. 
   * Medo de uso inapropiado (Ausência de expertise na utilização).
   * Preocupações éticas e legais sobre a abertura
   * Expectativa de eles mesmos escreverem mais artigos com o dado.
   * Medo do dado ser usado sem dar os devidos créditos.
* Artigos de dados e peer-review de dados (Data papers). O que exatamente significa publicar um artigo de dados? Qual a importância deles?
   * Podcast curto (15 min) sobre o assunto: https://www.deviante.com.br/podcasts/spin/spin-de-noticias-935/
   * Em um artigo de dados, pesquisadores esperam que sejam analisadas a documentação, que o dado seja livre e que possuam identificadores próprios.
* Poucos pesquisadores fazem questão de serem co-autores de papers que utilizam seu dado: A maioria pede apenas citação ou menção nos agradecimentos.

#### [The citation advantage of linking publications to research data](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0230416)

O artigo analisa “Data availability statements”, mostrando como a utilização de links para repositórios externos de dados - Em oposição a disponibilização “upon request” e em materiais suplementares - Impacta positivamente métricas do artigo, como citações.

* Disponibilização de dados se dividem em 3 grandes categorias:
   * Available upon request
   * Disponível na informação suplementar
   * Disponível em um repositório externo - Preferível e com o melhor impacto positivo
* Quão disponível está a informação sobre disponibilidade de dados? Em alguns casos, é fácil adquirir essa informação dos artigos (em xml), no caso da PLoS, em outros, como a BMC, requer uma análise mais complexa.
* Regressão para observar como a ligação a repositórios externos impacta positivamente a citação de um trabalho.
* Disponibilização de dados de acordo com a categoria 3 ainda é pouco incentivada (Grandes editores OA, PLoS e BMC, ainda não incentivam ativamente).


#### [Ten Simple Rules for the Care and Feeding of Scientific Data](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003542)

Fala brevemente sobre o que são metadados, comenta que dependendo do estudo é muito difícil separar o trabalho em si do código ou das análises, e que deve se dar a devida importância aos dois. O artigo fornece um passo-a-passo para que os cientistas possam ter seu trabalho reconhecidamente aberto e com reprodutibilidade/visibilidade garantida. Ao final, eles disponibilizam sites de repositório de dados, diretórios de busca de dados abertos (muito interessante), repositórios como Git, GitHub e BitBucket, e sites de licenciamento e políticas de privacidade.

#### [Promoting an open research culture](https://science.sciencemag.org/content/348/6242/1422)

Artigo inicial do TOP factor, eles descrevem brevemente os fundamentos para uma ciência mais aberta, transparente e reprodutível.
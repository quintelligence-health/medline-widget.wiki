The [MIDAS Project](http://www.midasproject.eu/) proposed the development of a Public Health platform to integrate proprietary health data with open data from news, social media and MEDLINE. This decision-support platform enables a dynamic dashboard that the user can populate with the most appropriate widgets, having side-by-side data representation of many kinds. In this widget (released OSS in this repository) the user can explore the MEDLINE dataset according to its own search keywords and its own exploration over subsets of that search.

The custom widget is composed of: 
1.	a search box where any keywords can be used
2.	an ordered list of MEDLINE abstracts (appearing after search) linked to the corresponding abstracts in the PubMed portal
3.	a wordcloud (appearing after search) with the clusters of topics related to the search with a red pointer (searchpoint) that when moved over the wordcloud alters the order of the search results 

To use this widget the user must do as follows:

- Chose the MELINE Widget from the Widget drop down menu

![Screenshot of the MEDLINE widget](https://github.com/joaopitacosta/images/blob/master/medlinew1.png)

- Type your search keywords in the search box 
- Move the red pointer over the keywords in the wordcloud that are most related to your interests

![Screenshot of the MEDLINE widget](https://github.com/joaopitacosta/images/blob/master/medlinew2.png)

- Click on the title of the articles that you are interested in and you will be redirected to the appropriate article page in PubMed 

![Screenshot of the MEDLINE widget](https://github.com/joaopitacosta/images/blob/master/medlinew3.png)

This widget is using the [Lucene Query Syntax](http://www.lucenetutorial.com/lucene-query-syntax.html) through the [elasticSearch API](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-uri-request.html), allowing for powerful queries when searching for the topic of interest, including a range of operators. Examples of these are:

`MeshHeadingList.desc:"public health" `

to sample all the articles that include the MeSH heading descriptor ["public health"](https://www.ncbi.nlm.nih.gov/mesh/68011634)

`"public+health" AND NOT disease `

to sample all the articles with the key phrase "public+health" not including the key word "disease".

For more information on this service please contact joao.pitacosta@quintelligence.com.

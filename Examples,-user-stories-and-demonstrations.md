The portal SearchPoint exhibits the clustered keywords of a query on the MEDLINE/PubMed open dataset, after searching for a keyword. This interactive visual tool helps to surface information we are looking for, avoiding the standard answer that is biased by definition. SearchPoint can be used in any language with any document set (public or private) that can be indexed, analyzed and visualized with this approach.

![MEDLINE widget](https://github.com/joaopitacosta/images/raw/master/medlinew2.png)

- designed to improve the search engine experience; the user provides further information to the search by interacting with - the system by dragging a pointer over word clouds
- these word clouds are produced by cosine similarity to an "average" centred on the topics in each abstract of the set of selected papers, clustered using the k-means algorithm
- it can be used with any document set (public or private) that can be indexed, analyzed and visualized with this approach. 

I believe that all the previously proposed solutions (apart from those that require specific implementations) result in the comments being included in the output HTML, even if they are not displayed.

If you want a comment that is strictly for yourself (readers of the converted document should not be able to see it, even with "view source") you could (ab)use the link labels (for use with reference style links) that are available in the core Markdown specification:

http://daringfireball.net/projects/markdown/syntax#link

That is:

[comment]: <> ([![MEDLINE widget demo](https://img.youtube.com/vi/wwKBPjxQwOY/0.jpg)](https://www.youtube.com/watch?v=wwKBPjxQwOY))

The core system was developed by the AI Lab at the IJS and refocused by Quintelligence within the MIDAS project to analyze the MEDLINE dataset. It can be implemented in premises to work with proprietary data. It is currently available as Open Source under the BSD license.
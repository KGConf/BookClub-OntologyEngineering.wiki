## Questions

Matthias Sesboüé

* Can you give an example of how to proceed when we want to reuse only a sub-part of an ontology (or of a module of an ontology). Should we manually extract the part of interest or recreate our own definitions?
* Section 2.4 in the model-centric perspectives, I am not sure I understand the second bullet (at the top of page 22). What do you mean by "passive" and "active" structures?
* Section 2.7, language selection, can you give some examples of different languages and their specificities? 

Ann Clark
* Section 2.1, how familiar should an ontologist be with the ISO standards related to terminology, such as ISO 704:2009, and ISO 10241-1:2011?
* Section 2.2, Modeling and Levels of Abstraction, the four layers proposed for a financial application, have either of the authors mapped these to the framework shown in figure 2.1? 

Audrey Maldonado
* Section 2.3, You mention here that it is recommended to re-use standardized, well-tested, and available ontologies whenever possible. This prompted me to look for a way to find existing ontologies. Is there a robust search tool or directory to find examples of well-tested ontologies that already exist? 

Larry Swanson
* Near the end of the first paragraph on page 19 you use the word "actors" in a way that's not entirely clear to me. Can you elaborate? The full sentence reads "Information elements should be represented as actors in those use cases."

## Meeting Minutes

An oncologist should be aware of the existence of ISO standards related to terminology, such as ISO 704:2009, and ISO 10241-1:2011. The real challenge for an ontology engineering project is to get people, stakeholders, to agree on HOW to define and build descriptions. You can refer to those standards to solve any contentious. Whatever you chose to go with, what is very important is that people have the same way of defining things. 

It is indeed recommended to re-use standardized, well-tested, and available ontologies whenever possible. Fortunately and, unfortunately as well, places to search and find ontologies are more and more everywhere. Some are focusing on metadata, others on a specific domain description, and others on actual instances. The main issue is to assess the quality of an ontology before using it. There is no standard way to assess the quality of an ontology. This quality check is made using rules of thumbs such as:

* Looking at the author's or organization's reputation
* checking for logical consistencies
* running some self-defined hygiene tests

Here are some websites where you can search for ontologies:

* [What is your favourite search engine to find ontologies?](https://www.researchgate.net/post/What_is_your_favorite_search_engine_to_find_ontologies) Research Gate thread
* [Protege Ontology Library](https://protegewiki.stanford.edu/wiki/Protege_Ontology_Library)
* [schemapedia.com](https://schemapedia.com/)
* [Linked Open Data Cloud](https://www.lod-cloud.net/#)
* [Linked Open Vocabularies](https://lov.linkeddata.es/dataset/lov)

Here are some tools you can use to check to quality of ontologies:

* [OOPS! OntOlogy Pitfall Scanner!](http://oops.linkeddata.es/)
* [Chimæra software](http://www.ksl.stanford.edu/software/chimaera/)
* [OntoDebug Protégé plugin](http://isbi.aau.at/ontodebug/plugin)
* [EDM council GitHub](https://github.com/edmcouncil):
  * [rdf-toolkit](https://github.com/edmcouncil/rdf-toolkit)
  * [ontology-publisher](https://github.com/edmcouncil/ontology-publisher)
  * And I think there should a research paper coming soon

Some languages to define ontologies:

* [Common Logic](https://en.wikipedia.org/wiki/Common_Logic) is an ISO standard and first-order logic-based language
* [OWL2](https://www.w3.org/TR/2012/REC-owl2-overview-20121211/) is a W3C standard and description logic-based language

Some links about ontology modelling patterns:

* [Semantic Web Best Practices and Deployment Working Group](https://www.w3.org/2001/sw/BestPractices/)
* [Ontology Design Patterns wiki](http://ontologydesignpatterns.org/wiki/Main_Page)
* [Defining N-ary Relations on the Semantic Web W3C working group note](https://www.w3.org/TR/swbp-n-aryRelations/)

About transforming relational data to RDF:

* Logical Models to Ontologies is doable but Physical (Relational) Models to Ontologies is not doable.
Physical (Relational) Models are what the schema is derived from. So this means schema to Ontology is not doable.

Some other links:

* [Distributed Ontology, Model, and Specification Language](https://www.omg.org/spec/DOL/)
* [MOF to RDF Mapping](https://www.omg.org/spec/MOF2RDF/)
* [A Categorical Approach to Ontology Alignment (research paper)](http://ceur-ws.org/Vol-1317/om2014_Tpaper1.pdf)
* [The Semantic Data Dictionary - An Approach for Describing and Annotating Data (research paper)](https://pubmed.ncbi.nlm.nih.gov/33103120/)
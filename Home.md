DELPHIN-RDF is a plugin for [pydelphin](https://github.com/delph-in/pydelphin/) for representing textual based semantics as RDF graphs. Here we discuss how DELPH-IN formats can be represented in RDF.  This can be seem as a continuation of some discussion started [here](http://moin.delph-in.net/WeSearch/Rdf) and it creates the graphs which we use in making queries with [WQL](https://github.com/own-pt/wql).

The [pydelphin](https://pypi.org/project/PyDelphin/) and [rdflib](https://pypi.org/project/rdflib/) libraries are required.

# Background
## Minimal Recursion Semantics
**Minimal Recursion Semantics (MRS)** is a framework for computational semantics. It has a flat compositional structure that allows underspecifiability and has computational tractability, also being easy to link elements of the semantic representation with the grammatical information. For more details about it, check the paper [Minimal Recursion Semantics: An Introduction](https://www.researchgate.net/profile/Carl_Pollard/publication/225570828_Minimal_Recursion_Semantics_An_Introduction/links/0c960523695509c4cf000000/Minimal-Recursion-Semantics-An-Introduction.pdf) and the [MRS reference](https://www.researchgate.net/profile/Carl_Pollard/publication/225570828_Minimal_Recursion_Semantics_An_Introduction/links/0c960523695509c4cf000000/Minimal-Recursion-Semantics-An-Introduction.pdf).

## Resource Description Framework
**Resource Description Framework (RDF)** is a framework for representing information using graphs and it is intended to represent information on the Web that needs to be processed. The World Wide Web Consortium (W3C) has a [primer](https://www.w3.org/TR/rdf11-primer/) which provide the basic knowledge required to effectively use RDF to the reader.

When using RDF data, we don't make assumptions about the resources represented. 

The way we represent semantic characteristic about resources in RDF is by defining vocabularies, which are written in **Resource Description Framework Language (RDFS)**, which is described [here](https://www.w3.org/TR/rdf-schema/)

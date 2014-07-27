The [learn](http://www.neo4j.org/learn) section of the Neo4j website [links](http://graphdatabases.com/) to a free download of _Graph Databases_ (an O'Reilly book). ISBN #9781449356262. The book is authored by three individuals involved with Neo4j, so it is to be expected that the book includes many references to their product. Nonetheless the book was helpful to the ProxStor project by:

* Providing a framework for organizing the graph database space
* Evangelizing graph databases (including explaining why relational databases don't scale in the same space)
* Introducing several examples of how a property graph models real-world needs, including modifications
* Providing some background on NOSQL, including explaining Document stores, Key-Value stores, and Column Family.

This wiki page is meant to collect my notes now that I've completed the book.

### Ch 1 - Introduction

* (terms) _vertices_ and _edges_, or _nodes_ and _relationships_ (p. 1)
* the _property graph_ is the most popular variant of the graph model (p. 4)
* _property graph_ properties include:
  * contains nodes and relationships
  * nodes contain properties
  * relationships are named, directed, always have a start and end node
  * relationships contain properties
* _graph databases_
  * used primarily for transactional online graph persistence
  * typically accessed in real-time
  * equivalent of OLTP
* _graph compute engines_
  * used for offline graph analytics (batch style)
  * equivalent of OLAP

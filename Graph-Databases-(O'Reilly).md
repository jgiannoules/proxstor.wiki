The [learn](http://www.neo4j.org/learn) section of the Neo4j website [links](http://graphdatabases.com/) to a free download of _Graph Databases_ (an O'Reilly book). ISBN #9781449356262. The book is authored by three individuals involved with Neo4j, so it is to be expected that the book includes many references to their product. Nonetheless the book was helpful to the ProxStor project by:

* Providing a framework for organizing the graph database space
* Evangelizing graph databases (including explaining why relational databases don't scale in the same space)
* Introducing several examples of how a property graph models real-world needs, including modifications
* Providing some background on NOSQL, including explaining Document stores, Key-Value stores, and Column Family.

This wiki page is meant to collect my notes now that I've completed the book.

### Ch 1 - Introduction

* (terms) _vertices_ and _edges_, or _nodes_ and _relationships_
* the _property graph_ is the most popular variant of the graph model
* _property graph_ properties include:
  * contains nodes and relationships 
  * nodes contain properties
  * relationships are named, directed, always have a start and end node
  * relationships contain properties
* _graph databases_
  * used primarily for transactional online graph persistence
  * typically accessed in real-time
  * equivalent of OLTP
  * full name _graph database management system_
  * CRUD (Create, Read, Update, Delete)
  * watch out for
    * underlying storage
      * _native graph storage_? - optimized for storing graphs; not on top of a relational database
    * processing engine
      * _index-free adjacency_? - connected nodes physically "point" to each other
      * _native graph processing_ - term coined in text to indicate a graph db which uses index-free adjacency
  * classic trades-offs apply. _native *_ variants are not necessarily superior.
* _graph compute engines_
  * used for offline graph analytics (batch style)
  * equivalent of OLAP
* from Figure 1-3
  * both Neo4j and OrientDB are in the Native Graph Storage/Native Graph Processing quadrant
  * additional offerings listed are *dex, Affinity 
* 'Power of Graph Databases'
  * Performance
    * claim: query execution time is proportional to the size of the part of the graph traversed, not the overall graph size
  * Flexibility
    * claim: no need to exhaustively model the domain in detail owing to the graph model flexibility
  * Agility
    * claim: developing with a graph database aligns well with Agile and TDD

### Ch 2 - Options for Storing Connected Data

* relational databases deal poorly with relationships
  * cannot disambiguate the semantics of a relationship
  * cannot easily quality weight, quality of relationship
* negatives of using relational database
  * large table joins
  * sparsely populated rows
  * null-checking logic
  * business needs change means painful scheme change
  * reciprocal queries tough
    * "which customers bought this product?"
    * "which customers bought this product who also bought that product?"
* "We work against the grain whenever we try to model and query connectedness in a relational database." (p 14)
* book shows examples of trying to model relationships with an aggregate store (key-value, document, column) and why it would be a poor idea (see pages 14-18)
  * no consistency of connected data
  * assume relationships are reflexive, which is not always true
* a graph database stores connected data as connected data, so connected in domain actually mean connections in data
* relationships in graph result in paths, querying a graph becomes graph traversal
* "geospatial coordinates are best modeled as graphs" (p. 22)
  * build an R-Tree inside the graph db?

### Ch 3 - Data Modeling with Graphs

This chapter addresses the question, "how do we model the real world in graph terms?".

[Cypher](http://www.neo4j.org/learn/cypher) is the description and query language used by Neo4j. The language appears to be still evolving, however the learning resources on the Neo4j website look quite excellent. The text from this point will be using Cypher quite a bit, but in the spirit of not locking ProxStor into a single graph database solution I only learned enough Cypher to follow the book examples. Any actual use of Neo4j at this point is planned to be behind [Blueprints](https://github.com/tinkerpop/blueprints/wiki). I will attempt to preserve 'hooks' into the various workflows for execution of underlying database-specific operations. If it becomes necessary to do so I will have to revisit Cypher.

There exists no standard for graph query languages.

In the relational data management technique first we develop a logical model of a domain, then we turn it into a physical model. The text claims this creates a dissonance between the conceptualization of the world and what is actually represented in the database. Graph databases this gap is reduced.

#### Nuggets:
* Graph databases are "whiteboard friendly"
* Graph models and graph queries are "two sides of the same coin"
* We tend to describe graphs using _specification by example_

In graph modeling you should identify the primary concerns to ensure underlying data model efficiently addresses these concerns.

Steps in a relational model are outlined. Skipped here.

#### Steps in graph modeling:
* describe and agree upon the domain
  * text suggests whiteboard
* now, instead of transforming into tables, enrich the domain model
  * for each entity capture properties and connections to neighbors
  * remember, the goal is to create an accurate representation of the "_salient aspects of the domain relevant to what we are trying to achieve in that domain_"
    * remember that context is important - we do not want to model everything (a "context-free window onto reality")
 * checking the correctness of the domain model _is_ checking the correctness of the graph model
   * does each node have appropriate properties?
   * is every node in the correct semantic context?
   * create named, directed, attributed relationships between nodes
 * no tables, no normalization, no denormalization

#### Testing the Model
* graphs are good at supporting continuously evolving structures, but mistakes can be made in the initial design
* try reading the graph. does it read well?
* consider queries to be run. adopt a _design for query_ mindset

#### Cross-Domain Models
* joining domains together without damage to the individual domains
  * and reduces instances of duplicated data
* try modeling different domains with different linestyles (___, _ _ _, ...)
  * book example combined literary domain, theatrical domain, geospatial domain

#### Labeling Nodes
* at the time of the writing Neo4j didn't support node labels as first class members of the data model
  * typical work-around was to use a `type` or `label` property to the node
* should be enhanced in a forthcoming release of Neo4j, but I am planning to use Blueprints

#### Common Modeling Pitfalls
* "expressivity in and of itself is no guarantee that a particular graph is fit for purpose"
* beware lax use of English
  * don't focus on the verb at the expense of the noun

#### Evolving the Domain
* can't avoid migrations, but in a graph database they are often easier than in a relational database
* adding _new_ kids of relationships is safe
* changing properties (not just the values) and/or changing graph with _existing_ relationship type might be safe (might not be)
  * need representative set of queries as test

#### Avoiding Anti-Patterns
* don't use relationships to encode entities
* do use relationships to express semantics of how entities are related
* don't combine data elements in an attempt to optimize queries. stay true to the domain.
* learn to trust that the graph database will efficiently execute queries

### Ch 4 - Building a Graph Database Application
Development can easily be done in an incremental/iterative manner including test-driven

#### Data Modeling
This section describes how the graph data model can be implemented in iterative and incremental software development.

* Describe the Model in Terms of the Application's Needs
  * the entities and relationships come from the _questions_ asked of the data
  * Agile user stories
* Nodes for Things; Relationships to Build Structure
  * nodes represent entities (things)
  * relationships
    * express connections between entities
    * create context
  * if a bidirectional relationships the queries should ignore direction
  * use node properties for 
    * entity attributes
    * metadata such as timestamps, version information
  * use relationship properties for
    * strength, weight, quality of relationship
    * metadata such as timestamps, version information
 * modeling what should be a node as a relationship is possible, but it is a bad idea
   * how can more than just two nodes share in that data?
* Fine-Grained vs. Generic Relationships
  * Q: DELIVERY_ADDRESS and HOME_ADDRESS, or ADDRESS{type:'delivery'} and ADDRESS{type:'home'}?
  * A: use the relationship type, not a property value
    * properties may reside separately on disk
    * relationship type facilitates rapid pruning of graph
* Model Nodes as Facts
  * "when two or more domains interact for a period of time, a fact emerges"
    * this should become a separate node connected to entities involved in the fact
    * think of this as the product of the action
    * use timestamps to track start and end times (if needed)
* Represent Complex Value Types as Nodes
  * i.e. more than one field or property
* Modeling Time
  * can use timeline trees or linked lists
  * timeline tree helps answer question of what events happened over a specific period of time
  * linked lists maintain temporal relationships to events which precede/follow
    * use PREV, NEXT
    * allow fast traversal of time ordered events
* Iterative and Incremental Development
  * develop data model incrementally, feature by feature, user story by user story, ensuring identification of relationships needed to query the graph for the application being developed
  * this should look different than if the data model was drawn up as a first step
  * the incremental approach should be more correct

#### Application Architecture
Several decisions need be made when planning a graph database solution. Won't elaborate too much here, but this will become more relevant when ProxStor moves from running entirely locally on my development system into a more real world deployment on a dedicated server or into a cloud platform.

* Embedded vs. Server
  * access the database through a client library, or run in a embedded mode as the server?
* Clustering
  * replication
  * buffered writes
  * global clusters (e.g. on AWS) 
* Load Balancing
  * separating write and read traffic
  * cache sharding
  * "read your own writes"

#### Testing
* Test-Driven Data Model Development
  * unit tests based on small representative example graphs drawn from domain
  * as corner cases/anomalies are discovered write a test to reproduce the condition
  * a test should cover only one aspect of the domain
  * consider in-memory versions of the database for the testing
    * e.g. Neo4j's `ImpermanentGraphDatabase`
* Performance Testing
  * Query performance tests
    * these are not the same as application performance tests
    * create suite of performance tests along with unit tests
    * run these frequently and _record_ the results to track changes in performance
    * consider tweaking heap size, query itself, version of the graph database itself
    * run these tests in-process on a single thread
      * don't simulate multiple clients yet
      * get one client performing well first
    * run each query multiple times picking at random the starting node
      * force cold cache effects
  * Application performance tests
    * objective is to test full application performance under representative production use scenarios
    * should be done as part of everyday development along with feature development
    * if necessary create a "walking skeleton" to allow test clients to exercise system
    * criteria should be expressed in percentages instead of averages
      * don't assume an even distribution of response times
      * e.g. 98% of requests < 200mS
    * keep records of performance over time for historical analysis
  * Testing with representative data
    * spend time creating a dataset builder
      * include minimums, maximums, average number of relationships per node
      * cover all relationship types
      * cover property values ranges
    * dataset size should exceed the object cache size
      * force access from disk
    * See [Neode](https://github.com/iansrobinson/neode), "A declarative fluent interface for building sample Neo4j datasets"
 
#### Capacity Planning
This chapter covers planning for production deployment of your graph database application. The better up-front work done to collect data on the expected size of the graph, performance of queries, user load, user behavior the better the hardware capacity will be.

Optimization choices:
* Cost
  * optimize for cost by installing the bare minimum hardware to run
* Performance
  * the disk drives are the slowest portion of a graph database
  * performance expressed as portion of data in object cache and filesystem cache:
```
(% graph in object cache x 5000) * (% graph in filesystem cache x 500) * 20 (if SSDs)
```
  * optimization options
    * increase object cache size
    * increase amount of database in filesystem cache
    * move to SSDs or enterprise flash
  * note that graph objects in object cache can be up to 10x their on-disk size
  * note that most modern JVMs don't cope with heaps greater than 8GiB
  * sometimes a smaller heap performs better by mitigating disruptive garbage collection
* Redundancy
  * determine how many instances of the cluster can be lost while keeping the application running
  * a business decision which will drive the technical implementation
* Load
  * load planning called the trickiest part of capacity planning
  * rule of thumb:
```
# concurrent reqs = (1000/avg req time (in mS)) * # of cores per machine * # of machines
```
  
### Ch 5 - Graphs in the Real World
This chapter attempts to identify why organizations would choose a graph database over another NoSQL store or a relational database.

#### Why Organizations Choose Graph Databases
* "Minutes to milliseconds" performance
* Drastically accelerated development cycles
* Extreme business responsiveness
* Enterprise ready

#### Common Use Cases
* Social
  * natural fit for relationship-centric graph database
* Recommendations  
* Geo
  * see [Neo4j Spatial](http://www.neo4j.org/develop/spatial) open source library
* Master Data Management
  * master data is data concerning users, customers, products, suppliers, departments, geographies, sites, cost centers, and business units
* Network and Data Center Management
* Authorization and Access Control

#### Real-World Examples
* Talent.net (Social)
* TeleGraph (Authorization and Access Control)
  * highlighted decision to use fine-grained relationships over relationships with properties (2x speed-up) 
* Global Post (Logistics)
  * highlighted the strategy to "partition the graph" into two parts for more efficient traversals

### Ch 6 - Graph Database Internals
Peeking under the hood on actual implementation. Interesting, but not noteworthy at the moment for this purpose. Plus chapter has a bunch of Neo4j-isms.

Perhaps return here for performance insight later.

Quick notes:

* Index-free adjacency leads to lower-cost "joins"
* How data is stored on disk key to performance as well
* Programmatic APIs
  * this is where developers interact with graph databases
  * Query Language
    * imperative or declarative
  * Kernel API
  * Core API
  * Traversal API
* Nonfunctional Characteristics
  * Transactions
  * Recoverabilty
  * Availability
  * Scale
    * capacity
    * latency 
    * throughput

### Ch 7 - Predictive Analysis with Graph Theory
* Depth- and Breadth-First Search
  * informed depth-first search
* Dijkstra's Algorithm
* A* Algorithm
* Graph Theory and Predictive Modeling
  * Triadic Closures
    * a common observed property of social graphs where if two nodes are connected through a path involving a third node the likelihood is higher that these two nodes will become directly connected
  * Strong Relationship
  * Weak Relationship
  * Structural Balance
  * Local Bridges


### Ch 8 - NOSQL Overview
Not Only SQL, or No to SQL

#### Rise of NOSQL

Web application data has been traditionally held inside a relational database. The data has grown more voluminous, changes more rapidly, and varies in structure than can be handled by RDBMS. NOSQL rose to address these shortcomings.

_volume_: size of the stored data
_velocity_: the rate of data change over time (values and structure)
_variety_: degree to which data is [ir]regularly structured

Large datasets in RDBMS lead to _join pain_

#### ACID vs. BASE

Looking at consistency models used by NOSQL stores.

The relational database world generally guaranteed _ACID_ transactions.

* Atomic
  * all operations in a transaction either complete or all operations are rolled back
* Consistent
  * the database is structurally sound after transaction marked complete
* Isolated
  * transactions can assume they are the only operation running in the system. no need to plan for contention.
* Durable
  * transactions are permanent, even in presence of failures

But in the NOSQL world the requirements are loosened and immediate consistency, data freshness, and accuracy may not generally by necessary. High performance (scaling/resilience) are important however. The term _BASE_ has come from this evolving space.

* Basic Availability
  * the store works most of the time
* Soft-state
  * no guarantee of stores being write-consistent and replicas may not be consistent
* Eventual consistency
  * consistency will be achieved later

Because BASE is looser than ACID the application developer must be more rigorous when considering data consistency.

#### The NOSQL Quadrants
* Document Stores
  * stores/retrieves documents
  * sharding of data (for horizontal scaling) is an explicit activity
* Key-Value Stores
  * lineage from Amazon's Dynamo database
  * think of them as large distributed hashmaps
  * because they are oblivious to the information contained within, so filtering usually done by client
* Column Family
  * modeled on Google's BigTable
  * based on a sparsely populated table whose rows can contain arbitrary columns
  * logically a map of maps

Document, key-value, and column are collectively referred to as _aggregate stores_. They have different storage strategies, but at a high level they tend to extract subset of data from store and pipe it through some external processing infrastructure (e.g. MapReduce). These stores are good at storing big data, but they are not good at understanding how data is connected.

* Graph Databases
  * online database management system with CRUD methods exposing a graph model
    * Create
    * Read
    * Update
    * Delete
  * several graph models
    * property graphs (see whole prior book) 
    * hypergraphs
      * generalized graph model where relationships can connect any number of nodes
      * useful for domains with many-to-many relationships
      * claim: in practice it is easy to miss detail when modeling
    * triples
      * from Semantic Web Movement
      * triple is a _subject-predicate-object_ data structure
      * allows capture of facts
      * suited for analytics

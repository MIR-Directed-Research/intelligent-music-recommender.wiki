# Abstract
The Knowledge Representation component of our system will play a central role in the app's functionality. This section documents relevant work.

# Features
## Core Functionality

Answer questions like:

- Who is the **artist** of the song "Despacito"?
  - Requires basic knowledge about songs, artists, releases, etc.
  - Which potentially includes determining *which* "Despacito" is being referenced
  - This is the easiest kind of query because it depends minimally on the overall contents of the knowledge base.

- What are some songs **similar** to "Despacito"?
  - Requires knowledge about similarity between songs based on **various attributes** (though the representation is ultimately an edge between song nodes in the semantic network)
  - Certainly, this kind of query **can change** as the knowledge base grows.

- What are some songs **faster** than "Despacito"?
  - Requires knowledge about relations between songs based on **single attributes**.
  - Certainly, this kind of query **can change** as the knowledge base grows.

- What are some songs **similar** to and **faster** than "Despacito"?
  - Synthesis of previous two queries

## Complex Functionality
- What are some songs by Justin Timberlake that are similar to songs by Justin Bieber?
- What are some songs that are more obscure than "Despacito"?
  - This info is not easily represented by the semantic network; instead, we've decided to maintain more traditional relations for songs and artists, from which we could get info about obscurity based on play count

## Tech
### Database
For the sake of simplicity, we'll use an RDBMS instead of an RDF database. As demonstrated by [ConceptNet's schema](https://github.com/commonsense/conceptnet5/blob/master/conceptnet5/db/schema.py), we can simply use a relational model to represent the semantic network itself.

ConceptNet concerns meaning of words and phrases: a homogenous domain. However, our domain-specific semantic network must deal with a heterogenous mix of entities: songs, artists, genres, and more. Nonetheless, we likely want to abstract them all into a `node` entity in the semantic network. This would allow us to create relations between songs and artists, which would allow us...

* RDBMS or some RDF database
* SPARQL is W3-recommended recommended for semantic webs; its a query language for RDF databases
  * but, according the SPARQL Wikipedia page, tools exist to translate SPARQL -> SQL

## Stretch Goals

Assuming that the requirements mentioned earlier are reasonably attainable in this project's time frame, here are some other features that we assume to be more difficult:

- *Human-in-the-loop* correction.
  - We must be able to **modify existing relations** in the database based on *interactions with the user*.
- What are some songs that are **faster** and **more obscure** than "Despacito"?
  - Requires knowledge about relative popularity of music
  - Requires ability to find intersection of two requirements

# Requirements

Based on the features above, two main requirements arise:

1) **Relational**

- We must be able to query relationally to find out about how entities relate to each other.

2) **Dynamic**

- We must be able to continuously both *add & modify* the knowledge base.

3) **NLP Queries?**

- Attention is due to how the queries will be constructed.

# Research Materials
## [ConceptNet](http://www.conceptnet.io)
### Overview
ConceptNet is a semantic network represents "general knowledge"; internally, it represents the meaning of words and phrases with numerous different [*relations*](https://github.com/commonsense/conceptnet5/wiki/Relations). It is almost certainly broader in scope than our project, where we just want to represent relationships between songs, artists, albums, etc.
* Notably, it supports multiple languages

See [FAQ](https://github.com/commonsense/conceptnet5/wiki/FAQ).

### Technology
This part was really interesting, since it's not yet clear to us how we are going to implement our KR database system!
* Uses PostgreSQL
* Uses a REST API for querying, deeming SPARQL infeasibly inefficient

### From Google Groups Discussions
>  Very little of what we actually do with ConceptNet requires
complex joins. For now I'd recommend sticking with sqlite; let us know
if there's something that's painfully slow.


## [Python Programming & the Semantic Web](http://www2.imm.dtu.dk/pubdb/views/edoc_download.php/6148/pdf)

This presentation contributes to strength of candidacy of **semantic networks** as a knowledge representation approach for our problem. Notable points include:
- The concept of a **Triple Store** as the underlying representation of a semantic network.
- SPARQL for querying RDF (XML based) metadata, a format used in KR systems.


## Knowledge Representation meets Databases (c.2007)

This paper is relevant because it briefly discusses NLP access to databases using semantic networks. Notable points include:

- A *semantic network acts as a semantic data model for the database*.
  - I'm not sure if we replace the underlying relational database with a graph database or use a graph **on top of a relational database**.
- Mentioned: <u>TORUS: A Natural Language Understanding System for Data Management</u> 
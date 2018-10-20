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
  - This info is not easily represented by the semantic network; and so, we've decided to maintain more traditional relations for songs and artists *on the side*, from which we could get info about obscurity based on play count

## Stretch Goals

Assuming that the requirements mentioned earlier are reasonably attainable in this project's time frame, here are some other features that we assume to be more difficult:

- *Human-in-the-loop* correction.
  - We must be able to **modify existing relations** in the database based on *interactions with the user*.
- What are some songs that are **faster** and **more obscure** than "Despacito"?
  - Requires knowledge about relative popularity of music
  - Requires ability to find intersection of two requirements

# Requirements

Based on the features above, three main requirements arise:

### 1) Relational
- Queries about how entities relate to each other should be natural.

### 2) Dynamic
- We must be able to continuously both *add & modify* the knowledge base.
- We want our Knowledge Representation system to adapt its knowledge and behaviour to new info.
  - e.g. We might introduce new info about artists similar to Justin Bieber. We want our system to change its answers to questions about artists similar to JB as appropriate.

### 3) NLP Interface
- We expose a Natural Language interface to users and shoulder the burden of translating their input to SQL queries.

#### Query Templates
An initial, naive implementation approach involves a number of `SQL` query "templates"; for example, the query below finds all `dest` nodes that have a certain relationship with the provided `source` node:
```sql
SELECT name
FROM nodes
WHERE id in (
    SELECT dest
    FROM edges join nodes on source == id
    WHERE name = (?) AND rel == (?)
);
```
This approach is likely sufficient for the early stages of our project, but it is not very sophisticated. It is limited by the set of relationships represented in the database, to which we constrain the caller's query.

##### Phrases => Templates
In any case, we might want to add sophistication at the NLP layer *before* we do our Knowledge Representation system. We want to be able to match a variety of phrases to their corresponding KR relationship; indeed, a variety of phrases could be mapped to a "similar to" query:
* "Songs like this one"
* "Similar songs to this one"
* "More like this"

# Tech
## Database 
### Overview
For the sake of simplicity, we'll use an RDBMS instead of an RDF database. As demonstrated by [ConceptNet's schema](https://github.com/commonsense/conceptnet5/blob/master/conceptnet5/db/schema.py), we can simply use a relational model to represent the semantic network itself.

ConceptNet concerns meaning of words and phrases: a homogenous domain. However, our domain-specific semantic network must deal with a heterogenous mix of entities: songs, artists, genres, and more. Nonetheless, we likely want to abstract them all into a `node` entity in the semantic network. 

This would allow us to create relations between songs and artists, which would allow us...

The RDF DB + SPARQL combo appears several times in discussion about semantic networks, but we've decided that an RDBMS will suffice for now.

### Schema & Queries
```sql
CREATE TABLE nodes(
    -- e.g. "Despacito", "Justin Bieber", "Pop"
    node_name varchar(50),

    -- e.g. "song", "artist", "genre"
    node_type varchar(50),

   -- surrogate key, since attributes are not enough to uniquely identify
    uri GUID PRIMARY KEY
);

CREATE TABLE relations(
    -- e.g. "is similar to", "is faster than"
    rel_type varchar(40) primary key,
    -- e.g. false for "is similar to" relations, but true for "is faster than"
    is_directed boolean
);

CREATE TABLE edges(
    source nodes NOT NULL REFERENCES nodes(uri),
    dest nodes NOT NULL REFERENCES nodes(uri),
    rel varchar(40) NOT NULL REFERENCES relations(rel_type),
    -- e.g. similarity score
    -- NOTE: irrelevant for "is by" relation between a song and an artist
    score real
)
```
In addition to the tables above, which implement the semantic network, we want the more traditional `songs` and `artists` tables:
* `songs (name, uri FK node, genre, artist FK artist, length, popularity, date, ...)`
* `artists (name, uri FK node, born, died, genres, ...)`


With this schema, we could answer the question: "Play songs like despacito that are faster and more obscure" with the following rough procedure:
1. Get all edges with `source="Despacito"` and `rel.type="is similar to"`
2. Get speed and popularity of `"Despacito"` in `songs` table 
3. `SELECT * from (1) NATURAL JOIN `songs` WHERE speed > 2.speed AND popularity < 2.popularity`

*NOTE*: other joins are necessary to determine things like the `type` value of a `relation` field in an `edge` entity.

# Research Materials
## [Representing Inheritance in a DB](https://stackoverflow.com/questions/3579079/how-can-you-represent-inheritance-in-a-database)
### Overview
In our edge representation, we want to treat all nodes *abstractly*, regardless of whether they represent a song, an artist, or some other entity. *Class Table Inheritance*, as presented in the linked Stack Overflow answer, is a good candidate for our scenario.

### Notes
We should consider:
* Keeping the `nodes.type` field so that we can easily find the corresponding child row (e.g. if `type=='song'` then the row is in `songs`).
* As an artifact of the schema design, it is possible to have multiple child rows for a given `node` row
  * We might want to prevent this
* We can use `ON CASCADE DELETE` to delete rows in child table when the corresponding row in the parent table, but the reverse direction is harder to enforce
  * We might want to use triggers to enforce certain relationships between our tables.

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
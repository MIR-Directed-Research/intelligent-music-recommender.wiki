After some preliminary reading about knowledge representation databases, **semantic webs** appears to be a good candidate. Some related terminology and technologies:

- Triple Store
- SPARQL

# Features

## Core Functionality

Answer questions like:

- Who is the **artist** of the song "Despacito"?
  - Requires basic knowledge about songs, artists, releases, etc.
  - Which potentially includes determining *which* "Despacito" is being referenced
  - This is the easiest kind of query because its result doesn't change as the knowledge base grows.

- What are some songs **faster than** "Despacito"?
  - Requires knowledge about relations between songs based on **single attributes**.
  - Certainly, this kind of query **can change** as the knowledge base grows.
- What are some songs **similar** to "Despacito"?
  - Requires knowledge about similarity between songs based on **various attributes**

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

## Knowledge Representation meets Databases (c.2007)

This paper is relevant because it briefly discusses NLP access to databases using semantic networks. Notable points include:

- A *semantic network acts as a semantic data model for the database*.
  - I'm not sure if we replace the underlying relational database with a graph database or use a graph **on top of a relational database**.
- Mentioned: <u>TORUS: A Natural Language Understanding System for Data Management</u> 
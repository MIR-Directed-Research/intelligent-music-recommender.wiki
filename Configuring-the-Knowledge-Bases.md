## Creating a New Knowledge Base

The `scripts/create_new_db.py` script can be used to generate a new Knowledge Base DB. This script can also be used with Spotify credentials to pull data from Spotify.

Example Usage:
```
python3 populate_db.py -d ./knowledge_base/some_knowledge_base.db

# With Spotify Credentials:
python3 populate_db.py -d ./knowledge_base/some_knowledge_base.db -s 123 123

```
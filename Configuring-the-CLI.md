## Using Another Knowledge Base
The CLI uses the `knowledge_base/knowledge_base.db` by default.  However, there are situations where it may be beneficial to use the `cli` with another Knowledge Base for testing/experimentation.  To this end, the `cli` can be configured to use an another SQLite Knowledge Base by passing the script a `-d` argument, as shown below:
```
python3 cli -d ./some_other_knowledgebase.db
```
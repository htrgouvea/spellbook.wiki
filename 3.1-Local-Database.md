To make things simpler and easier, the spellbook doesn't use any database itself, but some .JSON files with a document structure, currently being:

```
# Responsible for storing all module information: name, category, id, description
.config/modules.json       

# Responsible for storing API Keys for platforms like Shodan, Hunter.io and others
.config/credentials.json   
```

Working with these files, we managed to avoid some lines of code, unnecessary consumption of resources and setup is simpler.

For the current context of Spellbook this works well, but perhaps in the future it will be necessary to adopt another solution.
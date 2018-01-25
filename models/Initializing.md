## Initializing a model
Craft's many features require the Architect to have a very specific order of operations. The initial scaffolding of a model should follow the guidelines below.

```
{
  "groups": [

  ],
  "sections": [

  ],
  "fields": [

  ],
  "entryTypes": [

  ],
  "sources": [

  ],
  "globals": [

  ],
  "categories": [

  ],
  "users": [

  ],
  "userGroups": [

  ],
  "userGroupPermissions": [

  ]
}
```

If you're using [craft-json-snippets](https://github.com/Emkaytoo/craft-json-snippets), the snippet to initialize is `CraftJsonInit`.

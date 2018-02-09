## Sections
Craft has three native entryTypes: Singles, Channels, and Structures. The Architect considers Channel and Structures to be the same thing, since conceptually Structures are just hierarchical channels.

The Sections object is an array of Section objects.
```
"sections": [

]
```

### Singles
```
{
  "name": "",
  "handle": "",
  "type": "single",
  "enableVersioning": ,
  "siteSettings": [
    {
      "hasUrls": ,
      "uriFormat": "",
      "template": ""
    },
    {
      "siteId": "",
      "hasUrls": ,
      "uriFormat": "",
      "template": ""
    }
  ]
}
```

| Attribute | Accepts | Notes|
| :-------- | :-----: | :--- |
|name|String|The name of this Section.|
|handle|String|The handle of this Section. This is usually a camelCased version of the name, but this isn't required. If this single is the homepage, use `__home__`.|
|type|String|For Singles, use *single*|
|enableVersioning|Boolean|Does this section save versions?|
|hasUrls|Boolean|Does this section have public urls?|
|uriFormat|String|The format of the urls. If you use variables in this string, make sure you escape with `\`|
|template|String|The path to the template file this Section will use. This is scoped to the main templates directory, so paths should be relative to that directory.|

Note the repeated `siteSettings` attributes for each Site. Without the ID, the Section will be mapped to the primary site. You can specify and add this Section to multiple sites by repeating the object within the `siteSettings` array and adding a `siteId` attribute with the handle of the appropriate Site.


### Channels and Structures
```
{
  "name": "",
  "handle": "",
  "type": "channel",
  "enableVersioning": ,
  "maxLevels": ,
  "siteSettings": [
    {
      "hasUrls": ,
      "uriFormat": "",
      "template": "",
      "enabledByDefault":
    },
    {
      "siteId": "",
      "hasUrls": ,
      "uriFormat": "",
      "template": "",
      "enabledByDefault":
    }
  ]
}
```

| Attribute | Accepts | Notes|
| :-------- | :-----: | :--- |
|name|String|The name of this Section.|
|handle|String|The handle of this Section. This is usually a camelCased version of the name, but this isn't required.|
|type|String|Select *channel* or *structure*.|
|enableVersioning|Boolean|Does this section save versions?|
|maxLevels|Number|**For Structures only**. Note the number of levels this Structure should be limited to.|
|hasUrls|Boolean|Does this section have public urls?|
|uriFormat|String|The format of the urls. If you use variables in this string, make sure you escape with `\`|
|template|String|The path to the template file this Section will use. This is scoped to the main templates directory, so paths should be relative to that directory.|
|enabledByDefault|Boolean|Are the entries added to this Section enabled by default?|

Note the repeated `siteSettings` attributes for each Site. Without the ID, the Section will be mapped to the primary site. You can specify and add this Section to multiple sites by repeating the object within the `siteSettings` array and adding a `siteId` attribute with the handle of the appropriate Site.

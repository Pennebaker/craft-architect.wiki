## Field Groups
Field Groups are used to organize different fields into logical groups that make sense for the website. These should be listed before the `fields` object.

The `fieldGroups` object accepts an array of the **Name** of the Field Groups you want to create.

```
"fieldGroups": [

  ],
```

| Attribute | Accepts | Notes|
| :-------- | :-----: | :--- |
|{Array of Field Group names}|Exists|This Field Group will be created.|

## Fields

### Asset Fields
```
{
  "group": "",
  "name": "",
  "handle": "",
  "instructions": "",
  "required": ,
  "type": "craft\\fields\\Assets",
  "useSingleFolder": false,
  "sources": [

  ],
  "defaultUploadLocationSource": "",
  "defaultUploadLocationSubpath": "",
  "singleUploadLocationSource": "",
  "singleUploadLocationSubpath": "",
  "restrictFiles": ,
  "allowedKinds": [

  ],
  "limit": #,
  "viewMode": "large or list",
  "selectionLabel": ""
}
```













Access
Audio
Compressed
Excel
Flash
HTML
Illustrator
Image
JavaScript
JSON
PDF
Photoshop
PHP
PowerPoint
Text
Video
Word
XML

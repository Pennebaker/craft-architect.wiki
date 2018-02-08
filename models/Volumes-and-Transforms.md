## Volumes
Volumes in Craft 3 is equivalent to Sources in Craft 2.

```
"volumes": [
  {
    "name": "",
    "handle": "",
    "type": "craft\\volumes\\Local",
    "hasUrls": true,
    "url": "/",
    "settings": {
      "path": ""
    },
    "fieldLayout": {
      "Properties": [
        "newPlainText",
        "oldPlainText"
      ]
    },
    "requiredFields": [
      "oldPlainText"
    ]
  }
]
```

| Attribute | Accepts | Notes|
| :-------- | :-----: | :--- |
|name|String|The name of this Volume.|
|handle|String|The handle of this Volume. Usually the camelCased version of the name, but not required.|
|type|String|The string must start with `craft\\volumes\\` and must be followed by a valid volume type. The double-backslashes are critical to properly escape the .json upon import.|
|hasUrls|Boolean|Does this volume allow public urls?|
|url|String|The base url to this volume. This string must begin with a slash (`/`).|
|path|String|This must contain a valid path to the corresponding directory on the server or volume source.|
|fieldLayout|Arrays|Each array corresponds to a tab created on the field layout. Within each array, list the **handles** of the fields that will go in each tab.|
|requiredFields|Array|An array of handles, each one denoting a field that will be made required upon import.|

## Transforms
Transforms operate the same as Craft 2, but have more options.

```
{
  "name": "",
  "handle": "",
  "mode": "",
  "position": "",
  "width": #,
  "height": #,
  "quality": #,
  "interlace": "",
  "format": ""
},
```

| Attribute | Accepts | Notes|
| :-------- | :-----: | :--- |
|name|String|The name of this Transform.|
|handle|String|The handle of this Transform. Usually the camelCased version of the name, but not required.|
|mode|String|Options are **crop**, **fit**, or **stretch**.|
|position|String|Selects the default focal point. Options are: <br><br>Top-Left<br> Top-Center<br> Top-Right<br> Center-Left<br> Center-Center<br> Center-Right<br> Bottom-Left<br> Bottom-Center<br> Bottom-Right|
|width|Number|The width this transform will use.|
|height|Number|The height this transform will use.|
|quality|Number|The quality value used for the transform.|
|interlace|String|Options are **none**, **line**, **plane**, **partition**.|
|format|String|The resulting transform filetype. Options are **auto**, **jpg**, **png**, **gif**|

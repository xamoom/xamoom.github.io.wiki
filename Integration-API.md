The Integration API can be used to integrate content, managed in xamoom, into other Content Management Systems, Websites or even custom applications.
It does not use location identifiers, Markers or Spots. This API is purely designed to retrieve Content.
This API is for example everything we use for our [xamoom Wordpress Plugin](https://github.com/xamoom/xamoom-wordpress), which allows customers to include content,
managed in xamoom, into Wordpress based websites keeping full SEO functionality and also automatically synchronize all changes made in xamoom to the corresponding page in Wordpress.

* [API Endpoint](#endpoints)
* [API Errors](#api_errors)
* [Models](#models)
    * [Query Content](#query_content)
    * [Get Content by Id](#get_content_by_id)
    * [Get Spot Map](#get_spot_map)

# <a name="endpoints"></a>API Endpoint
`https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/`

## Example
This example shows how to get a specific content entity by id using the integration api.
`curl -X GET -H "Content-Type: application/json" -H "Apikey:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/contents/A-VALID-CONTENT-ID"`

```json
{
  "included": [
    {
      "type": "styles",
      "id": "6588702901927936",
      "attributes": {
          "chrome-header-color": "#FF00FF",
          "map-pin": "data:image/png;base64,BASE64 BLOB",
          "highlight-color": "#ff00ea",
          "foreground-color": "#82005d",
          "background-color": "#f2f2f2",
          "icon": "data:image/png;base64,BASE64 BLOB"
      }
    },
    {
      "type": "contentblocks",
      "id": "85312d62a0354a1992a2aeb5abd5fd3c|0",
      "attributes": {
          "scale-x": 100.0,
          "alt-text": "great alt text",
          "title": "SVG",
          "file-id": "https://URL-TO-IMAGE",
          "is-public": true,
          "link-url": "https://IMAGE-LINK",
          "block-type": 3
      }
    }, ...more content blocks
  ],
  "data": {
    "type": "contents",
    "id": "85312d62a0354a1992a2aeb5abd5fd3c"},
    "relationships": {
      "style": {
        "data": {
          "type": "styles",
          "id": "6588702901927936"
        }
      },
      "blocks": {
        "data": [
          {
            "type": "contentblocks",
            "id": "85312d62a0354a1992a2aeb5abd5fd3c|0"
          }, ...more content blocks
        ]
      }
    },
    "attributes": {
      "category": 76,
      "description": "and awesome description.",
      "language": "de",
      "tags": ["artists"],
      "cover-image-url": "https://URL-TO-IMAGE",
      "languages": ["de"],
      "display-name": "TEST Everything Site"
    }
}
```

# <a name="models"></a>Models
## <a name="content"></a>Content
* Type: contents
* Path: /contents

### Attributes
* **language** - (String) Language of this content (en ,de, ...)
* **display-name** - (String) Localized title of this content.
* **description** - (String) Localized description (excerpt) of this content.
* **cover-image-url** - (String, optional) Url of the content's cover image.
* **category** - (Int, optional) category of this content. (TODO see categories)
* **tags** - (Array<String>, optional) List of this content's tags.
* **languages** - (Array<String>) List of this content's available languages.

### Relationships
All related entities are included, if you get the entity by id, but not if you query for entities.
* **blocks** - (Array<ContentBlock>) Sorted List of ContentBlocks of this content. TODO Link to content blocks
* **style** - (Style) The style of this system. TODO LINK TO Style Message   

### Allowed HTTP Methods
####GET
**Allowed Query Filters:**
* **name** - Fulltext search in names and tags. Example: `../contents?filter[name]=Awesome`
* **tags** - Search content items having given tags. Example: `../contents?filter[tags]=['tag1','tag2']`

**Allowed Sort Expressions:**
* **name** - Internal name of content entity. Example: `../contents?sort=name`

## <a name="content"></a>Spot
* Type: spots
* Path: /spots

### Attributes
* **name** - (String) Language of this content (en ,de, ...)
* **description** - (String) Localized title of this content.
* **position-latitude** - (String) Localized description (excerpt) of this content.
* **position-longitude** - (String, optional) Url of the content's cover image.
* **image** - (String, optional) Url of the spot's image.
* **category** - (Int, optional) category of this spot. (TODO see categories)
* **tags** - (Array<String>) This spot's tags.

### Allowed HTTP Methods
####GET
**Allowed Query Filters:**
* **radius** - Radius, in meters, to find spots in. Requires filter lat and lon also to be set as center of radius to search in. Example: `../spots?filter[radius]=10`
* **lat** - Latitude of center point for radius search. Example: `../spots?filter[lat]=46.14`
* **lon** - Longitude of center point for radius search. Example: `../spots?filter[lon]=14.112`

**Allowed Sort Expressions:**
* **name** - Internal name of spot entity. Example: `../spots?sort=name`
* **distance** - Distance to given geopoint. Requires lat and lon filters to be set. Example: `../spots?sort=distance`

# <a name="models"></a>Nested Models
You can NOT query or retreive these entities alone. You will only get them as nested and included relationships in other entities.

## <a name="content"></a>Style
* Type: **styles**

Style entities contain all styling information of the customers System. 

### Attributes
* **foreground-color** - (String) HEX color.  
* **background-color** - (String) HEX color.
* **highlight-color** - (String) HEX color.
* **chrome-header-color** - (String, optional) HEX color.
* **icon** - (String, optional) base64 encoded image.
* **map-pin** - (String, optional) base64 encoded image.

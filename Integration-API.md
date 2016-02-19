The Integration API can be used to integrate content, managed in xamoom, into other Content Management Systems, Websites or even custom applications.
It does not use location identifiers, Markers or Spots. This API is purely designed to retrieve Content. This API is for example everything we use for our [xamoom Wordpress Plugin](https://github.com/xamoom/xamoom-wordpress), which allows customers to include content, managed in xamoom, into Wordpress based websites keeping full SEO functionality and also automatically synchronize all changes made in xamoom to the corresponding page in Wordpress. This Wordpress Plugin is also OpenSource and can be used to find out how to communicate with this API and howto display certain content blocks.
Before starting to develop something using this API, please also read our [Overall API Concepts](https://github.com/xamoom/xamoom.github.io/wiki/Overall-API-concepts) to find out how our APIs work in general.

* [API Endpoint](#endpoints)
* [Example](#example)
* [Models](#models)
    * [Content](#content)
    * [Spot](#spot)
* [Nested Models](#nestedmodels)
    * [Style](#style)
    * [ContentBlock](#contentblock)

# <a name="endpoints"></a>API Endpoint
`https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/`

# <a name="example"></a>Example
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

Content entities contain all information of a page created in xamoom. Their content blocks are related entities and will only be included if you query for a content entity by id. Integration API only retrieves published content entities.

### Attributes
* **language** - (String) Language of this content (see -> [supported languages](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Languages))
* **display-name** - (String) Localized title of this content.
* **description** - (String) Localized description (excerpt) of this content.
* **cover-image-url** - (String, optional) Url of the content's cover image.
* **category** - (Int, optional) category of this content. (see -> [supported categories](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Categories))
* **tags** - (Array<String>, optional) List of this content's tags.
* **languages** - (Array<String>) List of this content's available languages. (see -> [supported languages](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Languages))

### Relationships
All related entities are included, if you get the entity by id, but not if you query for entities.
* **blocks** - (Array<ContentBlock>) Sorted List of ContentBlocks of this content. (see -> [ContentBlock](#contentblock))
* **style** - (Style) The style of this system. (see -> [Style](#style))

### Allowed HTTP Methods
####GET
**Allowed Query Filters:**
* **name** - Fulltext search in names and tags. Example: `../contents?filter[name]=Awesome`
* **tags** - Search content items having given tags. Example: `../contents?filter[tags]=['tag1','tag2']`

**Allowed Sort Expressions:**
* **name** - Internal name of content entity. Example: `../contents?sort=name`

## <a name="spot"></a>Spot
* Type: spots
* Path: /spots

Spot entities represent spots created in xamoom with all their information. Integration API only retrieves active spots.

### Attributes
* **name** - (String) Localized name of this spot.
* **description** - (String)  Localized description of this spot.
* **position-latitude** - (Float) Latitude of this spot.
* **position-longitude** - (Float) Longitude of this spot.
* **image** - (String, optional) Url of the spot's image.
* **category** - (Int, optional) category of this spot. (see -> [supported categories](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Categories))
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

# <a name="nestedmodels"></a>Nested Models
You can NOT query or retrieve these entities alone. You will only get them as nested and included relationships in other entities.

## <a name="style"></a>Style
* Type: **styles**

Style entities contain all styling information of the customers System.

### Attributes
* **foreground-color** - (String) HEX color.  
* **background-color** - (String) HEX color.
* **highlight-color** - (String) HEX color.
* **chrome-header-color** - (String, optional) HEX color.
* **icon** - (String, optional) base64 encoded image.
* **map-pin** - (String, optional) base64 encoded image.

## <a name="contentblock"></a>ContentBlock
* Type: **contentblocks**

ContentBlocks are the actual content of a content entity. They contain different properties to indicate what this block should look link-type
and which information it should contain. Integration API only serves content blocks that are "public" (mobile exclusive = false). You will retrieve them as included entities, if you get a content entity by id, but not in queries.  The list of content blocks included is already sorted the way the content creator wants them to be. There are several different content block types with different properties. To see which are available and what the are used for see [supported content block types](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Content-Block-Types).

### Attributes
* **block-type** - (Int) Indicates the type of this block.
* **is-public** - (bool) Always true on Integration API.
* **title** - (String, optional) Title property of this block. Could be set for all block types.
* **text** - (String, optional) Text property of this block. Only on block types TEXT, LINK & DOWNLOAD
* **artists** - (String, optional) Artist property of this block. Only on block types AUDIO & EBOOK
* **file-id** - (String, optional) Url to a file associated with this block. Only on block types AUDIO, IMAGE, DOWNLOAD & EBOOK
* **soundcloud-url** - (String, optional) Url to a soundcloud audio page. Only on block type SOUNDCLOUD
* **link-type** - (Int, optional) Indicates the link type of this block. Only on block type LINK (see -> [supported link types](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Link-Types))
* **link-url** - (String, optional) Url to an external website. Only on block types IMAGE & LINK
* **content-id** - (String, optional) Id of another xamoom content entity associated with this block. Only on block type CONTENT
* **download-type** - (Int, optional) Indicates the download type of this block. Only on block type DOWNLOAD [supported download types](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Download-Types))
* **spot-map-tags** - (Array<String>, optional) Tags associated to a specific spot map used to query for spots with these tag to show a spot map. Only on block type SPOTMAP
* **scale-x** - (Float, optional) Used to specify how much an image should be scaled horizontally. Only on block type IMAGE
* **video-url** - (String, optional) Url to an external video. Either to a file, a Youtube Video or a Vimeo Video. If this points to youtube or vimeo, id has to be extracted from the url to show a player playing that video. Only on block types VIDEO
* **show-content-on-spotmap** - (bool, optional) Indicates if links to content should be shown on the spots on the map or not. Use "include_content=true" in spot query to get the spot<->content relation in query if this is set to true. Only on block type SPOTMAP
* **alt-text** - (String, optional) Alternative text for images. Only on block type IMAGE
v
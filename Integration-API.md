The Integration API can be used to integrate content, managed in xamoom, into other Content Management Systems, Websites or even Apps. It does not use location identifiers, Markers or Spots. This API is purely designed to retrieve Content.
This API is for example everything we use for our [xamoom Wordpress Plugin](https://github.com/xamoom/xamoom-wordpress), which allows customers to include content, managed in xamoom, into Wordpress based websites keeping full SEO functionality and also automatically synchronize all changes made in xamoom to the corresponding page in Wordpress.

* [Endpoint](#endpoints)
* [Authentication](#authentication)
* [API Errors](#api_errors)
* [Models](#models)
    * [Query Content](#query_content)
    * [Get Content by Id](#get_content_by_id)
    * [Get Spot Map](#get_spot_map)

# <a name="endpoints"></a>Endpoint
`https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/`

# <a name="authentication"></a>Authentication
All methods of this API require a valid API key bound to an active system. The API key has to be sent in ** Apikey ** HTTP Header as plain text.

## Example
`curl -X GET -H "Content-Type: application/json" -H "Apikey:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/contents?id=A-VALID-CONTENT-ID"`


# <a name="models"></a>Models
## <a name="content"></a>Content
* Type: contents
* Path: contents

### Attributes
* language - (String) Language of this content (TODO LINK TO LANGUAGES) 
* display-name - (String) Localized title of this content.
* description - (String) Localized description (excerpt) of this content.
* cover-image-url - (String) Url of the content's cover image.
* category - (Int) category of this content. (TODO see categories)
* tags - (Array<String>) List of this content's tags.
* languages - (Array<String>) List of this content's available languages. 

### Relationships
All related entities are included, if you get the entity by id, but not if you query for entities.
* blocks - (Array<ContentBlock>) Sorted List of ContentBlocks of this content. TODO Link to content blocks 
* style - (Sytle) The style of this system. TODO LINK TO Style Message   

### Allowed HTTP Methods
####GET
#####get by id
Used to retreive a single content entity by id.
* `../contents/A-VALID-CONTENT-ID` or
* `../contents?id=A-VALID-CONTENT-ID`

#####query
Used to query for a list of content entities. This will only return content entities of the system that is associated with the api key and also just published ones.

**Allowed Filters:**
* **name** - Fulltext search in names and tags. Example: `../contents?filter[name]=Awesome`
* **tags** - Search content items having given tags. Example: `../contents?filter[tags]=['tag1','tag2']`


### Example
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


### Response
The response of this method is a JSON Object containing an Array (**items**) of Content objects including only their basic information as well as an indicator if there are any more pages to load (**has_more** - True or False as String) and also the cursor id (**cursor**) to get the next page of results.
Each Content item contains its name (**name**), as specified in xamoom, its content ID (**content_id**), which is needed to retrieve the full content and a list (**languages**) of languages this content contains.

```json
{
 "has_more": "True",
 "cursor": "278843dd45d34b6f806a861f15ff4c4f",
 "items": [
  {
   "languages": [
    "de"
   ],
   "content_id": "abccontentid",
   "name": "Content One",
   "kind": "xamoomIntegrationApi#integrationItem"
  },
  {
   "languages": [
    "de"
   ],
   "content_id": "xyzcontentid",
   "name": "Content Two",
   "kind": "xamoomIntegrationApi#integrationItem"
  }
 ],
 "kind": "xamoomIntegrationApi#integration",
 "etag": "\"-Sz0z2JF6SOMAw484RyLf2SetjQ/t7hswK9yjMN1n0XYulTMsfss9hM\""
}
```

### Example
Query the first page, containing max. 2 items, of having a name that contains "foo".

`curl -X GET -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud-dev.appspot.com/_ah/api/xamoomIntegrationApi/v1/content?ft_query=foo&page_size=2"`

Query the next page of the same query using the cursor that we got in the last response. It is important that you use exactly the same paramters than you've used for the first page and just add the cursor parameter.

`curl -X GET -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud-dev.appspot.com/_ah/api/xamoomIntegrationApi/v1/content?ft_query=foo&page_size=2&cursor=278843dd45d34b6f806a861f15ff4c4f"`

To get the next page just replace the cursor id with the one you got from the second response and so on until has_more in the response is "False".

## <a name="get_content_by_id"></a>Get Content by Id
* HTTP Method: GET
* Path: content/{content_id}/{language}

### Parameters
**content id** - _String_ - A valid content id

**language** - _String_ - The desired language as two-letter shortcode. (examples: de, en, ...)

### Response
The response of this method is a JSON Object containing an Array (**content_blocks**) of ContentBlock objects as well as the title (**title**), the description (**description**) and also the path (**file_id**) to the content's cover image, if specified. Beside that the response objects also contains a **system_style** object which is used to transfer all styling options the system admin has set. Colors are transfered as HEX-Codes icons as base64 encoded strings.

```json
{
 "description": "Some awesome content description in English",
 "title": "The title in English",
 "system_id": "1234567890",
 "content_blocks": [
  {
   "text": "some great text in English",
   "public": "True",
   "content_block_type": "0"
  },
  {
   "public": "True",
   "content_block_type": "3",
   "file_id": "https://URL-TO-AN-IMAGE-FILE"
  }
 ],
 "system_style": {
  "fg_color": "#444444",
  "bg_color": "#f5f5f5",
  "hl_color": "#719430",
  "ch_color": "#ffee00",
  "custom_marker": "THE-SYSTEMS-CUSTOM-MAP-MARKER-AS-BASE64-ENCODED-STRING",
  "icon": "THE-SYSTEMS-CUSTOM-ICON-MARKER-AS-BASE64-ENCODED-STRING"
 },
 "image_public_url": "https://URL_TO_CONTENT-COVER-IMAGE",
 "kind": "xamoomIntegrationApi#integrationItem",
 "etag": "\"-Sz0z2JF6SOMAw484RyLf2SetjQ/8h0xVJAx6A1HGDnLKQBUmXdFUVc\""
}

```

### Example
Get a Content item by id in English.

`curl -X POST -d "{'content_id':'abccontentid','language':'en'}" -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/get_content_by_content_id`

### Content Block Types
Every ContentBlock has a property **content_block_type** which contains a number. This is used to identify what kind of content block this is and which properties they can contain. So please take care of that while parsing the response. Also note that all properties except for **content_block_type** and **public** are guaranteed to exist in the response. Properties who are empty do not exist at all in the response. A sample of how to treat them on a website can be found in the [xamoom Wordpress Plugin](https://github.com/xamoom/xamoom-wordpress/blob/master/public/class-xamoom-public.php). 

#### Type 0 - Text
Text element

Properties:
* **title** - _String_
* **text** - _String_ - Can contain HTML formatting.

#### Type 1 - Audio
Audio element, should show an audio player on the client.

Properties:
* **title** - _String_
* **artists** - _String_ 
* **file_id** - _String_ - Public accessible URL of this audio resource. Possible Formats: MP3, M4A, AAC

#### Type 2 - Video
Video resource URL or Youtube Video URl. If Url does not point to Youtube, but to an actual video file, render Video player otherwise Youtube Player.

Properties:
* **title** - _String_
* **video_url** - _String_ - URL of a Youtube Video or a Url to a video file resource.

#### Type 3 - Image
Image Resource, should display the image on the client.

Properties:
* **title** - _String_
* **file_id** - _String_ - Public accessible URL of this image resource. Possible Formats: JPG, PNG, GIF, WEBP, SVG

#### Type 4 - Link
A link to an external Resource

Properties:
* **title** - _String_
* **text** - _String_ - The description of where this links points to.
* **link_type** - _Integer_ - Type of the external resource. This is used to treat different external resource links according to what it is we're linking to.
* **link_url** - _Integer_ - The URL of the external resource.

Link Types:
* FACEBOOK = 0
* WITTER = 1
* WEB = 2
* AMAZON = 3
* WIKIPEDIA = 4
* LINKEDIN = 5
* FLICKR = 6
* SOUNDCLOUD = 7
* ITUNES = 8
* YOUTUBE = 9
* GOOGLEPLUS = 10
* TEL = 11 - (prefixed tel: to automatically open dialer on phones)
* EMAIL = 12 (prefixed mailto: to automatically open email app)
* SPOTIFY = 13
* GOOGLE_MAPS = 14

#### Type 5 - Ebook
An Ebook resource, should enable the user to download the file.

Properties:
* **title** - _String_
* **artists** - _String_ 
* **file_id** - _Integer_ - Public accessible URL of this ebook resource. Possible Formats: EPUB, MOBI, PDF

#### Type 6 - Content
Used to link between xamoom Content items.

Properties:
* **title** - _String_
* **content_id** - _String_ - Content id of the other content. Can be used to retrieve and display the other content.

#### Type 7 - Soundcloud
Soundcloud Audio, should show a native Soundcloud player on the client.

Properties:
* **title** - _String_
* **soundcloud_url** - _String_ - URL of a Soundcloud audio resource.

#### Type 8 - Download
File resource, should allow user to download this file.

Properties:
* **title** - _String_
* **text** - _String_ - Description of the file that can be downloaded here.
* **download_type** - _Integer_ - Type of the file to download. This is used to treat different file types according to their type.
* **file_id** - _Integer_ - Public accessible URL of this file resource. Possible Formats: VCF, ICAL

Download Types:
* VCF = 0
* ICAL = 1

#### Type 9 - Spotmap
Metadata of a map of spots to display.

Properties:
* **title** - _String_
* **spot_map_tag** - _String_ - The tags to query for the spots using the spot map query method. The result of this second call should then be displayed on a map. Use this string unaltered to query for the spots.

## <a name="get_spot_map"></a>Get Spot Map
* HTTP Method: GET
* Path: spotmap

### Parameters
**map_tag id** - _String_ - A map tag string as recieved from a content block with type 9.

**language** - _String_ - The desired language as two-letter shortcode. (examples: de, en, ...)

### Response
The response of this method is a JSON Object containing an Array (**items**) of Spot objects. Spot objects consist of **display_name** (String), **description** (String), **image** (String - a URL to an image resource) and a nested location object, containing lat and lon as floats. Note also that while location is guaranteed to be there all other properties could be omitted if they are not set.

```json
{
 "items": [
  {
   "display_name": "SPAR Supermarkt Piccostraße",
   "description": "a description of this spot",
   "image": "URL-OF-AN-IMAGE-RESOUCE",
   "location": {
    "lat": 46.615074,
    "lon": 14.262524
   },
   "kind": "xamoomIntegrationApi#enduserItem"
  },
  {
   "display_name": "SPAR Supermarkt Kreisky-Straße",
   "location": {
    "lat": 46.615074,
    "lon": 14.262524
   },
   "kind": "xamoomIntegrationApi#enduserItem"
  }
 ],
 "kind": "xamoomIntegrationApi#enduser",
 "etag": "\"rms4y8UZ70HBugq4QsJDrtcR-H8/O5BqjVloV6fewoGFmssFKPsjvZA\""
}
```

### Example
Get spots to display on spot map with tag "spar" and in german.

`curl -X GET -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/spotmap?map_tag=spar&language=de"`
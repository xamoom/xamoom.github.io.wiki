The Integration API can be used to integrate content managed in xamoom into other Content Management Systems, Websites or even Apps. It does not use location identifiers, Markers or Spots. This API is purely designed to retrieve Content.
This API is for example everything we use for our xamoom Wordpress Plugin, which allows customers to include Content managed in xamoom into Wordpress based websites keeping full SEO functionality and also automatically synchronizing all changes made in xamoom to the corresponding page in Wordpress. 

# Endpoints
Production: 
`https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/`

Demo: 
`https://xamoom-api-dot-xamoom-cloud-demo.appspot.com/_ah/api/xamoomIntegrationApi/v1/`

# Authentication
All methods of this API require a valid API key bound to an active system, either on production or demo environment. The API key has to be sent in ** Authentication ** HTTP Header as plain text.

## Example
`curl -X GET -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud-dev.appspot.com/_ah/api/xamoomIntegrationApi/v1/content?ft_query=foo&page_size=2"`


# Methods
## Query Content
HTTP Method: POST

Path: content

### Parameters
**ft_query** - _String (optional)_ - A full text search query to search for certain Content items by name.

**cursor** - _String (optional)_ - The cursor of the current result page. Leave empty for a new search to get page number one.

**page_size** - _Integer (optional, defaults to 10)_

**sort_direction** - _String (optional, **defaults to ???**)_ - Either ASC or DESC

### Response
The response of this method is a JSON Object containing an Array (**items**) of Content objects including only their basic information as well as an indicator if there are any more pages to load (**has_more** - True or False) and also the cursor id (**cursor**) to get the next page of results.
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

## Get Content by Id
HTTP Method: POST

Path: content/{content_id}/{language}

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
Every ContentBlock has a property content_block_type which contains a number. This is used to identify what kind of content block this is and which properties they can contain. _Note, that properties that are not set are also not part of the response._ So please take care of that while parsing the response. A sample of how to treat them on a website can be found in the xamoom Wordpress Plugin. 
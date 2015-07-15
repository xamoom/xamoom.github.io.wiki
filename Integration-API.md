The Integration API can be used to integrate content managed in xamoom into other Content Management Systems, Websites or even Apps. It does not use location identifiers, Markers or Spots. This API is purely designed to retrieve Content.
This API is for example everything we use for our xamoom Wordpress Plugin, which allows customers to include Content managed in xamoom into Wordpress based websites keeping full SEO functionality and also automatically synchronizing all changes made in xamoom to the corresponding page in Wordpress. 

# Endpoints
Production: 
`https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/`

Demo: 
`https://xamoom-api-dot-xamoom-cloud-demo.appspot.com/_ah/api/xamoomIntegrationApi/v1/`

# Authentication
All methods of this API require a valid API key bound to an active system, either on production or demo environment. The API key has to send in ** Authentication ** HTTP Header as plain text.

## Example
`curl -X POST -d "{page_size:10}" -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/content_query`


# Methods
## Query Content
HTTP Method: POST
Path: content_query

### Parameters
ft_query - String (optional)
A full text search query to search for certain Content items by name.
cursor - String (optional)
The cursor of the current result page. Leave empty for a new search to get page number one.
page_size - Integer (optional, defaults to 10)
sort_direction - String (optional)
Either ASC or DESC

Response
The response of this method is a JSON Object containing an Array of Content objects containing only their basic information as well as an indicator if there are more pages to load for this query and also the cursor id to get the next page of results.

`{`
 `"cursor": "278843dd45d34b6f806a861f15ff4c4f",`
 `"items": [`
  `{`
   `"languages": [`
    `"de"`
   `],`
   `"content_id": "2c54a044f54b4b488b9aec2a10ba3f37",`
   `"name": "70 | Peter Kimeswenger",`
   `"kind": "xamoomIntegrationApi#integrationItem"`
  `},`
  `{`
   `"languages": [`
    `"de"`
   `],`
   `"content_id": "e3dee36909dc47f4b47d3dd8da44b884",`
   `"name": "71 | The Talltones",`
   `"kind": "xamoomIntegrationApi#integrationItem"`
  `}, ...`
 `],`
 `"has_more": "True",`
 `"kind": "xamoomIntegrationApi#integration",`
 `"etag": "\"-Sz0z2JF6SOMAw484RyLf2SetjQ/t7hswK9yjMN1n0XYulTMsfss9hM\""`
`}`

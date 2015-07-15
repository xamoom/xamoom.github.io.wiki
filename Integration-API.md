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
`curl -X POST -d "{page_size:10}" -H "Content-Type: application/json" -H "Authorization:**YOUR-API-KEY**" https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/content_query `


# Methods
Query Content
HTTP Method: POST
API Key required: Yes

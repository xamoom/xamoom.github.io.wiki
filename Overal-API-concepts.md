All xamoom APIs follow the json:api convetions. These shared conventions, increase productivity, take advantage of generalized tooling. Before getting started with our APIs you should inform yourself about these conventions at the [jsonapi.org](http://jsonapi.org/).
After you've done that keep on reading of how the xamoom APIs are structured and how we implemented these conventions for different use cases.

# <a name="url_structure"></a>URL structure
All xamoom API calls work the same way and also the urls to access entities are structured using the same logic.
API-ENDPOINT-URL followed by the model you want to access. After that follows either a valid entity id and/or query paramters.

## Example
Getting a content entity by id via Integration API.

"GET https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/contents/A-VALID-CONTENT-ID"`

 * API-ENDPOINT-URL for Integration API -> https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/
 * followed by Model -> contents
 * and a valid content id.

# <a name="authentication"></a>Authentication
All API calls require a valid API key bound to an active system. The API key has to be sent in ** Apikey ** HTTP Header of each and every request.

## Example
`curl -X GET -H "Content-Type: application/json" -H "Apikey:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/integration/contents/A-VALID-CONTENT-ID"`

# Query filters
To filter in queries so called filters can be used as query paramters added to the request url in the following format:

"filter[FILTER-NAME]=FILTER-VALUE"`

Which filter can be used on which models is specified in the documentation of the API endpoint's model specification.

# Query sorts
To sort query results you can add a sort query paramters to the request url.

"sort=SORTEXPRESSION"`

You can also combine sort expressions like this:

"sort=SORTEXPRESSION1,SORTEXPRESSION2"`

To specify the sort direction of each sort expression you can add a '+' (ASC, default) or '-' (DESC) to each sort expression.

"sort=-SORTEXPRESSION1,+SORTEXPRESSION2"`

Which sort expressions can be used on which models is specified in the documentation of the API endpoint's model specification.

# <a name="errors"></a>Errors
All errors returned by the API are returned as json:api error objects. see -> [http://jsonapi.org/format/#error-objects](http://jsonapi.org/format/#error-objects)

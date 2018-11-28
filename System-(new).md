* Type: systems
* Path: /systems

System entities contain all information of the customer's system of the used API key. This means that you can only get the System of the API key you are using. You can not query for other systems.

* [Attributes](#attributes)
* [Relationships](#relationships)
* [Query Filters](#query_filters)
    * [Allowed Sort Expressions](#sort)
* [Example Content Response](#example)

## <a name="attributes"></a>Attributes
* **display-name** - (String) Localized name of this System
* **description** - (String) Localized description (excerpt) of this content
* **url** - (String) Url of the website of this System
* **language** - (String) the default language of this System (see -> [Available language](#avasilable languages)) TODO
* **web-client-url** - (String, optional) The url of the mobile xamoom web client. Only available if it exists.
* **is-demo** - (Bool) Indicates if this is a demo system or not.

## <a name="relationships"></a>Relationships
* **style** - (System) The realtionship to the styling information of this system. (see -> [SystemStyle](#SystemStyle)) TODO
* **setting** - (System) The realtionship to the settings information of this system. (see -> [Systemsetting](#Systemsetting)) TODO
* **menu** - (System) The realtionship to the menu configuration of this system. (see -> [Systemmenu](#Systemmenu)) TODO

## <a name="query_filters"></a>Queries
As mentioned you can not query for systems, but you use the query mechanism to get the system of your API key.
To do so query for System, using your API key as always, without any query parameters. This will return you a list with only one system in it, which of course is the only one you have access to. This is the preferred way of doing this, because you should never rely on Ids of any entity. Always use tags ore location identifiers to query for things, or in this case use an empty query.
**Example** `GET ../systems`

## <a name="example"></a>Example Content Response
```json
{
	"data": {
		"id": "123", 
		"type": "contents", 
		"attributes": {
			"language": "en", 
			"languages": ["de","en"], 
			"display-name": "My Test Page", 
			"description": "This is ther excerpt of this test page.", 
			"cover-image-url": "https://xamoom.com/wp-content/uploads/2017/03/x200.png", 
			"category": 49, 
			"tags": ["TEST","DEMO"], 
			"custom-meta": [
				{"key": "custome-field", "value": "custom value"},
				{"key": "custome-field-nr2", "value": "custom value number 2"}
			],
			"social-sharing-url": "https://please.share.this.url.com", 
			"created-at": "2016-12-11T19:19:38Z", 
			"updated-at": "2018-10-11T17:53:40Z",
			"meta-datetime-from": "2018-24-12T19:19:38Z", 
			"meta-datetime-to": "2018-26-12T17:53:40Z"
		}, 
		"relationships": {
			"blocks": {
					"data": [
						{"type": "contentblocks", "id": "789"},
						{"type": "contentblocks", "id": "7892"}
					]
			}, 
			"system": {
				"data": {
					"type": "systems", 
					"id": "456"
				}
			},
			"spot": {
				"data": {
					"type": "spots", 
					"id": "135"
				}
			},
			"related-spot": {
				"data": {
					"type": "spots", 
					"id": "246"
				}
			}
		}
	}, 
	"included": [
		{
			"id": "789", 
			"type": "contentblocks", 
			"attributes": {
				"block-type": 0, 
				"content-id": "None", 
				"content-list-sort-asc": false, 
				"content-list-tags": [], 
				"is-public": true, 
				"should-show-content-on-spotmap": false, 
				"spot-map-tags": [], 
				"text": "<p>This text can contain HTML.</p>", 
				"title": "This is a text block, because block-type == 0."
			}
		}, 
		{
			"id": "7892", 
			"type": "contentblocks", 
			"attributes": {
				"block-type": 6, 
				"content-id": "680", 
				"content-list-sort-asc": false, 
				"content-list-tags": [], 
				"is-public": true, 
				"should-show-content-on-spotmap": false, 
				"spot-map-tags": []
			}
		}
	]
}
```
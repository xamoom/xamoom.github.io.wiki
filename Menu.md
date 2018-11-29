* Type: menus
* Path: /menus

MEnu entities contain relationships to all menu items. These are all content (see CONTENT TODO) items to link to. You can only get the Menu of the System of the API key you are using. You can not query for Menus, just get yours by id. The id of your Menu can be found in the relationships of your System (see SYSTEM TODO). Do never hardcode this id, always get the system using your API key and get all ids you need from there.

* [Attributes](#attributes)
* [Relationships](#relationships)
* [Example Menu Response](#example)

## <a name="attributes"></a>Attributes
* **nearby-index** - (Int, optional) The position in the menu on which your frontend should show a menu item to get the user to a page that shows what is close to him. Use a Spot query (see SPOT TODO) with the user's location and a radius, sorted by distance, to get the content items attached to them. 

## <a name="relationships"></a>Relationships
* **items** - (Content) Sorted menu items - content items. A shortened version of these content items, with only the data needed for a menu, can also be found in the included part of this response object. (see -> [Content](#content)) TODO

## <a name="example"></a>Example Menu Response
```json
{
	"data": {
		"id": "309", 
		"type": "menus", 
		"attributes": {
			"nearby-index": 4
		}, 
		"relationships": {
			"items": {
				"data": [
						{
							"type": "contents", 
							"id": "123"
						}, 
						{
							"type": "contents", 
							"id": "456"
						}, 
					]
			}
		}
	}, 
	"included": [
			{
				"id": "123", 
				"type": "contents", 
				"attributes": {
					"category": 42, 
					"description": "This content is the first in the menu", 
					"display-name": "Welcome", 
					"language": "en"
				}
			}, 
			{
				"id": "456", 
				"type": "contents", 
				"attributes": {
					"category": 49, 
					"description": "This content is the second in the menu", 
					"display-name": "Some other content", 
					"language": "en"
				}
			}
	]
}
```
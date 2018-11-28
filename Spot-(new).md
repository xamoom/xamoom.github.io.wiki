* Type: spots
* Path: /spots

Spot entities contain all information of a spot in xamoom. They either identify an object or a physical location. Objects do not contain geographical coordinates.

* [Attributes](#attributes)
* [Relationships](#relationships)
* [Query Filters](#query_filters)
    * [Allowed Sort Expressions](#sort)
* [Example Content Response](#example)

## <a name="attributes"></a>Attributes
* **name** - (String) Localized name of this spot
* **description** - (String) Localized description of this spot
* **image** - (String, optional) Image url of this spot
* **category** - (Int, optional) category of this spot. (see -> [supported categories] TODO)
* **tags** - (Array<String>, optional) List of this spot's tags
* **custom-meta** - (Array<KeyValuePair>, optional) A language-independent list of Key-Value-Pairs with customer specific information about this object.
* **created-at** - (String, iso8601) ISO8601 formated date at which this content was created
* **updated-at** - (String, iso8601) ISO8601 formated date at which this content was updated

## <a name="relationships"></a>Relationships
* **system** - (System) The realtionship to the system this spot belongs to. (see -> [System](#system)) TODO
* **content** - (Content) The realtionship to the content attached to this spot. Only available if you query for spots, or a single spot by id, using the query paramter `include_content=true` (see -> [Content](#content)) TODO
* **markers** - (Marker) A list of all markers attached to this spot. Only available if you query for spots, or a single spot by id, using the query paramter `include_markers=true` (see -> [MArker](#marker)) TODO

## <a name="query_filters"></a>Query Filters
* **lat** - Latitude of center point for geofence search. Only works if radius and lon are also set. Example: `../spots?filter[lat]=46.14`
* **lon** - Longitude of center point for geofence search. Only works if radius and lat are also set. Example: `../spots?filter[lon]=14.112`
* **radius** - Radius in meters for geofence search. Only works if lat and lon are also set. Example: `../spots?filter[radius]=500`
* **name** - Fulltext search in names and tags. Example: `../spots?filter[name]=Awesome`
* **tags** - Search spots having given tags. Example: `../spots?filter[tags]=['tag1','tag2']`
* **moving** - Search spots that are objects without a location. Example: `../spots?filter[moving]=true`
* **content** - Search spots that have a certain content attached to them. Example: `../spots?filter[content]=123`
* **has-location** - Search spots depending if they have a geo location or not. This is important if you try to show a map. In this case you only want spot that have a geo location Example: `../spots?filter[has-location]=true`
* **created-from** - Search for spots that were created after given date (as ISO8601 date UTC). Example: `../spots?filter[created-from]=2017-05-25T17:26:01Z`
* **created-to** - Search for spots that were created before given date (as ISO8601 date UTC). Example: `../spots?filter[created-to]=2017-05-25T17:26:01Z`

### <a name="sort"></a>Allowed Sort Expressions
* **name** - Internal name of content entity. Example: `../spots?sort=name`
* **distance** - Distance in meters to the point given by filters lat and lon. Example: `../spots?sort=distance&filter[lat]=46.123&filter[lon]=14.567`
* **created-at** - Creation date. Example: `../spots?sort=created-at`
* **updated-at** - Last update date. Example: `../spots?sort=updated-at`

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
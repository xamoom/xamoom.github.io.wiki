* Type: contentblocks

ContentBlock entities represent a part of a page. They can have various different types with different data. A content block can be as simple as a text block, containing title and text, or as complex as a spotmap block, containing tags, which require the client to do a second API call to query for spots witrh this tags and then display a map with the spots retrieved by the second call.
Even though Contentblocks have an idea they can not be retrieved by id or any other query. You can only get contentblocks as part of a content response.

## Attributes
* **block_type** - (Int) Specifies which type of content this block contains. (see -> [block types] TODO)
* **public** - (Bool) If false, this contentblock should be ignored on not mobile platforms.
* **title** - (String) Localized title of this content block. Relevant for all block types except for 6. On block type 3 (image) this should be used as image caption.
* **text** - (String) Localized text of this content block. Only relevant for block type 0.
* **artists** - (String) Localized artist string of this content block. Only relevant for block type 1.
* **file_id** - (String) Url of the attached file (image, audio, ...). Only relevant for block type 1, 3, 5 and 8.
* **soundcloud_url** - (String) Url of the soundcloud page that should be used to show a soundcloud player here. Only relevant for block type 7.
* **link_type** - (Int) Defines which kind of link this link block contains. Only relevant for block type 4. (see -> [link types] TODO)
* **link_url** - (String) Url of this link block. Only relevant for block type 4.
* **download_type** - (Int) Defines which kind of file this download block contains. Only relevant for block type 8. (see -> [download types] TODO)
* **spot_map_tag** - (Array<String>) Tags used to query for the spots that should be shown on this map. Only relevant for block type 9.
* **content_list_tag** - (Array<String>) Tags used to query for the content items that should be shown here as a list. Only relevant for block type 11.
* **content_list_sort_asc** - (Bool) Specifies if the content list should be sorted asc or not. Only relevant for block type 11.
* **content_list_page_size** - (Int) Defines the page size for each page of the content list query. Only relevant for block type 11. 
* **scale_x** - (Int) Defines the with in percent, relative to the current device width for the image. Only relevant for block type 3. 
* **spot_map_show_content** - (Bool) Specifies if the spot map should show links to the content attached to each spot on the map. Only relevant for block type 9.
* **alt_text** - (String) Alt-Text for images. Only relevant for block type 3.
* **copyright_text** - (String) Copyright text for images. Only relevant for block type 3.

## Example Content Response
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
* Type: contents
* Path: /contents

Content entities contain all information of a page created in xamoom. Their content blocks are related entities and will only be included if you query for a content entity by id. Via the API you can only retrieves published content entities.
Contentblocks are devlivered in **included** with the same ids as in **relationships** of the content.

### Attributes
* **language** - (String) Language of this content
* **languages** - (Array<String>) List of languages this content is available in
* **display-name** - (String) Localized title of this content
* **description** - (String) Localized description (excerpt) of this content
* **cover-image-url** - (String, optional) Url of the content's cover image
* **category** - (Int, optional) category of this content. (see -> [supported categories] TODO)
* **tags** - (Array<String>, optional) List of this content's tags
* **custom-meta** - (Array<KeyValuePair>, optional) A language-independent list of Key-Value-Pairs with customer specific information about this object.
* **social-sharing-url** - (String, optional) A url that should be shared (for example via Social Media) instead of this one.
* **created-at** - (String, iso8601) ISO8601 formated date at which this content was created
* **updated-at** - (String, iso8601) ISO8601 formated date at which this content was updated
* **meta-datetime-from** - (String, iso8601) ISO8601 formated date which indicates when this content is relevant. This is mostly used for events.
* **meta-datetime-to** - (String, iso8601) ISO8601 formated date which indicates when this content is relevant. This is mostly used for events.

### Relationships
* **system** - (System) The system this spot belongs to. (see -> [System](#system)) TODO
* **blocks** - (Array<ContentBlock>) Not-Sorted List of ContentBlocks of this content. (see -> [ContentBlock](#contentblock)) TODO
* **spot** - (Spot, optional) The spot that was used to access this content. Only given if this content was found via geofencing. (see -> [Spot](#spot)) TODO
* **related-spot** - (Spot, optional) A spot that is somehow related to this content. Only given if the user has activated that feature and also uses it on this content item. (see -> [Spot](#spot)) TODO
    
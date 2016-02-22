The Consumer API is xamoom's core api for all enduser applications. This API is the one we use for our mobile SDKs and also for our mobile webclient. With this API you take full advantage of all xamoom location fatures as well as all content delivery mechanisms.
This API utilizes location identifiers, Markers, Spots and also Content to allow developers to build their custom apps or mobile web applications. In addition it also allows developers to retrieve information about the customer's system, like styling, menu configuration and so on.
Before starting to develop something using this API, please also read our [Overall API Concepts](https://github.com/xamoom/xamoom.github.io/wiki/Overall-API-concepts) to find out how our APIs work in general.

* [API Endpoint](#endpoints)
* [Example](#example)
* [Models](#models)
    * [Content](#content)
    * [Spot](#spot)
    * [System](#system)
    * [Menu](#menu)
    * [Style](#style)
    * [Settings](#settings)
* [Nested Models](#nestedmodels)
    * [ContentBlock](#contentblock)
    * [Marker](#marker)

# <a name="endpoints"></a>API Endpoint
`https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/consumer/`

# <a name="example"></a>Example
This example shows how to get a specific spot entity by id using the enduser api.

`curl -X GET -H "Content-Type: application/json" -H "Apikey:YOUR-API-KEY" "https://xamoom-api-dot-xamoom-cloud.appspot.com/_api/v2/consumer/spots/A-VALID-SPOT-ID"`

```json
{
  "data": {
    "relationships": {
      "system": {"data": {"type": "systems", "id": "6588702901927936"}}
    },
    "attributes": {
      "position-longitude": 13.8436816,
      "position-latitude": 46.6024891,
      "description": "",
      "name": "Spotname",
      "tags": ["tag1","tag2"]
    },
    "type": "spots",
    "id": "6588702901927936|5086698882990080"
  }
}
```

# <a name="models"></a>Models
## <a name="content"></a>Content
* Type: contents
* Path: /contents

Content entities contain all information of a page created in xamoom. Their content blocks are related entities and will only be included if you query for a content entity by id. Consumer API only retrieves published content entities.

### Attributes
* **language** - (String) Language of this content (see -> [supported languages](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Languages))
* **display-name** - (String) Localized title of this content.
* **description** - (String) Localized description (excerpt) of this content.
* **cover-image-url** - (String, optional) Url of the content's cover image.
* **category** - (Int, optional) category of this content. (see -> [supported categories](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Categories))
* **tags** - (Array<String>, optional) List of this content's tags.

### Relationships
* **blocks** - (Array<ContentBlock>) Sorted List of ContentBlocks of this content. (see -> [ContentBlock](#contentblock))
* **system** - (System) The system this spot belongs to. (see -> [System](#system))
* **spot** - (Spot, optional) The spot that was used to access this content. Only given if this content was found via geofencing. (see -> [Spot](#spot))

### Allowed HTTP Methods
####GET
**Allowed Query Filters:**
* **location-identifier** - Query for a content that is currently assigned to a spot via a marker's location-identifier. `../contents?filter[location-identifier]=asd345`
* **lat** - Latitude of center point for geofence search. Example: `../spots?filter[lat]=46.14`
* **lon** - Longitude of center point for geofence search. Example: `../spots?filter[lon]=14.112`
* **name** - Fulltext search in names and tags. Example: `../contents?filter[name]=Awesome`
* **tags** - Search content items having given tags. Example: `../contents?filter[tags]=['tag1','tag2']`

**Allowed Sort Expressions:**
* **name** - Internal name of content entity. Example: `../contents?sort=name`

## <a name="spot"></a>Spot
* Type: spots
* Path: /spots

Spot entities represent spots created in xamoom with all their information. Consumer API only retrieves active spots.

### Attributes
* **name** - (String) Localized name of this spot.
* **description** - (String)  Localized description of this spot.
* **position-latitude** - (Float) Latitude of this spot.
* **position-longitude** - (Float) Longitude of this spot.
* **image** - (String, optional) Url of the spot's image.
* **category** - (Int, optional) category of this spot. (see -> [supported categories](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Categories))
* **tags** - (Array<String>) This spot's tags.

### Relationships
* **content** - (Content) The content assigned to this spot right now. Only present if query parameter 'include_content=true' is present. (see -> [Content](#content))
* **markers** - (Array<Marker>) All markers assigned to this spot right now. Only present if query parameter 'include_markers=true' is present. (see -> [Marker](#marker))
* **system** - (System) The system this spot belongs to. (see -> [System](#system))

### Allowed HTTP Methods
####GET
**Allowed Query Filters:**
* **lat** - Latitude of center point for geofence search. Example: `../spots?filter[lat]=46.14`
* **lon** - Longitude of center point for geofence search. Example: `../spots?filter[lon]=14.112`

**Allowed Sort Expressions:**
* **name** - Internal name of spot entity. Example: `../spots?sort=name`
* **distance** - Distance to given geopoint. Requires lat and lon filters to be set. Example: `../spots?sort=distance`

## <a name="system"></a>System
* Type: systems
* Path: /systems

System entities represent the customer system created in xamoom with all its information. Consumer API only retrieves the system associated with the given API Key.

### Attributes
* **display-name** - (String) Localized name of this spot.
* **url** - (String)  Base URL of this system.
* **is-demo** - (Bool) Indicates if this is a demo system or not.

### Relationships
* **style** - (Style) The system's style information. (see -> [Style](#style))
* **settings** - (Settings) The system's settings. (see -> [Settings](#settings))
* **menu** - (Menu) The system's menu configuration. (see -> [Menu](#menu))

### Allowed HTTP Methods
####GET
Because you can only retrieve the system of the given API Key, you can simply query without query parameters to get the system.

## <a name="menu"></a>Menu
* Type: menus
* Path: /menus

You can only retrieve the menu configuration of the system of the given API Key.

### Relationships
* **items** - (Content) Every menu item points to a content. (see -> [Content](#content))

### Allowed HTTP Methods
####GET
Because you can only retrieve the menu of the system of the given API Key, you can only get the style via id, as given in the menu relationship of your system. So query for system first and use the relationships to get the menu.

## <a name="style"></a>Style
* Type: styles
* Path: /styles

You can only retrieve the style configuration of the system of the given API Key.

### Attributes
* **foreground-color** - (String) HEX foreground color.
* **background-color** - (String) HEX background color.
* **highlight-color** - (String) HEX highlight color.
* **chrome-header-color** - (String, optional) HEX Chrome header color.
* **icon** - (String, optional) base64 encoded system icon.
* **map-pin** - (String, optional) base64 encoded custom map pin.

### Allowed HTTP Methods
####GET
Because you can only retrieve the style of the system of the given API Key, you can only get the menu via id, as given in the style relationship of your system. So query for system first and use the relationships to get the style.

## <a name="settings"></a>Settings
* Type: settings
* Path: /settings

You can only retrieve the settings configuration of the system of the given API Key.

### Attributes
* **app-id-google-play** - (String) Google Play App id associated with this system.
* **app-id-itunes** - (String) Itunes App id associated with this system.

### Allowed HTTP Methods
####GET
Because you can only retrieve the settings of the system of the given API Key, you can only get the settings via id, as given in the settings relationship of your system. So query for system first and use the relationships to get the settings.

# <a name="nestedmodels"></a>Nested Models
You can NOT query or retrieve these entities alone. You will only get them as nested and included relationships in other entities.

## <a name="contentblock"></a>ContentBlock
* Type: **contentblocks**

ContentBlocks are the actual content of a content entity. They contain different properties to indicate what this block should look link-type
and which information it should contain. Integration API only serves content blocks that are "public" (mobile exclusive = false). You will retrieve them as included entities, if you get a content entity by id, but not in queries.  The list of content blocks included is already sorted the way the content creator wants them to be. There are several different content block types with different properties. To see which are available and what the are used for see [supported content block types](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Content-Block-Types).

### Attributes
* **block-type** - (Int) Indicates the type of this block.
* **is-public** - (bool) Always true on Integration API.
* **title** - (String, optional) Title property of this block. Could be set for all block types.
* **text** - (String, optional) Text property of this block. Only on block types TEXT, LINK & DOWNLOAD
* **artists** - (String, optional) Artist property of this block. Only on block types AUDIO & EBOOK
* **file-id** - (String, optional) Url to a file associated with this block. Only on block types AUDIO, IMAGE, DOWNLOAD & EBOOK
* **soundcloud-url** - (String, optional) Url to a soundcloud audio page. Only on block type SOUNDCLOUD
* **link-type** - (Int, optional) Indicates the link type of this block. Only on block type LINK (see -> [supported link types](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Link-Types))
* **link-url** - (String, optional) Url to an external website. Only on block types IMAGE & LINK
* **content-id** - (String, optional) Id of another xamoom content entity associated with this block. Only on block type CONTENT
* **download-type** - (Int, optional) Indicates the download type of this block. Only on block type DOWNLOAD [supported download types](https://github.com/xamoom/xamoom.github.io/wiki/Supported-Download-Types))
* **spot-map-tags** - (Array<String>, optional) Tags associated to a specific spot map used to query for spots with these tag to show a spot map. Only on block type SPOTMAP
* **scale-x** - (Float, optional) Used to specify how much an image should be scaled horizontally. Only on block type IMAGE
* **video-url** - (String, optional) Url to an external video. Either to a file, a Youtube Video or a Vimeo Video. If this points to youtube or vimeo, id has to be extracted from the url to show a player playing that video. Only on block types VIDEO
* **show-content-on-spotmap** - (bool, optional) Indicates if links to content should be shown on the spots on the map or not. Use "include_content=true" in spot query to get the spot<->content relation in query if this is set to true. Only on block type SPOTMAP
* **alt-text** - (String, optional) Alternative text for images. Only on block type IMAGE

## <a name="marker"></a>Marker
* Type: **markers**

This is a very special entity. It represents markers assigned to certain spots. You will only get them as included relationships in spot queries if you set the query parameter "include_markers=true". This is useful to save spots including their markers and content to an offline storage. ONLY use that for that purpose!

### Attributes
* **qr** - (String) QR location identifier.
* **nfc** - (String) NFC location identifier.
* **ibacon-region-uid** - (String, optional) iBeacon region uid of a ibeacon location identifier.
* **ibacon-major** - (String, optional) iBeacon major of a ibeacon location identifier.
* **ibacon-minor** - (String, optional) iBeacon minor of a ibeacon location identifier.
* **eddystone-url** - (String, optional) Eddystone URL of a Eddystone location identifier.

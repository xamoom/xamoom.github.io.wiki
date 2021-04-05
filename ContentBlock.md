* Type: contentblocks

ContentBlock entities represent a part of a page. They can have various different types with different data. A content block can be as simple as a text block, containing title and text, or as complex as a spotmap block, containing tags, which require the client to do a second API call to query for spots witrh this tags and then display a map with the spots retrieved by the second call.
Even though Contentblocks have an idea they can not be retrieved by id or any other query. You can only get contentblocks as part of a content response.

* [Attributes](#attributes)
* [Block Types](#block_types)
* [Link Types](#link_types)
* [Download Types](#download_types)
* [Example Content Response](#example)

## <a name="attributes"></a>Attributes
* **block-type** - (Int) Specifies which type of content this block contains. (see -> [Block Types](#block_types))
* **is-public** - (Bool) If false, this contentblock should be ignored on not mobile platforms.
* **title** - (String) Localized title of this content block. Relevant for all block types except for 6. On block type 3 (image) this should be used as image caption.
* **text** - (String) Localized text of this content block. Only relevant for block type 0.
* **artists** - (String) Localized artist string of this content block. Only relevant for block type 1.
* **file-id** - (String) Url of the attached file (image, audio, ...). Only relevant for block type 1, 3, 5 and 8.
* **soundcloud-url** - (String) Url of the soundcloud page that should be used to show a soundcloud player here. Only relevant for block type 7.
* **link-type** - (Int) Defines which kind of link this link block contains. Only relevant for block type 4. (see -> [Link Types](#link_types))
* **link-url** - (String) Url of this link block. Only relevant for block type 3 and 4.
* **content-id** - (String) Content ID of the referenced content
* **download-type** - (Int) Defines which kind of file this download block contains. Only relevant for block type 8. (see -> [Download Types](#download_types))
* **spot-map-tags** - (Array<String>) Tags used to query for the spots that should be shown on this map. Only relevant for block type 9.
* **content-list-tags** - (Array<String>) Tags used to query for the content items that should be shown here as a list. Only relevant for block type 11.
* **content-list-sort-asc** - (Bool) Specifies if the content list should be sorted asc or not. Only relevant for block type 11.
* **content-list-page-size** - (Int) Defines the page size for each page of the content list query. Only relevant for block type 11. 
* **scale-x** - (Int) Defines the width in percent, relative to the current device width for the image. Only relevant for block type 3. 
* **video-url** - (String) Url of the video to show here. Only relevant for block type 2.
* **should-show-content-on-spotmap** - (Bool) Specifies if the spot map should show links to the content attached to each spot on the map. Only relevant for block type 9.
* **alt-text** - (String) Alt-Text for images. Only relevant for block type 3.
* **copyright** - (String) Copyright text for images. Only relevant for block type 3.
* **show-elevation** - (Bool) If true, the elevation graph will be displayed in this contentblock. Only relevant for block type 14.

## <a name="block_types"></a>Block Types
### 0 - Text
A simple text block. Containing a title, which is something like a headline in most cases, and text, which can contain simple html.
### 1 - Audio
This block should always be implemented as a native audio player, prepared to played on single file from a url (file-id). It also has a text, which contains the name or a description of the audio file and a text "artists", which contains the artist of this track.
### 2 - Video
This block contains a url in the "video-url" field, which can either point to Youtube, Vimeo or directly to a video file. For all of these cases the UI has to implement a player showing the video depending on its source. It also has a title, which is used to describe the video.
### 3 - Image
This block contains the url of an image in the "file_id" field. It also has a "title", which is used as image caption, an "alt-text", which of course is used as alt-text for this image, a "link-url", which is used to redirect the user to a specific url, if the image is clicked, a "copyright", which contains the copyright information for this image and also a filed "scale-x", which defines the width in percent, relative to the current device width, for the image.
### 4 - Link
This block contains a url in the "link-url" field, which is the target of this link. It also contains a "title" and "text", which are used to describe this link and also a "link_type", which defines what kind of link this is. (see -> [Link Types](#link_types))
### 5 - Ebook
This block contains the url of a PDF, Ebup or Mobi file in the "file-id" field. This file should be downloaded to the user's device, if he interacts with the content block.  It also contains a "title" and "text", which are used to describe this ebook.
### 6 - Content
This block contains the id of a referenced content (page) in the field "content-id". This block is used to navigate from one content item to another. To show informations like the title or the cover image of the referenced content in this content block, you need to retrieve this content item by id. Please always use the right x-reason header (see -> [Setting Content Request Reasons](https://github.com/xamoom/xamoom.github.io/wiki/Content-Request-Reasons)) when getting a content for reasons like this.
### 7 - Soundcloud
This block contains the url of the soundcloud page that should be used to show a soundcloud player here.  It also contains a "title", which is used to describe this soundcloud track.
### 8 - Download
This block contains the url of a vCard or iCal file in the "file-id" field. This file should be downloaded to the user's device, if he interacts with the content block.  It also contains a "title" and "text", which are used to describe this download as well as a "download-type" (see -> [Download Types](#download_types)), which is used to show the user what kind of file this is.
### 9 - Spotmap
This block is used to show the user a map of spots. It is totally up to you, which kind of map you use to do so. The block contains a field "spot-map-tags", which contains the tags you need to query for spots (see -> [Spot](https://github.com/xamoom/xamoom.github.io/wiki/Spot)). The result of this query are the spots, which you should display on this map. Keep in mind that the result of this query can have several pages, which means you have to keep loading spots until you got all of them.
This content block also contains a title, which is used to describe this map, and the "should-show-content-on-spotmap" flag, which if true, indicates, that you should also display information about and maybe a way to get to the content that is attached to each spot on the map.
### 10 - Include
You will never receive this kind of content block via this API. Instead you will any other content blocks of a referenced content item at this position. So just ignore it, you will simply get content blocks here like they were a part of this page.
### 11 - Content List
This block is used to show a list of references to other content items. It works similar to the Spot Map block. It contains tags in the "content-list-tags" field, which you need to query for content (see -> [Content](https://github.com/xamoom/xamoom.github.io/wiki/Content)) and show them as a list at this position. It also contains a field "content-list-page-size", which defines the page size for your query and a flag "content-list-sort-asc", which indicates if it should be sorted ASC or DESC. This also means that you should let the user manually load the next page, using something like a "load more" button until the query has returned all results.
### 12 - Gallery
This block is used to show content blocks of a referenced content as horizontal scrolling list. It contains a content ID in the "content-id" field, which you need to query for content (see -> [Content](https://github.com/xamoom/xamoom.github.io/wiki/Content)) and show all the content blocks of this content item. You should only show image, video, audio and text blocks.
### 14 - GPX Track
This block is used to show a map with a gpx or geojson track embedded inside. It also contains the spotmap functionality as described above and two more fields: string "file-id", where you can find the coordinates of the track, and boolean "show-elevation". If "show-elevation" is true, an elevation graph will be displayed below the map.
### 15 - Form
This block is used to show the forms. The form will be displayed only if the Settings param "is-forms-active" is true. Forms are presented as Webview and its URL looks like this: ${host}/gfembed/?f=${form-id}. ${host} could be obtained from Settings variable named "forms-base-url" and ${form-id} could be found in contentblock param "text". For now, for the SDK users, it is necessary to manually put new String param "forms-base-url" and boolean "is-form-active" to Android Shared Preferences(can be obtained from Settings) and SDK will use these params. Also this block put a new boolean variable to Android Shared Preferences named "reload_content_from_sdk" with value false. It is needed in order to say the app that page should not be reloaded. Should be handled by SDK users.

## <a name="link_types"></a>Link Types
### 0 - Facebook
Indicates that link points to Facebook. Style it accordingly.
### 1 - Twitter
Indicates that link points to Twitter. Style it accordingly.
### 2 - Web
Indicates that link points to a common web site. Style it accordingly.
### 3 - Shopping
Indicates that link points to a web shop. Style it accordingly.
### 4 - Wikipedia
Indicates that link points to Wikipedia. Style it accordingly.
### 5 - LinkedIn
Indicates that link points to LinkedIn. Style it accordingly.
### 6 - Flickr
Indicates that link points to Flickr. Style it accordingly.
### 7 - Soundcloud
Indicates that link points to Soundcloud. Style it accordingly.
### 8 - iTunes
Indicates that link points to iTunes. Style it accordingly.
### 9 - Youtube
Indicates that link points to Youtube. Style it accordingly.
### 10 - Google Plus
Indicates that link points to Google Plus. Style it accordingly. (or ignore it, since it isn't really a thing anymore, ...)
### 11 - Telephone
Indicates that link contains a telephone number link. Style it accordingly and try to use it to open a dialer if possible (example: tel:12345).
### 12 - Email
Indicates that link contains an email link. Style it accordingly and try to use it to open an email app if possible (example: mailto:me@youknow.com).
### 13 - Spotify
Indicates that link points to Spotify. Style it accordingly.
### 14 - Google Maps
Indicates that link points to Google Maps. Style it accordingly.
### 15 - iTunes App
Indicates that link points to an App in the iOS App Store. Style it accordingly.
### 16 - Google Play
Indicates that link points to an App in the Android Google Play Store. Style it accordingly.
### 17 - Windows Store
Indicates that link points to an App in the Windows App Store. Style it accordingly.
### 18 - Instagram
Indicates that link points to Instagram. Style it accordingly.
### 19 - SMS
Indicates that link contains a sms link. Style it accordingly and try to use it to open a messaging app if possible (example: sms:12345).
### 20 - WhatsApp
Indicates that link points to whatsapp. Style it accordingly.

## <a name="download_types"></a>Download Types
### 0 - VCF
Indicates that this file is a vCard. Style it accordingly.
### 1 - iCal
Indicates that this file is an iCal file. Style it accordingly.
### 2 - GPX
Indicates that this file is a GPX file. Style it accordingly.

## <a name="example"></a> Example ContentBlock Response
(see -> [Content](https://github.com/xamoom/xamoom.github.io/wiki/Content))
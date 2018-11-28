* Type: contentblocks

ContentBlock entities represent a part of a page. They can have various different types with different data. A content block can be as simple as a text block, containing title and text, or as complex as a spotmap block, containing tags, which require the client to do a second API call to query for spots witrh this tags and then display a map with the spots retrieved by the second call.
Even though Contentblocks have an idea they can not be retrieved by id or any other query. You can only get contentblocks as part of a content response.

* [Attributes](#attributes)
* [Block Types](#block_types)
* [Example Content Response](#example)

## <a name="attributes"></a>Attributes
* **block_type** - (Int) Specifies which type of content this block contains. (see -> [block types] TODO)
* **public** - (Bool) If false, this contentblock should be ignored on not mobile platforms.
* **title** - (String) Localized title of this content block. Relevant for all block types except for 6. On block type 3 (image) this should be used as image caption.
* **text** - (String) Localized text of this content block. Only relevant for block type 0.
* **artists** - (String) Localized artist string of this content block. Only relevant for block type 1.
* **file_id** - (String) Url of the attached file (image, audio, ...). Only relevant for block type 1, 3, 5 and 8.
* **soundcloud_url** - (String) Url of the soundcloud page that should be used to show a soundcloud player here. Only relevant for block type 7.
* **link_type** - (Int) Defines which kind of link this link block contains. Only relevant for block type 4. (see -> [link types] TODO)
* **link_url** - (String) Url of this link block. Only relevant for block type 3 and 4.
* **download_type** - (Int) Defines which kind of file this download block contains. Only relevant for block type 8. (see -> [download types] TODO)
* **spot_map_tag** - (Array<String>) Tags used to query for the spots that should be shown on this map. Only relevant for block type 9.
* **content_list_tag** - (Array<String>) Tags used to query for the content items that should be shown here as a list. Only relevant for block type 11.
* **content_list_sort_asc** - (Bool) Specifies if the content list should be sorted asc or not. Only relevant for block type 11.
* **content_list_page_size** - (Int) Defines the page size for each page of the content list query. Only relevant for block type 11. 
* **scale_x** - (Int) Defines the width in percent, relative to the current device width for the image. Only relevant for block type 3. 
* **spot_map_show_content** - (Bool) Specifies if the spot map should show links to the content attached to each spot on the map. Only relevant for block type 9.
* **alt_text** - (String) Alt-Text for images. Only relevant for block type 3.
* **copyright_text** - (String) Copyright text for images. Only relevant for block type 3.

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
This block contains a url in the "link-url" field, which is the target of this link. It also contains a "title" and "text", which are used to describe this link and also a "link_type", which defines what kind of link this is. (see -> [link types] TODO)
### 5 - Ebook
This block contains the url of a PDF, Ebup or Mobi file in the "file_id" field. This file should be downloaded to the user's device, if he interacts with the content block.  It also contains a "title" and "text", which are used to describe this ebook.
### 6 - Content
This block contains the id of a referenced content (page) in the field "content-id". This block is used to navigate from one content item to another. To show informations like the title or the cover image of the referenced content in this content block, you need to retrieve this content item by id. Please always use the right x-reason header (see -> [reasons] TODO) when getting a content for reasons like this.
### 7 - Soundcloud
This block contains the url of the soundcloud page that should be used to show a soundcloud player here.  It also contains a "title", which is used to describe this soundcloud track.


## <a name="example"></a> Example ContentBlock Response
(see -> [content] TODO)
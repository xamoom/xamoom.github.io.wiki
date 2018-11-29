**This is very important!** Please always use the right content reason on every request, in which you are retrieving a Contet item (see content TODO). If we detect solutions that do not do this, we will **deactivate** them, because this would pollute the Analytics data of this customer and that is a bad thing.

## How it works
Every time you get a content by id - *THIS DOES NOT APPLY TO QUERIES* - you have to specify why you are doing this. In other words, the backend needs to know what you are going to do with this content. The good news is, that this is very easy to do. You just have to set the correct value of the ´X-Reason´ header on the request.

### Example
`curl -X GET -H "Content-Type: application/json" -H "Apikey:YOUR-API-KEY" -H 'X-Reason: 3' "https://xamoom-217413.appspot.com/consumer/contents?id=A-VALID-CONTENT-ID&lang=de"`

## Available Reasons and when to use them
* **0** - Use this if you query for a content by id to show it in full in an app or mobile web client.
* **1** - Use this if you query for a content by by location identifier (like a QR id) to show it in full in an app or mobile web client.
* **2** - Use this if you query for a content by id to show it in full in another website. The Wordpress plugin, which is used to integrate content from the xamoom CMS into other websites uses this one on every request, for example.

""" DatapointTypeLinkedContentRequest indicates that this datapoint
was created by an enduser showing information about a content to link to it. """
DatapointTypeLinkedContentRequest = 3

""" DatapointTypeNotificationContentRequest indicates that this datapoint
was created by an enduser showing information about a content to show a notification. """
DatapointTypeNotificationContentRequest = 4

""" DatapointTypeNotificationContentRequest indicates that this datapoint
was created by an enduser showing information about a content opened via notification or from beacon list. """
DatapointTypeNotificationOpenContentRequest = 5

""" DatapointTypeBeaconShowContentRequest indicates that this datapoint
was created by an enduser showing information about a content to show it in beacon list. """
DatapointTypeBeaconShowContentRequest = 6

""" DatapointTypeSaveOfflineContentRequest indicates that this datapoint
was created by an enduser getting information about a content to store it offline. """
DatapointTypeSaveOfflineContentRequest = 7

""" DatapointTypeMenuContentRequest indicates that this datapoint
was created by an enduser showing information about a content to show it in menu. """
DatapointTypeMenuContentRequest = 8

""" DatapointTypeSeenAtLocation indicates that this datapoint
was created by an enduser that was seen at a location (not spot related - geo only). """
DatapointTypeSeenAtLocation = 9

""" DatapointTypeSeenAtSpot indicates that this datapoint
was created by an enduser that was seen at a spot (spot related - not a content call). """
DatapointTypeSeenAtSpot = 10

""" DatapointTypeEddystoneNotification indicates that this datapoint
was created by an enduser that received a notification, because of an eddystone. """
DatapointTypeEddystoneNotification = 11

""" DatapointTypeFacebookSharePreview indicates that this datapoint
was created by  facebook bot that created a preview, because the url was shared. """
DatapointTypeFacebookSharePreview = 12

""" DatapointTypeSearchEngineCrawler indicates that this datapoint
was created by a search engine crawler bot. """
DatapointTypeSearchEngineCrawler = 13

""" DatapointTypeUnknowRobotUserAgent indicates that this datapoint
was created by accessing /robot from an unexpected source. """
DatapointTypeUnknowRobotUserAgent = 14

""" DatapointTypeWhatsappSharePreview indicates that this datapoint
was created by  WhatsApp bot that created a preview, because the url was shared. """
DatapointTypeWhatsappSharePreview = 15

""" DatapointTypeSkypeSharePreview indicates that this datapoint
was created by  Skype bot that created a preview, because the url was shared. """
DatapointTypeSkypeSharePreview = 16

""" DatapointTypeSlackSharePreview indicates that this datapoint
was created by  Slack bot that created a preview, because the url was shared. """
DatapointTypeSlackSharePreview = 17

""" DatapointTypeLinkedInSharePreview indicates that this datapoint
was created by  LinkedIn bot that created a preview, because the url was shared. """
DatapointTypeLinkedInSharePreview = 18

""" DatapointTypeTelegramSharePreview indicates that this datapoint
was created by  Telegram bot that created a preview, because the url was shared. """
DatapointTypeTelegramSharePreview = 19

""" DatapointTypeTwitterSharePreview indicates that this datapoint
was created by  Twitter bot that created a preview, because the url was shared. """
DatapointTypeTwitterSharePreview = 20

""" DatapointTypeAmazonAlexaContentRequest indicates that this datapoint
was created by an Amazon Alexa Skill that requested a Content """
DatapointTypeAmazonAlexaContentRequest = 21
The Integration API can be used to integrate content managed in xamoom into other Content Management Systems, Websites or even Apps. It does not use location identifiers, Markers or Spots. This API is purely designed to retrieve Content.
This API is for example everything we use for our xamoom Wordpress Plugin, which allows customers to include Content managed in xamoom into Wordpress based websites keeping full SEO functionality and also automatically synchronizing all changes made in xamoom to the corresponding page in Wordpress. 

# Endpoints
Production: 
`https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/`

Demo: 
`https://xamoom-api-dot-xamoom-cloud-demo.appspot.com/_ah/api/xamoomIntegrationApi/v1/`

# Authentication
All methods of this API require a valid API key bound to an active system, either on production or demo environment. The API key has to send in ** Authentication ** HTTP Header as plain text.

## Example
`curl -X POST -d "{page_size:10}" -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/content_query`


# Methods
## Query Content
HTTP Method: POST
Path: content_query

### Parameters
**ft_query** - _String (optional)_ - A full text search query to search for certain Content items by name.

**cursor** - _String (optional)_ - The cursor of the current result page. Leave empty for a new search to get page number one.

**page_size** - _Integer (optional, defaults to 10)_

**sort_direction** - _String (optional)_ - Either ASC or DESC

### Response
The response of this method is a JSON Object containing an Array of Content objects containing only their basic information as well as an indicator if there are more pages to load for this query and also the cursor id to get the next page of results.
Each Content item contains its name, as specified in xamoom, its content_id, which is needed to retrieve the full content and a list of languages this content contains.

```json
{
 "has_more": "True",
 "cursor": "278843dd45d34b6f806a861f15ff4c4f",
 "items": [
  {
   "languages": [
    "de"
   ],
   "content_id": "abccontentid",
   "name": "Content One",
   "kind": "xamoomIntegrationApi#integrationItem"
  },
  {
   "languages": [
    "de"
   ],
   "content_id": "xyzcontentid",
   "name": "Content Two",
   "kind": "xamoomIntegrationApi#integrationItem"
  }
 ],
 "kind": "xamoomIntegrationApi#integration",
 "etag": "\"-Sz0z2JF6SOMAw484RyLf2SetjQ/t7hswK9yjMN1n0XYulTMsfss9hM\""
}
```

Example
Query the first page, containing max 5 items, of Content items having an name that contains "foo".

`curl -X POST -d "{page_size:5,ft_query:foo}" -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/content_query`

Query the next page of the same query using the cursor that we got in the last response. It is important that you use exactly the same paramters than you used for the first page and just add the cursor parameter.

`curl -X POST -d "{page_size:5,ft_query:foo,cursor:278843dd45d34b6f806a861f15ff4c4f}" -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/content_query`

To get the next page just replace the cursor id with the one you got from the second response and so as long as has_more in the response is "True".

## Get Content by Id
HTTP Method: POST
Path: get_content_by_content_id

### Parameters
**content id** - _String_ - A valid content id
**language** - _String_ - The desired language as two-letter shortcode. (examples: de, en, ...)

### Response
The response of this method is a JSON Object containing an Array of Content objects containing only their basic information as well as an indicator if there are more pages to load for this query and also the cursor id to get the next page of results.
Each Content item contains its name, as specified in xamoom, its content_id, which is needed to retrieve the full content and a list of languages this content contains.

```json
{
 "description": "Nix für Schwachmatiker: Andrea Nageles Zweitling \"Tod auf dem Kreuzbergl\" legt gnadenlos seelische Abgründe frei. Premierenlesung kommende Woche in Klagenfurt!",
 "title": "79 | Andrea Nagele | Tod auf dem Kreuzbergl",
 "system_id": "6588702901927936",
 "content_blocks": [
  {
   "text": "\u003cp\u003e\u003cspan style=\"font-weight: bold;\"\u003eAndrea Nagele\u003c/span\u003e&nbsp;hat es eben mit den seelischen Abgründen. Ihre Dissertation widmete sie dem „Schweigen der Lämmer“. Als Psychotherapeutin dringt sie vermutlich&nbsp; regelmäßig in die dunklen Nischen von Zeitgenossen vor. Und auch als Krimiautorin ist sie vom Hihihi-Tralala so mancher Regionalkrimis ziemlich weit entfernt. Obwohl sie ihre Gewaltverbrechen in ihrer Heimatstadt ansiedelt, \"weil ich ja hier lebe und daher alles gut beschreiben kann. Dennoch mag ich es, wenn sich in Krimis das Grauen aus dem ganz normalen Alltag entwickelt“, sagt die Klagenfurterin.\u003c/p\u003e\u003cp\u003eSie schreibt nicht nur Krimis, sondern liest sie auch leidenschaftlich gerne. „Am liebsten von amerikanischen und englischen Autorinnen“, meint Nagele. Der Wunsch, selbst Bücher zu schreiben, bestand schon lange. „Meine Mutter und Großmutter lasen mir früher immer romantische Thriller vor. Seit damals wollte ich selbst Autorin werden.“ Im Vorjahr wurde dieses Ansinnen Wirklichkeit, mit Nageles Krimi-Erstling&nbsp;\u003ca href=\"http://www.emons-verlag.de/programm/tod-am-woerthersee\" data-mce-href=\"http://www.emons-verlag.de/programm/tod-am-woerthersee\"\u003e„Tod am Wörthersee.“\u003c/a\u003e&nbsp;Und nun, Ende Februar, folgte der zweite Streich.\u003cbr\u003e\u003c/p\u003e",
   "public": "True",
   "content_block_type": "0"
  },
  {
   "public": "True",
   "content_block_type": "3",
   "file_id": "https://storage.googleapis.com/xamoom-files/ed3b78bc165f457684b8a59dac5e8a84.jpg"
  },
  {
   "text": "\u003cp\u003e\u003cspan style=\"font-weight: bold;\"\u003e„Tod auf dem Kreuzbergl“\u003c/span\u003e ist das pingeborg-E-Book der Woche. Die Handlung ist, wie zu vermuten war, nichts für zart Besaitete - ein Vermisstenfall, der droht, zu einer Hexenjagd auszuarten: In Klagenfurt verschwindet ein junges Mädchen spurlos, nur wenige Stunden nachdem ein wegen Kindsmordes verurteilter Mann aus der Haft entlassen wurde. Ein weiteres Kind wird vermisst, und ein Wettlauf gegen die Zeit beginnt. Die zwölfjährige Kathi kennt beide Mädchen – ist sie das nächste Opfer?\u003cbr\u003e\u003c/p\u003e",
   "public": "True",
   "content_block_type": "0"
  },
  {
   "public": "True",
   "content_block_type": "3",
   "file_id": "https://storage.googleapis.com/xamoom-files/5fc4541a683a40aaaf731fe04aa326d8.jpg"
  },
  {
   "text": "\u003cp\u003eNagele verspricht&nbsp;eine „sehr tragische, bedrohliche Atmosphäre, aus der der Roman seine Spannung bezieht und den Leser vereinnahmt.“ Wer’s vorab abtesten will, bitte! Am kommenden Mittwoch, 11. März, gibt’s die Premierenlesung der Autorin in der Klagenfurter&nbsp;\u003ca href=\"http://www.heyn.at/menu/veranstaltungen?cid=999\" data-mce-href=\"http://www.heyn.at/menu/veranstaltungen?cid=999\"\u003eBuchhandlung Heyn\u003c/a\u003e&nbsp;(19 Uhr). Erschienen bei&nbsp;\u003ca href=\"http://www.emons-verlag.de/\" data-mce-href=\"http://www.emons-verlag.de/\"\u003eEmons\u003c/a\u003e, erhältlich im gut sortierten Buchhandel um 10,20 Euro.\u003cbr\u003e\u003c/p\u003e",
   "public": "True",
   "content_block_type": "0"
  }
 ],
 "system_style": {
  "fg_color": "#444444",
  "bg_color": "#f5f5f5",
  "hl_color": "#719430",
  "ch_color": "#ffee00",
  "custom_marker": "ZGF0YTppbWFnZS9wbmc7YmFzZTY0LGlWQk9SdzBLR2dvQUFBQU5TVWhFVWdBQUFDZ0FBQUFvQ0FZQUFBQ00vcmh0QUFBQUdYUkZXSFJUYjJaMGQyRnlaUUJCWkc5aVpTQkpiV0ZuWlZKbFlXUjVjY2xsUEFBQUFxdEpSRUZVZU5yTW1MR0tGRUVRaG12UEI5aEI3MVFNeEFkUUdERXdVSEFDQTQyOHdBdU9DeHdURVV3Mk0vUWkwOFZBTUZzRHdmQlF3WFQzUUFNRDJRVWZZQmNNUmU5OGdySC91UjZZRzdxNnFudDc3eXdvZG1HcnE3L3BudjZyZW5zVWI1bnh3bmhlM0tZN0crZU8vL2pyTjlIa0MrMmJyelBqRStPSGRFSldYTHBJbzNLYnFyMTNWRlYvL0k0WXhHS01mYUNWMlpVTDUybHY5emxWQjNNWnJPc1lnN0hJZ1Z5cDRjcXRCM1FRQStZQ1JTN2tUQVczTzNxOVBGalhrUk81cGNuUEtPQmVtSGNvdWVYWHpENWZwdUxEWityWlF4UnNtOE9YN3FlZjdsTTFlS3BmTGNSaWpPczN6SUc1Z2lVRTd3a0hsL1hycFBYcGxPQVFnMWlNNFNEdE81bXA2U0FKcmdQUmhtdmNCOW5BTmM1QllpNHJRem81Z1J4bzRIeVFYVGdKRW5OcTVXZW9YVDBPa29PVFZoRnppM1E3V3pUbnRrd0RHUVBYT09ZV3Q1Yzd1VnJJV0xqV2lUNjJ6V3RkUU9pVHBGL2pqK2JJOVFNa29YODBScE5iQWl6eXF6cVIxVUpxNGVxOFIzTVhQa0QxeWpTUWttbmh1TG5YbGlsWHI5NmtpZkZaRjNBeCs2RWIrUGdaMGR2M2NoeGlFS3V4eWRmNlkrWUZYUHhNQnhjS2FSZG40WDBOcENaQTBqbXRtTWZxSU4yNlNkTllPT2hjU01WcCszeW02dzloQTVlZ2pqL3BSVmlDUks1bGFuSDI1Skc3MWJKZHNLcENjSkN1N2h5ckY5TE4xSjAwVjViYWtGTDU2a0p5VjRmZ2ZoREI5Ky95VFFNbTB0VFdOaVFIaDJzcFhxdW8rNit2Y1FpNTRYR3gyRnA3RFdXdEovV0daZ1VHMmxJVllvZC9pZTQ5cE1XMzczUjlxWDhkTnRacG5PSSszSFVjUkpUMEZBK2JRUnRUUXFJWXhOemt2STNzamR3dFBaRVg5cEpXWURtbmoxcTNZaitrRlZvMEpPUW1WSXhqYlZOelllL0t5ZnBabXRJSld1bTZPM01haUVNV1dpbVNRRXIvZWdFT2grczA0RlNRS2JVdU9hVHRIVThkemdscGU3dVMvak1iQVhLVlFwd0VNclVRL3hOZ0FFdjRMOUNFa2RGQUFBQUFBRWxGVGtTdVFtQ0M=",
  "icon": "ZGF0YTppbWFnZS9zdmcreG1sO2Jhc2U2NCxQRDk0Yld3Z2RtVnljMmx2YmowaU1TNHdJaUJsYm1OdlpHbHVaejBpZFhSbUxUZ2lQejROQ2p3aExTMGdSMlZ1WlhKaGRHOXlPaUJCWkc5aVpTQkpiR3gxYzNSeVlYUnZjaUF4T1M0d0xqQXNJRk5XUnlCRmVIQnZjblFnVUd4MVp5MUpiaUF1SUZOV1J5QldaWEp6YVc5dU9pQTJMakF3SUVKMWFXeGtJREFwSUNBdExUNE5Danh6ZG1jZ2RtVnljMmx2YmowaU1TNHhJaUJwWkQwaVJXSmxibVZmTVNJZ2VHMXNibk05SW1oMGRIQTZMeTkzZDNjdWR6TXViM0puTHpJd01EQXZjM1puSWlCNGJXeHVjenA0YkdsdWF6MGlhSFIwY0RvdkwzZDNkeTUzTXk1dmNtY3ZNVGs1T1M5NGJHbHVheUlnZUQwaU1IQjRJaUI1UFNJd2NIZ2lEUW9KSUhacFpYZENiM2c5SWpBZ01DQTBNREFnTkRBd0lpQnpkSGxzWlQwaVpXNWhZbXhsTFdKaFkydG5jbTkxYm1RNmJtVjNJREFnTUNBME1EQWdOREF3T3lJZ2VHMXNPbk53WVdObFBTSndjbVZ6WlhKMlpTSStEUW84YzNSNWJHVWdkSGx3WlQwaWRHVjRkQzlqYzNNaVBnMEtDUzV6ZERCN1ptbHNiRG9qUmtaRlJUQXdPMzBOQ2drdWMzUXhlMlpwYkd3NkkwSkNRVVl3UWp0OURRbzhMM04wZVd4bFBnMEtQSEpsWTNRZ2FXUTlJbGhOVEVsRVh6RmZJaUJqYkdGemN6MGljM1F3SWlCM2FXUjBhRDBpTkRBd0lpQm9aV2xuYUhROUlqUXdNQ0l2UGcwS1BIQnZiSGxuYjI0Z2FXUTlJbGhOVEVsRVh6TmZJaUJqYkdGemN6MGljM1F4SWlCd2IybHVkSE05SWpFd01TNDVMRE15TlM0MElERTNOaTQ1TERRd01DQTBNREFzTkRBd0lEUXdNQzR5TERFM05pNDNJRE15TlM0MExERXdNUzQ1SURFd01pNDRMRE15TkM0MUlDSXZQZzBLUEhCdmJIbG5iMjRnYVdROUlsaE5URWxFWHpKZklpQndiMmx1ZEhNOUlqTXpPUzR6TERFeE5TNDFJREk0TkM0MUxEWXdMamNnTWpBd0xERTBOUzR4SURFeE5TNDFMRFl3TGpjZ05qQXVOeXd4TVRVdU5TQXhORFV1TVN3eU1EQWdOakF1Tnl3eU9EUXVOU0F4TVRVdU5Td3pNemt1TXlBTkNna3lNREFzTWpVMExqa2dNamcwTGpVc016TTVMak1nTXpNNUxqTXNNamcwTGpVZ01qVTBMamtzTWpBd0lDSXZQZzBLUEM5emRtYytEUW89"
 },
 "image_public_url": "https://storage.googleapis.com/xamoom-files/a4f6f1c53d2b4c789b44bf267ff0cdbf.jpg?v=a831ad59408fd6bad97947b2b86834f721719eb52e72f11be52615434b10885f41761cb0ec9302c19bce208485704b928a3a3397d511b06dd3f516742714e5fc",
 "kind": "xamoomIntegrationApi#integrationItem",
 "etag": "\"-Sz0z2JF6SOMAw484RyLf2SetjQ/8h0xVJAx6A1HGDnLKQBUmXdFUVc\""
}

```

curl -X POST -d "{'content_id':'abccontentid','language':'de'}" -H "Content-Type: application/json" -H "Authorization:YOUR-API-KEY" https://xamoom-api-dot-xamoom-cloud.appspot.com/_ah/api/xamoomIntegrationApi/v1/get_content_by_content_id
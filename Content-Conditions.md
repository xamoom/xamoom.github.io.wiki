The xamoom CMS allow the user to add more than just the default [Content](https://github.com/xamoom/xamoom.github.io/wiki/Content) to a [Spot](https://github.com/xamoom/xamoom.github.io/wiki/Spot). This is done using so called Content Conditions. If a Conditions is true the Spot will return the [Content](https://github.com/xamoom/xamoom.github.io/wiki/Content) specified for this condition and not the default one. **This only works if you query for content by location identifier.**

# Server-Side Conditions
These conditions are resolved by the backend, so you as a frontend developer do not have to send any client-side information to server to make them work. The only thing that you have to, and you have to do that anyway, is to tka care of the [Ephemeral Id](https://github.com/xamoom/xamoom.github.io/wiki/Counting-monthly-active-users-and-enhancing-the-user-experience) in your requests to the backend.

**Server-Side Conditions are:**
* visits today
* visits this week
* visits this month 
* visits all time
* visits last three days 
* visits last seven days 
* visits last thirty days 

# Client-Side Conditions
These conditions require you as a developer to send condition values in addition to **filter[location-identifier]** as query parameters in the content query. Per default there is only one condition that should always be send to the API on every Content by location identifier query, which is `x-datetime` and the value has to be the current date and time of the user converted to UTC.
`Example: GET .../contents?condition[x-datetime]=2018-11-29T13:37:23Z&filter[location-identifier]=123abc&lang=de`

**If you are using the SDK for Android or iOS 'x-datetime' is set automatically by the SDK. You only need to do this if you are using the API directly.**

In addition you can specify any client side condition 

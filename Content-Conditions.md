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
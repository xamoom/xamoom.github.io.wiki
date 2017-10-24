# Introduction
These guidelines demonstrate how to adjust styling of your custom Mobile Web Plus app.

## How does it work?
Every Mobile Web Plus app is provided with default Cascading Styles (CSS) styles which can be adjusted according to the customer's liking. These styles can be overridden using standard CSS every web-developer is familiar with.

## Affected platforms
CSS styling, as described here, influences look-and-feel of your Mobile Web Plus app exclusively. Native apps are not affected.

## Where to put my styles?
The app we build for you is configured to check for a presence of additional file `custom.css` on the fly. All your custom rules should be written in this file so that they are picked by the app. 

## Placement of the custom.css
The `custom.css` should be located in the `assets/` directory of the app. Let's assume your app is served from within the `/public_html/` directory. The absolute path to the `custom.css` would be as follows: `/public_html/assets/custom.css`.

## Backup
Please make sure you keep a backup of the `custom.css` file. In a case it is us who does the app shipment on your behalf, our deployment scripts do not override the `custom.css`. However, the devil never sleeps ;-)

# Styling
## In-CMS styling
The xamoom location-based CMS enables to adjust basic styles on the [System - Style](https://xamoom.net/system/style) which you can access after you log in. 

At the moment there are 4 aspects that can be manipulated directly:
* Background color,
* Text color,
* Link color and
* Chrome-header color.
These styles are applied on the fly by us, if you need to change them, the CMS is the best place is to do it.

More information about system-wide styling can be found in our [Manual.](https://my.xamoom.com/hilfe-lernen/handbuch/03-ein-kurzer-rundgang/).


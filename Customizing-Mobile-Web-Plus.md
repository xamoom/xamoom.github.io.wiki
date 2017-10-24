# Introduction
These guidelines demonstrate how to adjust styling of your custom Mobile Web Plus app.

# How does it work?
Every Mobile Web Plus app is provided with default Cascading Styles (CSS) styles which can be adjusted according to the customer's liking. These styles can be overridden using standard CSS every web-developer is familiar with.

# Where to put my styles?
The app we build for you is configured to check for a presence of additional file `custom.css` on the fly. All your custom rules should be written in this file so that they are picked by the app. 

# Placement of the custom.css
The `custom.css` should be located in the `assets/` directory of the app. Let's assume your app is served from within the `/public_html/` directory. The absolute path to the `custom.css` would be as follows: `/public_html/assets/custom.css`.

# Backup
Please make sure you keep a backup of the `custom.css` file. In a case it is us who does the app shipment on your behalf, our deployment scripts do not override the custom.css file. However, the devil never sleep :)


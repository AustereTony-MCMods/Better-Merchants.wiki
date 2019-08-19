The currency icon and its name can be changed. The methods indicated here should be useful to the modpack creators.

To reload changes use the command: "/bmclient load-currency".

**Currency Icon**

To setup a custom icon, place a new png icon with a name "currency_icon" along the path ".minecraft/config/better merchants/client/currency/". Texture size must be multiple of 5*5.

Standard way: place custom "currency_icon.png" along the path "better_merchants/textures/gui/" in resourcepack.

**Currency Name**

The name of the currency has not yet been displayed anywhere (except for the control menu). To change the name, place the json file "currency_data.json" along the path ".minecraft/config/better merchants/client/currency/". The contents of the file should be like this:
`{"name": "your_custom_currency_name"}`

Standard way: edit "better_merchants.gui.currency" value in mod lang files.
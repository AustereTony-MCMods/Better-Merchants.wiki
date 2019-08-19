The menu design can be changed by editing the configuration file (".minecraft/config/better merchants/client/gui_settings.json"). Using this file, you can change the text color, the color of the elements, the size of the text and elements of the control menu and the trading menu.

Changes take effect after restarting the game. To quickly reload the file, use the command: "/bmclient reload-settings".

**Color**

Color specified as a string in ARGB format, numbers are hexadecimal. To get the appropriate code, use the palette of any graphic editor (paint.net, photoshop).

**Size**

The size is indicated by float numbers.

**Texture

A texture can be used for the merchant menu. To setup texture, place the png file with the name "merchant_menu" along the path "better_merchants/textures/gui/merchant/" (resourcepack required). The texture should have size a multiple of 173 * 189. You can set the offset ("texture_offset_x" and "texture_offset_y" values in the "gui_settings.json" file), but in this case, texture size should be increased in accordance with the specified offset (width: 173 + offset_x * 2, height: 189 + offset_y * 2).
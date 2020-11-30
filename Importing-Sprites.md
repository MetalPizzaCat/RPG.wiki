# Importing Texture
### 1) To import sprite texture just drag it into the folder
![Import](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_Adding.png)
### 2)Apply Paper2d setting
If you don't apply them your sprite will be very blurry
![Paper2d](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_texture2d.png)
### Create Actual Sprtie
Just click `CreateSprite`
![Create](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_CreateSprite.png)
### Positioning it in world
Because unreal is for 3d Games and this is 2d, we need to place all sprites facing up(camera is top-down)
![WorldPos](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_WorldPos.png)
# Editor
To make it easier you can lock camera in 2d top down mode
### IMPORTANT - TOP DOWN VIEW DOESN"T HAVE SHADOWS
To do this open top down view and set mode to `Lit`
![Camera](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_Camera.png)
![Camera2](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_Camera2.png)
![Camera3](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_Camera3.png)
# Animated Sprites
If you want to add animated sprites there two ways. The have one thing in common steps 1 and 2 **must** be completed
## Collection of sprites
To do this just import every image doing steps 1 to 3
![Collection](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_AnimColl.png)
### IMPORTANT - FLIPBOOKS NAMES MUST BE WRITTEN LIKE THIS `FB_<FlipbookName>`
## Sprite Atlas
Creating animation from sprite atlas is similar to creation animation from Collection of sprites, but first you'll need to extract the images
![Extract](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_ext.png)
### To avoid any issues with extraction Put `SpriteExtractMode` to Grid and change grid `Width` and `Height` to frame size
![Grid](https://github.com/CreativeMetalCat/Pictures/blob/main/Sprite_Ext2.png)
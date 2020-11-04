# Creating Levels
This tutorial will instruct you on how to make a custom level for Cubey's Adventures.

## Creating a level in PNG
Cubey's Adventures uses a custom level format (.clf). It's recommended levels are built in a .PNG format, then converted. Extra editing can be done after.

Each colour stands for a different tile. Magenta is Cubey, Black is a floor block, etc. You can see the [guidelines document](https://docs.google.com/document/d/1yPa1iL4WD7CvqIL9s276nnn-iGekfvl1NsqAHGqJY6I) for more info.

First things first, you need a photo editing program. I recommend [paint.net](https://www.getpaint.net/), though you can use any of your choice. For example, one of our level creators, Nyaxe, uses Krita.

Go ahead and make a small document, don't worry, you can always crop this later. I'll be using paint.net for this tutorial.

I recommend enabling the Pixel Grid, so you can see where to place blocks.

![](https://upload.hubza.co.uk/i/PaintDotNet_x3HvYcz1sw_2020-September-18.png)

Go ahead and select the colour for Cubey, this will be RGB 255,0,255. Place cubey wherever you want on the grid.

Next select black, and add a bit of floor under Cubey.

Last of all we'll need a door/portal. Go ahead and place one of them. Use the document to check the colour code.

By now you should have something which looks somewhat like this.

![](https://upload.hubza.co.uk/i/PaintDotNet_i6xhRSjmS3_2020-September-18.png)

Go ahead and save this as PNG into a folder. Remember that you can't use white for the background.

Your done with creating your basic level, next, we need to convert it to a format Cubey's Adventures can read.

## Converting to CLF
Go ahead and download (PNGtoCLF)[https://github.com/Team-Cubey/PNGtoCLF/releases/latest/download/PNGtoCLF.exe]. Keep in mind this only support Windows for now.

Save it into the same folder that you placed your PNG in, then run it.

![](https://upload.hubza.co.uk/i/explorer_OlOGRvTGsr_2020-September-18.png)

It'll ask you some basic 'questions', should be easy enough, though here's a screenshot of me doing it. Right now you have to enter the full path.

![](https://upload.hubza.co.uk/i/PNGtoCLF_hivyDjR0Ms_2020-September-18.png)

This'll throw a file with the same name into the same folder.

![](https://upload.hubza.co.uk/i/explorer_5bcYk5D399_2020-September-18.png)

Now you're done! You've converted your level into a format Cubey's Adventures can open, now lets actually open it.

## Opening the level
This is really easy. Open up the game, and jump into any mappack of your choosing. Afterwards, hit the F3 key.

![](https://upload.hubza.co.uk/i/Cubey%27s_Adventures_tu7L2Tsq0L_2020-September-18.png)

In the bottom right is a *Load Level* dialog. Click 'Open Level' and select your .clf file, then click Reload Level. The level you created should load up and function perfectly.

## Optimization
At points, when your making a large level, it can lag out the game. In these cases, you want to use No Collision floor blocks. You'll see these in the guidelines document. You want to place these in places that the player can never get to, like inside walls.
![](https://upload.hubza.co.uk/i/PaintDotNet_Pym5cZ9qDQ_2020-November-04.png)
(in this image, you will see slightly blue blocks. these are evilcube reverser floor blocks.)
With Textures and Sprites we can import Sprite Sheets, collections of maped images paced on one same file, and draw them on screen through SpriteBatch like any other object on our game. Lets see how add "movement" on these sprites using the SpriteSheetAnimation classes from Animations.SpriteSheets package.

# Starting choosing what to animate
So lets add a simple character and some sprites to simulate movement, we will need a pair of files here:
The Image file with all the sprites combined in a Map

![](http://i.imgur.com/gVfkoF2.png)
And an xml describing the coordenates and size of each sprite within the map

`    <?xml version="1.0" encoding="utf-8" ?>
     <XnaContent>

        <Asset Type="System.Collections.Generic.Dictionary[System.String, Microsoft.Xna.Framework.Rectangle]">	
	   <Item><Key>33155_001.png</Key><Value>34 401 31 32</Value></Item>
	   <Item><Key>33155_002.png</Key><Value>370 349 17 29</Value></Item>
        </Asset>
    </XnaContent>`
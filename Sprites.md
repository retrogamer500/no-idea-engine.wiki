Sprites are simply animated images. To add sprites to your game, add an image which contains every frame of the sprite laid out horizontally. For example, here is a sprite with four frames:

![image](https://github.com/retrogamer500/no-idea-engine/assets/48998885/48d62416-2269-4ad9-9fe8-25022f47e735)

Let's say this above image has a resource key of `sprite_sheet`. We can define this sprite in the game.json as:

```
"sprites": [
      {
        "imageKey": "sprite_sheet",
        "frameWidth": 16.0,
        "offsetX": -8.0,
        "offsetY": -8.0,
        "key": "test_sprite",
        "duration": 100
      }
    ],
```

The most important thing here is the `frameWidth`, which is the width of every individual frame in the source image. The offset is not required, but will offset the sprite by a certain pixel amount when rendered. The property `duration` is the number of milliseconds to display each frame in the animation.

You can assign this sprite to an entity by overriding their `onCreate` method.

```
Sprite sprite = game.getSpriteManager().get("test_sprite");
setSprite(sprite);
```

The sprite has a variable, `animationSpeed`, which can be modified to speed up or slow down the animation. The default value here is 1.

Sprites, when assigned to an entity as above get rendered automatically at the entity's position. However, sprites can be manually rendered if required. If you manually render a sprite, be sure to call the sprite's `step` method every single frame to advance the sprite's frames. 

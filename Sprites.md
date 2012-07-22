# Sprites

Sprites are awesome, they are always awesome. Making stuff simply more dynamic. But sprites in ASCII are kind of different, but atleast similar.

``` ruby
sprite = RuTui::Sprite.new({ :x => 3, :y => 5, :file => 'space-invader_sprite.axx' })
```

or with other objects than AXX Files

``` ruby
sprite = RuTui::Sprite.new({ :x => 3, :y => 5 })
sprite.add :name, [image_obj_1, image_obj_2]
```

## Usage
To have animations you need to have more than one image in a group. 

If you want to make it move, update it. it will count automatically up the current activated sprite

``` ruby
sprite.update
```

Also you can set the current active Sprite width
``` ruby
sprite.set_current :left
```

[**More about the *Sprite* class at rDoc**](http://rubydoc.info/github/b1nary/rutui/Sprite)

***

## Example Sprite AXX file
Note that Elements with the same ---TAG--- get grouped in the Sprite system

```
# Space Invader SPRITE ~ Example image format
---down---
nil|nil| :0:10|nil|nil|nil|nil|nil| :0:10|nil|nil
nil|nil|nil| :0:10|nil|nil|nil| :0:10|nil|nil|nil
nil|nil| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10|nil|nil
nil| :0:10| :0:10| :0:12| :0:10| :0:10| :0:10| :0:12| :0:10| :0:10|nil
 :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10
 :0:10|nil| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10|nil| :0:10
 :0:10|nil| :0:10|nil|nil|nil|nil|nil| :0:10|nil| :0:10
nil|nil|nil| :0:10| :0:10|nil| :0:10| :0:10|nil|nil|nil
---down---
nil|nil| :0:10|nil|nil|nil|nil|nil| :0:10|nil|nil
nil|nil|nil| :0:10|nil|nil|nil| :0:10|nil|nil|nil
 :0:10|nil| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10|nil| :0:10
 :0:10| :0:10| :0:10| :0:12| :0:10| :0:10| :0:10| :0:12| :0:10| :0:10| :0:10
 :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10
nil|nil| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10|nil|nil
nil|nil| :0:10|nil|nil|nil|nil|nil| :0:10|nil|nil
nil| :0:10|nil|nil|nil|nil|nil|nil|nil| :0:10|nil
---up---
nil|nil| :0:10|nil|nil|nil|nil|nil| :0:10|nil|nil
nil|nil|nil| :0:10|nil|nil|nil| :0:10|nil|nil|nil
nil|nil| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10|nil|nil
....
```
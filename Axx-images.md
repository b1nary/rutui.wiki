# AXX images

The moment i realized i need an simple *image* filetype, was already to late to pick a name. As soon as i realized my extension was called *axx*. So then, it should be **axx**. Its a simple but portable format to load pixel based maps/objects from a file.

### Usage
```
RuTui::Axx.new({ :x => 2, :y => 2, :file => 'space-invader.axx' })
```

### Basic Example AXX file

Well... its not what i would call beautiful. But its very effective.

```
# Space Invader ~ Example image format
nil|nil| :0:10|nil|nil|nil|nil|nil| :0:10|nil|nil
nil|nil|nil| :0:10|nil|nil|nil| :0:10|nil|nil|nil
nil|nil| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10|nil|nil
nil| :0:10| :0:10| :0:12| :0:10| :0:10| :0:10| :0:12| :0:10| :0:10|nil
 :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10
 :0:10|nil| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10| :0:10|nil| :0:10
 :0:10|nil| :0:10|nil|nil|nil|nil|nil| :0:10|nil| :0:10
nil|nil|nil| :0:10| :0:10|nil| :0:10| :0:10|nil|nil|nil
```

*  **nil** should be clear, its an invisible pixel.
*  **:0:10** means char " ", with foreground black (0) and background 10
*  **A:1** Would be a red (1) A 
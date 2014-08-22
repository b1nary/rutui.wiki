I considered the pixel class way to simple to document it, but it is a central part of everything so a few words cant be wrong. A pixel is defined by a foreground and background color plus a char. A pixel is essentially a one char output on the terminal.

---

## So how to use them?

``` ruby
Pixel.new([FOREGROUND], [BACKGROUND], [CHAR])
Pixel.random [CHAR]
```

As you see all parameters are optional.
Also you can access them all directly like:

``` ruby
pixel = Pixel.new
pixel.fg = 12
pixel.bg = 15
pixel.symbol = "X"
```
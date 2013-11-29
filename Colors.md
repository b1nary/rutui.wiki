# Colors!

We have colors, lots of them! or have we? Atleast in Linux's xterm are 255 Colors available, please report if you test on other plattforms. Except windows, there you need something like [Ansicon](https://github.com/adoxa/ansicon). Anyway, there are Colors!!!  

![available Colors](http://i.imgur.com/l22AQEq.png)

There also is an example file [example/colors.rb](https://github.com/b1nary/rutui/blob/master/examples/colors.rb) which produces exactly that output.

## So how to use them?

``` ruby
RuTui::Color.bg NUM # background
RuTui::Color.fg NUM # foreground
RuTui::Color.clear # clear colors
RuTui::Color.clear_screen # clear the screen
```

All of them return char sequences which have to be printed.

## Standalone!
If you're just interested in the colors there is an small [gem *nixcolor*](https://rubygems.org/gems/nixcolor) with the same content
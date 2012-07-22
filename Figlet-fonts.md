# FIGlet Fonts

FIGlet is a awesome tool to generate Ascii fonts, today there are many many fonts you can choose of compactible with figlet. 

So it has to be implemented! **And it is!**

```
  _____ ___ ____ _      _   
 |  ___|_ _/ ___| | ___| |_ 
 | |_   | | |  _| |/ _ \ __|
 |  _|  | | |_| | |  __/ |_ 
 |_|   |___\____|_|\___|\__|
```

To use fonts you have to [download them](http://www.figlet.org/fontdb.cgi), after you have what you want you can include them and use it.

``` ruby
RuTui::Figlet.add :test, "path/to/font.flf"
header = RuTui::Figlet.new({ :text => "Meh", :font => :test, :rainbow => true })
```
[Read more about the *Figlet* class on rDoc](http://rubydoc.info/github/b1nary/rutui/Figlet)
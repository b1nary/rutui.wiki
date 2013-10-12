In RuTui everything you draw, gets drawn on an screen object. The screenobject has the size of your terminal and wont draw things which are out of his index. Another cool thing you can do with a screen is placing it (or mulitple) into an [ScreenManager](wiki/ScreenManager).

## Basic screen
At first we need to create a screen
``` ruby
screen = RuTui::Screen.new
```
Now we add an static content to the screen
``` ruby
screen.add_static RuTui::Text.new({ :x => 1, :y  => 1, :text => "Hallo world" })
```
then we have to draw the screen
``` ruby
screen.draw
```

## A little advanced
Again we create a screen and add some static content
``` ruby
screen = RuTui::Screen.new
screen.add_static RuTui::Text.new({ :x => 1, :y  => 1, :text => "use WASD or q/CTRL+C to quit" })
```
Then we add the screen to the ScreenManager (as :default screen)
``` ruby
RuTui::ScreenManager.add :default, screen
```
But this time we use the build-in loop
``` ruby
RuTui::ScreenManager.loop({ :autofit => true, :autodraw => false }) do |key|
	break if key == 3 or key.chr == "q" # 3 = CTRL+C
end
```

Like you see we have key input! 
This works directly with *stty* and returns ascii values.

What we also do is ```:autofit``` what repairs the screen when the size is changed (default: true) 
and ```:autodraw``` which draws the screen each time a key input has made. (default: false)

## Switching Screens
With this approach you are able to maintain and switch multiple screens.

``` ruby
RuTui::ScreenManager.add :your_other_screen, other_screen_object
ScreenManager.set_current :your_other_screen
```

## Methods on Screen object
* ```@screen.rescreen``` # re-calcluate terminal
* ```@screen.get_default``` # get default pixel
* ```@screen.set_default Pixel.random``` # set default pixel
* ```@screen.add_static OBJECT``` # add static object
* ```@screen.add OBJECT``` # add object
* ```@screen.delete OBJECT``` # delete object
* ```@screen.draw``` # draw screen
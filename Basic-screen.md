Lets create a basic screen where we can draw our stuff to.

## Very basic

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

What we also do is ***:autofit*** what repairs the screen when the size is changed (default: true) 

and ***:autodraw*** which draws the screen each time a key input has made.

## Switching Screens
With this approach you are able to maintain and switch multiple screens.

``` ruby
RuTui::ScreenManager.add :your_other_screen, other_screen_object
ScreenManager.set_current :your_other_screen
```
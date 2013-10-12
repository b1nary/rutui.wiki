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

Again we create a screen and add it to the screenmanager
``` ruby
screen = RuTui::Screen.new
RuTui::ScreenManager.add :default, screen
RuTui::ScreenManager.set_current :default
```

Then we add some static content
``` ruby
screen.add_static RuTui::Text.new({ :x => 1, :y  => 1, :text => "use WASD or q/CTRL+C to quit" })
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
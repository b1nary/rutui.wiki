Simple examples of what you can do with ScreenManager is on the [Basic Screen wiki page](wiki/Basic Screen). Here you get a few more details whats possible.

## Method list
* ```RuTui::ScreenManager.add :name, Screen.new``` add new screen
* ```RuTui::ScreenManager.size``` count screens
* ```RuTui::ScreenManager.delete :name``` delete screen by name
* ```RuTui::ScreenManager.get_current``` get current screen (name symbol)
* ```RuTui::ScreenManager.set_current :name``` set current screen
* ```RuTui::ScreenManager.get_screen :name``` return screen
* ```RuTui::ScreenManager.get_current_screen``` return current screen
* ```RuTui::ScreenManager.refit``` refit to terminal window
* ```RuTui::ScreenManager.draw``` draw current screen
* ```RuTui::ScreenManager.loop``` buildin loop

## Howto Loop
The loop blocks on key events. (If you want to make an ongoing loop, but autodraw to false and create an thread which triggers ```RuTui::ScreenManager.draw``` again and again.
```ruby
RuTui::ScreenManager.loop({ :autofit => true, :autodraw => false }) do |key|
	break if key == 3 or key.chr == "q" # 3 = CTRL+C
end
```
* ```:autofit``` autofit window size when size changes
* ```:autodraw``` draw after key input

## Multiple Screens
Create and splash screen, loading screens whatever on different screens and toggle as you need them.
Textfields are the most basic to get an text input from the user in RuTui. Lets take an look on how to use them.

```ruby
@textfield = RuTui::Textfield.new({ :x => 1, :y => 1 })
```

after you created the textfield you have to focus it and write chars to it, else it wont work.

```ruby
@textfield.set_focus
RuTui::ScreenManager.loop do |key|
  @textfield.write key
end
```

The textfield filters itself, if there is no focus it does nothing. If you put non existing chars, they get filtered, so you can easily just write each key input to the textfield, also while it is not on focus.

## Set & Get text

```ruby
@textfield.get_text
@textfield.set_text "TEXT"
```

## Options
All options are accessible attributes

* ```:x```		MUST have
* ```:y```		MUST have
* ```:pixel```		Pixel from which colors get inherted
* ```:allow```		Allowed chars
* ```:password```	[boolean] is a password field?
* ```:focus```		has focus?
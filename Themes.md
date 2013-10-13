Themes are a simple but powerful way to change the colors of your app. All elements take their default colors from the current theme.

Currently their are 3 buildin themes ```:default```, ```:basic``` and ```:light```

## Use a theme
```ruby
Theme.use :light
```

## Set or get (current) theme value
You can use this on the default theme values or create own, themes are fully flexible.
```ruby
Theme.get KEY
Theme.set KEY, VALUE
```

## Create theme
```ruby
Theme.create :new_theme, {
	:background => Pixel.new(236,234,":"), # background pixel
	:border => Pixel.new(144,234,"-"), # border pixel
	:textcolor  => 11, # foreground color
	:rainbow => [1,3,11,2,4,5] # color for "rainbow" (text color option)
}
```

## Delete theme
```ruby
Theme.delete :new_theme
```
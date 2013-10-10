# Options

## Default Options
```javascript
$('.tabs_hover').tabslet({
	mouseevent: 'click',
	attribute:  'href',
	animation:  false,
	autorotate: false,
	delay:      6000,
	active:     1
});
```

### "_mouseevent_" option
* Select tab on click or on hover
* options: _click_, _hover_
```javascript
$('.tabs_hover').tabslet({
	mouseevent: 'hover'
});
```

### "_attribute_" option
* Use href or alt attribute to select tabs
* options: _href_, _alt_
```javascript
$('.tabs_hover').tabslet({
	attribute: 'alt'
});
```

### "_animation_" option
* Enables javascript animation effect on tabs change
* options: _href_, _alt_
```javascript
$('.tabs_hover').tabslet({
	animation: true
});
```
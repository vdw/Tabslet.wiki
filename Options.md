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

### "mouseevent" option
* Select tab on click or on hover
* options: click, hover
```javascript
$('.tabs_hover').tabslet({
	mouseevent: 'hover'
});
```
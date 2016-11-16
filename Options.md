[Table of Contents](https://github.com/vdw/Tabslet/wiki/_pages)

### Default Options
```javascript
$('.tabs').tabslet({
	mouseevent:   'click',
	attribute:    'href',
	animation:    false,
	autorotate:   false,
        deeplinking:  false,
	pauseonhover: true,
	delay:        2000,
	active:       1,
    container:    false
	controls:     {
		prev: '.prev',
		next: '.next'
	}
});
```

### "_mouseevent_" option
* Select tab on click or on hover
* options: _click_, _hover_
    
```javascript
$('.tabs').tabslet({
	mouseevent: 'hover'
});
```

### "_attribute_" option
* Use href or alt attribute to select tabs
* options: _href_, _alt_

```javascript
$('.tabs').tabslet({
	attribute: 'alt'
});
```

### "_animation_" option
* Enables javascript animation effect on tabs change
* options: _false_, _true_

```javascript
$('.tabs').tabslet({
	animation: true
});
```

### "_autorotate_" option
* Enables automatic rotation of the tabs
* options: _false_, _true_

```javascript
$('.tabs').tabslet({
	autorotate: true
});
```

### "_deeplinking_" option
* Enables deep linking support and changes the active tab based on the location hash
* options: _false_, _true_

```javascript
$('.tabs').tabslet({
	deeplinking: true
});
```

### "_pauseonhover_" option
* Stops autorotation as long as the mouse is over the tabs
* options: _false_, _true_

```javascript
$('.tabs').tabslet({
	autorotate: true,
	pauseonhover: true
});
```

### "_delay_" option
* Sets the delay on automatic rotation
* options: _number_ _in ms_

```javascript
$('.tabs').tabslet({
        autorotate: true,
	delay: 6000
});
```

### "_active_" option
* Select which tab will be visible at the beginning
* options: _number_ or _false_

```javascript
$('.tabs').tabslet({
        active: 1
});
```

### "_container_" option
* Overrides the default html structure and sets the proper tabs container
* options: _element class or id_ or _false_

```javascript
$('.tabs').tabslet({
        container: '#container_id'
});
```

### "_controls_" options
* Set previous and next element
* options: _element class_

```javascript
$('.tabs').tabslet({
	controls: {
		prev: '.prev',
		next: '.next'
	}
});
```
   
**Note**: _Except control options, all the other options can be set via data attributes._
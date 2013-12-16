[Table of Contents](https://github.com/vdw/Tabslet/wiki/_pages)
## Setup instructions

### 1. Include jQuery at your document's footer
```javascript
<script type="text/javascript" src="jquery-2.0.2.min.js">
```

### 2. Include Tabslet
```javascript
<script type="text/javascript" src="jquery.tabslet.min.js">
```

### 3. Create the following html structure
```html
<div class='tabs'>
	<ul class='horizontal'>
		<li><a href="#tab-1">Tab 1</a></li>
		<li><a href="#tab-2">Tab 2</a></li>
		<li><a href="#tab-3">Tab 3</a></li>
	</ul>
	<div id='tab-1'></div>
	<div id='tab-2'></div>
	<div id='tab-3'></div>
</div>
```

### 4. Initialize Tabslet using the following two ways

**Default way**
```javascript
$(document).ready(function() {
	$('.tabs').tabslet();
});
```

**Using a data attribute**
```html
<div class='tabs' data-toggle="tabslet">
```
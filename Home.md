#### [Impetus](http://chrisbateman.github.io/impetus/)

[Impetus.js](https://github.com/chrisbateman/impetus/blob/master/src/Impetus.js)
```html	
<script>
var theHandle = document.getElementById("handle");
var theRoot   = document.getElementById("root");
		
var dotEl = theHandle;
var dotParent = theRoot;

// To remain within these bounds. [WholePage | ParentElement]
var pageX = document.documentElement.scrollWidth;
var pageY = document.documentElement.scrollHeight;

var dotImpetus = new Impetus({
	source: dotEl,
	initialValues: [0, 0],
	boundX: [0, pageX - dotEl.offsetWidth],
	boundY: [0, pageY - dotEl.offsetHeight],
	update: function(x, y) {
		dotParent.style.left = x + 'px';
		dotParent.style.top = y + 'px';
	}
});

var flipEleWhileDrag = new Impetus({
	source: '#anyIDOverDocumentToFlip',
	multiplier: 0.7,
	update: function(x, y) {
		this.style.transform = this.style.webkitTransform = 'translateZ(-120px) rotateY('+x+'deg) rotateX('+(-y)+'deg)';
	}
});
</script>
```

#### [DOM Drag & Drop](http://dynamicdrive.com/dynamicindex11/domdrag/index.htm)

[Draggable handle](http://dynamicdrive.com/dynamicindex11/domdrag/example.htm) example using [dom-drag.js](http://dynamicdrive.com/dynamicindex11/domdrag/dom-drag.js)

```html	
<script language="javascript">
	var theHandle = document.getElementById("handle");
	var theRoot   = document.getElementById("root");
	Drag.init(theHandle, theRoot);
</script>
```
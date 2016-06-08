#Getting Started

##Installation

Simply include isometricObelisk.js, (located under **build** folder in main project page) to your project:

```html
<script src="//path/to/isometricObelisk.min.js"></script>
```

**Note**:

>#####Development (Browser)
>
>isometricObelisk.js can be used with  browserify project. Simply, in your Javascript type:
>
>```javascript
>var obelisk = require('isometricObelisk.js');
>```

##First moves

You interface to the isometricObelisk functionality through an instance of the isometricObelisk class:

```javascript
var _isometric = new isometricObelisk({`
    canvasId: 'testCanvas',
    PointX: 380,
    PointY: 430
});
```

Here we create an example class instance called `_isometric`. The constructor take as parameter an object with the bellow keys:

```javascript
canvasId: String('id_of_Html_Canvas'),
PointX: Number,
PointY: Number
```

Here the PointX and PointY keys represent the main coordinates of your canvas, where all the built shapes will have as start point, _O(0,0) in cartesian coordinates_. From now on, when we refer to start point of an isometric shape we will associate it with the above values.

Thereafter, all the operations available are accessed via methods of this instance.

**Important**: _Keep in mind that you can create as many isometric shapes as you like by using the same class instance over and over again._



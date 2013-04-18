## Background
As you know, Skeleton SASS is based off of Dave Gamache's [Skeleton](http://www.getskeleton.com/) CSS. Skeleton is similar to 960.gs except it is 100% responsive via the use of media queries.

### What are Media Queries?
Media queries, "consists of a media type and at least one expression that limits the style sheets' scope by using media features, such as width, height, and color." [1]

### Why Skeleton?
The 960 grid system is a true tested grid that is used by millions of websites across the world. After tinkering with Bootstrap, Gumby, and Foundation 3 I became tiresome of bloated frameworks that had many features I didn't need for responsive designs.

#### Why I like Skeleton
* It's lightweight (6270 bytes, 5173 bytes [compressed](http://refresh-sf.com/yui/))
* It's easy to use
* Packaged with minimal styling
* Only requirement is importing or linking `skeleton.css`

### Why Skeleton SASS?
To the best of my knowledge, there was no SASS transcription of this amazing responsive grid available for SASS, SCSS, or Compass. I found myself relying more on CSS pre-processors rather than writing conventional CSS. Why not make it available to everyone?

## What does Skeleton SASS have to offer?
Skeleton SASS is literally a SASS, SCSS, and Compass translation of Skeleton CSS with a few twists.

### The Code
1. Conversion into SASS/SCSS syntax where necessary
2. Use of `$variables`
3. Use of `@mixins`
4. Use of `@functions`

For consider:
This little bit of code generates the entire grid without hassle.

    // grid generation
    @include grid($baseWidth);

Use of nested-style syntax to easily discern parent-child relationships.

	.clearfix, .row {
		zoom: 1;
		&:before, &:after {
			content: "\0020";
			display: block;
			overflow: hidden;
			visibility: hidden;
			width: 0;
			height: 0;
		}
		&:after { clear: both; }
	}

A single coherent file that houses default settings for the entire translation. This makes enables value editing to be easy rather than tedious.

	// font vars
	$fontSize: 14px; 											
	$fontFamily: "HelveticaNeue", "Helvetica Neue", Helvetica, Arial, sans-serif;
	$fontColor: #444;

#### The Grid
Similar to Skeleton CSS and 960.gs, this grid is created on **math**. By math I literally mean math - you know, that high school algebra class you always dozed off in.

Two simple calculations were made and two simple arithmetic sequences were created:

* `a_n = column_width + ( column_width + gutter_width ( n - 1 ) )`
* `a_n = ( n * 6.25 ) - 2`

The first sequence requires explanation. Taking a look at [960.gs fixed grid](http://grids.heroku.com/grid.css?column_width=40&column_amount=16&gutter_width=20) we will see the following:

* `column_width = 40px`
* `column_amount = 16`
* `gutter_width = 20px`

Plugging all values into our equation and we have:

* `a_1 = column_width  + ( column_width + gutter_width ( 1 - 1 ) ) => 40px`
* `a_2 = column_width  + ( column_width + gutter_width ( 2 - 1 ) ) => 100px`
* `a_3 = column_width  + ( column_width + gutter_width ( 3 - 1 ) ) => 160px`

#### The _Fluid_ Grid
The second equation you saw is the [960.gs fluid grid](http://grids.heroku.com/fluid_grid.css?column_amount=16) equation for creating - you guessed it - fluid grids.

The only variable we need for fluid grid creation is the number of columns we wish to have. In our case, we want 16 which is why the equation is so simple.

* `column_amount = 16`
* `a_1 = ( 6.25 * 1 ) - 2 => 4.25`
* `a_2 = (6.25 * 2 ) - 2 => 10.5`
* `a_3 = (6.25 * 3 ) - 2 => 16.75`

Bear in mind, this sequence is meant for sixteen (16) columns. Any other value here will render invalid calculations.

### Why Fluid Grid?
**Why not?!** Wouldn't it be great if a easy-to-use responsive grid came in a fluid flavor too? Let's be honest... of course it would.

1. [Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/CSS/Media_queries)
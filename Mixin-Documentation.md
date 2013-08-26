This page contains information of and relating to the custom mixins in the `_mixins.scss` and `_mixins.sass` file. I'll be using the SCSS syntax for documentation and examples on this page. SASS data type reference can be viewed [here](http://sass-lang.com/docs/yardoc/file.SASS_REFERENCE.html#data_types).

### Compass & SASS
The compass mixin file **depends** on `_dependencies.scss` or `_dependencies.sass` (depending on your preferred style of syntax).

###### `@grid`

The `@grid` mixin utilizes two "private" mixins to actually generate the fluid or fixed grids.

**Note:** by "private" we simply mean that the mixin is prefixed with an underscore to indicate that it shouldn't be used on its own. SASS has no access control so there is no real way to curb using this mixin directly.

```scss
mixed @grid ( number $width = 960px [, bool $fluid = false [, number $colWidth = 40px [, number $gutterWidth = 20px [, number $colCount = 16]]]]  )

/**
 * The grid mixin calculates and creates the grid based on three factors:
 * * $colWidth
 * * $gutterWidth
 * * $colCount
 *
 * @param number $width = 960px; width of .container
 * @param bool $fluid = false; fluid grid or not?
 * @param number $colWidth = 40px; width of the column
 * @param number $gutterWidth = 40px; width of the gutter
 * @param number $colCount = 16; number of columns to create
 */

@mixin grid($width: $baseWidth, $fluid: $isFluid, $colWidth: $baseColWidth, $gutterWidth: $baseGutterWidth, $colCount: $baseColCount) {
	@if ( $fluid == true ) {
		// and for you math heads... a_n = (6.25 * n) - 2
		// where n is the iteration
		@include _fluidGrid($unit, $colCount);
	} @else {
		// and for you math heads... a_n = 40 + ( 60 ( n - 1 ) )
		// where 40 = column width
		// where 60 is the consistent difference between each column
		// where n is the iteration
		@include _fixedGrid($width, $colWidth, $gutterWidth, $colCount);
	}
}

// EXAMPLES

@include grid($baseWidth, true); // makes a fluid grid with default settings
@include grid(92%, true); // makes a fluid grid with a .container width of 92%
@include grid(960px, false, 60px, 20px, 12); // creates a 12 column grid
@include grid(1200px, false, 40px, 20px, 20); // creates a wide 20 column grid
```

##### `_fluidGrid`
This is the first of the private mixins. This mixin builds the fluid grid and only takes the parameters that it needs to actually build the grid. This reduces overhead when compiling to CSS and makes life easier when debugging.

```scss
mixed _fluidGrid ( number $colCount [, string $unit = "%"] )

/**
 * Mixin that creates the fluid grid
 * @param number $colCount number of columns to create
 * @param string $unit = "%"; the unit to append to the end of the width. This should never be changed.
 */
@mixin _fluidGrid($colCount, $unit: "%") { // generate the fluid grid
	// override only for fluid
	.container {
		.column,
		.columns {
			margin: {
				left: 1%;
				right: 1%;
			}
		}
	}
	/* The Grid */
	.container {
		@for $i from 1 through $colCount {
			@if ( $i == 1 ) {
				.#{numToString($i)}.column,
				.#{numToString($i)}.columns { width: ( ( 100 * $i ) / $colCount ) - 2#{$unit}; }
			} @else {
				.#{numToString($i)}.columns { width: ( ( 100 * $i ) / $colCount ) - 2#{$unit}; }
			}
		}
		@include _offset($unit, $colCount, false);
	}
}
```

##### `_fixedGrid`

Like the `_fluidGrid` mixin, the `_fixedGrid` calculates a **fixed** grid. A fixed grid is simply one that relies on pixels (or other absolute units) opposed to percentages.

```scss
mixed _fixedGrid ( number $width, number $colWidth, number $gutterWidth, number $colCount )

/**
 * Mixin to create a fixed grid
 * @param number $width width of .container
 * @param number $colWidth width of the column
 * @param number $gutterWidth width of the gutter
 * @param number $colCount number of columns
 */
@mixin _fixedGrid($width, $colWidth, $gutterWidth, $colCount) {
	/* The Grid */
	.container {
		@for $i from 1 through $colCount {
			 @if ( $i == 1 ) {
				.#{getWordFromNum($i)}.column,
				.#{getWordFromNum($i)}.columns { width: $colWidth; }
			} @else {
				.#{getWordFromNum($i)}.columns { width: $colWidth + ( ( $colWidth + $gutterWidth ) * ( $i - 1 ) ); }
			}
		}
		.one-third.column { width: ( $width / 3 ) - 20}
		.two-thirds.column { width: ( ( $width * 2 ) / 3 ) - 20 }
		/* The Offsets */
		@include _offset("px", $colCount, $colWidth);
	}
}
```
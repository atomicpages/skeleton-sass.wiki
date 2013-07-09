Setting up a fluid grid with Skeleton SASS is easy! Accomplishing this only takes a few steps.

### Step 1
Currently with version 1.4.0, there is no way for the `.container` width to be dynamically adjusted. With that being said, we need to adjust that first and foremost. By default, I like to use `92%`. You may change it to a value that suits your needs. You may even leave it to the default `960px` if you wish!

	.container {
		width: 92%; // CHANGE ME
		margin: 0 auto;
		padding: 0;
		.column,
		.columns {
			float: left;
			display: inline;
			position: relative;
			&.alpha { margin-left: 0; }
			&.omega { margin-right: 0; }
		}
	}

### Step 2
Secondly, we need to change our `grid` mixin. Since our fluid grid operates on a system of percentages, width is not important.

	@include grid($baseWidth, true);

Since our first parameter is a width, we don't use it. We can change it to be something like `false` or `null` if we want and the grid will not be altered.

## Fluid Tablet Grid
If you desire to change the tablet media query to a fluid grid, the process is just as easy! Just follow the same simple steps:

### Step 1
	.container {
		width: $tabletWidth; // you may leave this or change it to a different percentage
		.column, .columns {
			&.alpha {
				margin: {
					left: 0;
					right: 10px;
				};
			}
			&.omega {
				margin: {
					right: 0;
					left: 10px;
				};
			}
		} 
	}

### Step 2
Similar to our desktop adjustment, width is not important for our fluid grid.

	@include grid($tabletWidth, true); // fluid
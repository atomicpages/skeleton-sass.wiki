Skeleton SASS offers a single mixin that handles the generation of the grid (including the offsets). You've probably already read about the fluid grids and way that operates. In this article, we will look at how to _edit_ fixed and fluid grids to suit our needs. Let's begin with the fluid grid since it is the easiest to adjust.

### Fluid Grid
To recap, the fluid grid is built on a system of percentages rather than pixels. This allows the browser to dynamically adjust elements based on the size of the parent contains on the fly.

#### Editing the Fluid Grid
By default, our fluid grid is set to:

```
@include grid($baseWidth, true); // desktop fluid
@include grid($tabletWidth, true); // tablet fluid
```

Let's pick this apart:

1. Our first parameter deals with width. Since our fluid grid is independent of any width, we can leave this parameter as it stands or we can change it to `false` or `null`. However, this is a **required** parameter, so it cannot be removed.
2. Our second parameter is the fluid on/off switch. If this parameter is true, then we want a fluid grid. If it is false, then we want a fixed grid.

So how do we change the number of columns? Let's see the `grid` mixin documentation:

```
// grid ( [ number $width: 960px, [ bool $fluid: false, [ number $colWith: 40px, [ number $gutterWidth: 20px, [ number $colCount: 16 ] ] ] ] ] )
```

Whoa, that's a lot of parameters. Fret not, adjusting the number of columns is easy and can be done in two separate ways:

1. Editing the value in `_vars`
2. Editing the value in the `grid` mixin

##### Editing the `_vars` partial
Near the end of the `_vars` file you'll see:

```
// ------ CHANGE MAY CAUSE UNDESIRED RESULTS
$baseColCount: 			16; // number of cols to generate

// media query dimensions
$tabletWidth: 			768px;
$mobilePortraitWidth: 	300px;
$mobileLandscapeWidth: 	420px;
```

See that `$baseColCount` value? Change that to something like `12`, `20`, or another value that suits your needs.

Once this is done, simple recompile `skeleton` with the updated mixins...

```
@include grid($baseWidth, true); // desktop fluid
@include grid($tabletWidth, true); // tablet fluid
```

...and the rest is history!

##### Editing the `grids` mixin
Editing the grids mixin is not as daunting as it may initially seem. Looking at the documentation, we can see there are a total of five parameters, all of which have default values. The general syntax we want to follow is this:

```
@include grid($baseWidth, true, $baseColWidth, $baseGutterWidth, INSERT_COL_COUNT_HERE); // desktop fluid
@include grid($tabletWidth, true, $baseColWidth, $baseGutterWidth, INSERT_COL_COUNT_HERE); // tablet fluid
```

Here are some examples:

###### 12-col Grid
```
@include grid($baseWidth, true, $baseColWidth, $baseGutterWidth, 12); // desktop fluid
@include grid($tabletWidth, true, $baseColWidth, $baseGutterWidth, 12); // tablet fluid
```

###### 20-col Grid
```
@include grid($baseWidth, true, $baseColWidth, $baseGutterWidth, 20); // desktop fluid
@include grid($tabletWidth, true, $baseColWidth, $baseGutterWidth, 20); // tablet fluid
```

###### Alternative Notations
```
@include grid(false, true, false, false, 12); // desktop fluid
@include grid(null, true, null, null, 12); // tablet fluid
```

### Fixed Grids
Fixed grids are a little more tricky to deal with. Since fixed grids use a combination of width, column width, gutter width, and column count to generate the grid, we need to make adjustments on at least two values: column width and column count.

At this time, there is no easy interface to generate grids with. Although, we're working on such an application which will likely be available in the near future (as of 7/9/2013).

Calculating fixed grids requires a small amount of number crunching. Here are the steps we need to take: 

1. How wide is the content area? By default, it is 960px
2. How many columns do you want? By default, it is 16
3. What is the gutter width? By default it is 20px

Let's run through two scenarios:

1. 12-col Grid
2. 20-col Grid
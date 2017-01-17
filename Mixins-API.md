## IMPORTANT
Skeleton Sass API Docs have been moved: [https://atomicpages.github.io/skeleton-sass/docs/index.html](https://atomicpages.github.io/skeleton-sass/docs/index.html)

Leaving the docs below for historical value for earlier revisions.

----

Skeleton Sass is populated with plenty of helpful mixins that make writing custom styles less of a pain. Below is a list of all the global and project-scoped mixins with their respective signature that are bundled with Skeleton Sass.

* Global Mixins &ndash; included in all themes located in `skeleton/core/_mixins.scss`
	* [`@grid ( [ number $width: 960px, [ boolean $fluid: false, [  number $gutterWidth: 20px, [ number $colCount: 16 ] ] ] ] )`](#grid)
	* [`@mobileGrid ( [ number $width: 960px, [ number $colCount: 16 ] ] )`](#mobile-grid)
	* [`@font-size ( [ number $size, [ boolean $fallback: true ] ] )`](#font-size)
	* [`@hide-text ( )`](#hide-text)
* Project-level Mixins &ndash; included in demo and sphenoid themes by default located in `skeleton/themes/sphenoid/marrow/_public.scss`
	* [`prefixer ( string $property, mixed $value, list $prefixes )`](#prefixr)
	* [`@box-shadow ( [ none | inset? && [ <offset-x> <offset-y> <blur-radius>? <spread-radius>? <color>? ] ] )`](#box-shadow)
	* [`@border-radius ( $radii... )`](#border-radius)
		* `@border-top-left-radius ( [ $radius: $default-border-radius ] )`
		* `@border-top-right-radius ( [ $radius: $default-border-radius ] )`
		* `@border-bottom-right-radius ( [ $radius: $default-border-radius ] )`
		* `@border-bottom-left-radius ( [ $radius: $default-border-radius ] )`
		* `@border-right-radius ( [ $radius: $default-border-radius ] )`
		* `@border-bottom-radius ( [ $radius: $default-border-radius ] )`
		* `@border-top-radius ( [ $radius: $default-border-radius ] )`
		* `@border-left-radius ( [ $radius: $default-border-radius ] )`
	* [`@opacity ( number $alpha [ boolean $ie: true ] )`](#opacity)
	* [`@box-sizing ( string $type )`](#box-sizing)
	* [`@transition ( list $transition )`](#transitions)
		* `@single-transition ( string $property, number $duration, string $function, [ number $delay: false ] )`
	* [`@filter-gradient ( color $start, color $stop, [ number $direction: 0 ] )`](#filter-gradient)
	* [`@radial-gradient ( list $start, list $stop, [ boolean $ie: true ] )`](#radial-gradient)
	* [`@linear-gradient ( string $direction, list $start, list $stop, [ boolean $ie: true ] )`](#linear-gradient)
	* [`@reset-box-model ( )`](#reset)
	* `@reset-font ( )`
	* `@reset-focus ( )`
	* `@reset-body ( )`
	* `@reset-list-style ( )`
	* `@reset-image-anchor-border ( )`
	* `@reset-table ( )`
	* `@reset-table-cell ( )`
	* `@reset-quotation ( )`
	* `@reset-html5 ( )`
	* `@reset-filter-gradient ( )`
	* `@global-reset ( )`
	* `@nested-reset ( )`

### Global Mixins
<a name="grid"></a>
#### `grid`
This mixin generates the grid for fluid and fixed grids.

```sass
@mixin grid($width: $base-width, $fluid: $is-fluid, $gutterWidth: $base-gutter-width, $colCount: $base-col-count) {
	@if($fluid) {
		@include _fluidGrid($colCount);
	} @else {
		@include _fixedGrid($width, (($width / $colCount) - $gutterWidth), $gutterWidth, $colCount);
	}
}
```

###### Example
See `skeleton/themes/_skeleton.scss` and the grid sections for usage.

<a name="mobile-grid"></a>
#### `mobile-grid`
This mixin calls another mixins that generates the mobile grids for various breakpoints.

```sass
@mixin mobileGrid($width: $base-width, $isFluid: $is-fluid, $colCount: $base-col-count) {
	@include _mobileGrid($width, $colCount, $isFluid);
}
```

###### Example
See `skeleton/themes/_skeleton.scss` and the mobile grid sections for usage.

<a name="font-size"></a>
#### `font-size`
This mixin handles the `font-size` calculation based on the options set in `_MYconfig.scss` and/or the default settings in `skeleton/core/_config.scss`.

```sass
@mixin font-size($size, $fallback: $use-px-fallback) {
	@if($fallback) {
		font-size: $size;
	}

	@if($use-rem and not $use-em and not $use-percent) {
		font-size: rem($size);
	} @elseif($use-em and not $use-rem and not $use-percent) {
		font-size: em($size);
	} @elseif($use-percent and not $use-rem and not $use-em) {
		font-size: percent($size);
	} @else {
		@debug "More than one option is chosen for the default unit. Choose only one. Defaulting to px.";
		@if(not $fallback) { // we have no other choice...
			font-size: $size;
		}
	}
}
```

###### Example
```sass
@include font-size(16) => 1.6rem // if rem unit is in use
@include font-size(16) => 160% // if percent unit is in use
```

<a name="hide-text"></a>
#### `hide-text`
This mixin is a makes life a little bit easier when trying to hide text.

```sass
@mixin hide-text {
	text-indent: 100%;
	white-space: nowrap;
	overflow: hidden;
}
```

###### Example
```sass
@mixin hide-text {
	text-indent: 100%;
	white-space: nowrap;
	overflow: hidden;
}

div {
	background: url("http://images4.fanpop.com/image/photos/16000000/LOL-Cats-lol-cats-16076992-499-321.jpg");
	width: 499px;
	height: 331px;
	@include hide-text();
}
```

and the HTML...
```html
<div>This is a LOL cat</div>
```

Our end result would be the image without the text.

<a name="prefixr"></a>
#### `prefixr`
Yep, borrowed from [bourbon](https://github.com/thoughtbot/bourbon/blob/master/dist/addons/_prefixer.scss). This mixin writes the necessary prefixes for various browsers.

```sass
@mixin prefixer($property, $value, $prefixes) {
	@each $prefix in $prefixes {
		@if $prefix == webkit {
			@if $prefix-for-webkit {
				-webkit-#{$property}: $value;
			}
		}
		@else if $prefix == moz {
			@if $prefix-for-mozilla {
				-moz-#{$property}: $value;
			}
		}
		@else if $prefix == ms {
			@if $prefix-for-microsoft {
				-ms-#{$property}: $value;
			}
		}
		@else if $prefix == o {
			@if $prefix-for-opera {
				-o-#{$property}: $value;
			}
		}
		@else if $prefix == spec {
			@if $prefix-for-spec {
				#{$property}: $value;
			}
		}
		@else  {
			@warn "Unrecognized prefix: #{$prefix}";
		}
	}
}
```

###### Example
```sass
@include prefixr(box-sizing, border-box, webkit moz spec) => -webkit-box-sizing: border-box
														  => -moz-box-sizing: border-box
														  => box-sizing: border-box
```

<a name="box-shadow"></a>
#### `box-shadow`
This mixin generates a `box-shadow` with prefixes. This mixin will accept multiple arguments. A _warning_ will be shown if the number of arguments exceeds 4.

```sass
@mixin box-shadow($shadow...) {
	@if length($shadow) > 4 {
		@warn("$shadow should only accept four argument for each side of the box. Using more may cause undesired results");
	}
	@include prefixer(box-shadow, $shadow, webkit moz ms o spec);
}
```

###### Example
```sass
.form input[type="text"],
.form input[type="email"],
.form input[type="url"],
.form input[type="tel"] {
	border: 1px solid #ccc;
	@include box-shadow(inset 1px 1px 3px rgba(0,0,0,0.3));
}
```

<a name="border-radius"></a>
#### `border-radius`
This mixin generates a `border-radius` with prefixes. This mixin will accept multiple arguments. A _warning_ will be shown if the number of arguments exceeds 4.

```sass
@mixin border-radius($radii...) {
	@if length($shadow) > 4 {
		@warn("$radii should only accept four argument for each side of the box. Using more may cause undesired results");
	}
	@include prefixer(border-radius, $radii, webkit moz ms o spec);
}

// And all these helper mixins
@mixin border-top-left-radius($radius: $default-border-radius) { @include _bd("top", "left", $radius); }

@mixin border-top-right-radius($radius: $default-border-radius) { @include _bd("top", "right", $radius); }

@mixin border-bototm-left-radius($radius: $default-border-radius) { @include _bd("bottom", "left", $radius); }

@mixin border-bottom-right-radius($radius: $default-border-radius) { @include _bd("bottom", "right", $radius); }

@mixin border-top-radius($radius: $default-border-radius) {
	@include border-top-left-radius($radius);
	@include border-top-right-radius($radius);
}

@mixin border-right-radius($radius: $default-border-radius) {
	@include border-top-right-radius($radius);
	@include border-bottom-right-radius($radius);
}

@mixin border-bottom-radius($radius: $default-border-radius) {
	@include border-bottom-left-radius($radius);
	@include border-bottom-right-radius($radius);
}

@mixin border-left-radius($radius: $default-border-radius) {
	@include border-top-left-radius($radius);
	@include border-bottom-left-radius($radius);
}
```

###### Example
```sass
.rounded { @include border-radius(3px); }
.rounded-tl { @include border-top-left-radius(3px); }
```

<a name="opacity"></a>
#### `opacity`
A mixin that generates an opacity property as well as legacy IE support for those that wish to support those browsers.

```sass
@mixin opacity($alhpa, $ie: true) {
	@if(type-of($alpha) != number) {
		@warn "$alpha must be a number. Setting to 0.5.";
		$alpha: 0.5;
	} @else {
		@if($alpha < 0 or $alpha > 1) {
			@warn "$alpha must be within 0 and 1. Setting to 0.5.";
			$alpha: 0.5;
		}
	}
	@if($ie == true) {
		filter: progid:DXImageTransform.Microsoft.Alpha(Opacity=$alpha * 100);
	}
	opacity: $alpha;
}
```

###### Example
```sass
.fog { @include opacity(0.75); } => opacity: 0.75
								 => filter: progid:DXImageTransform.Microsoft.Alpha(Opacity=75);
```

<a name="box-sizing"></a>
#### `box-sizing`
A mixin to generate the `box-sizing` property with prefixes.

```sass
@mixin box-sizing($type) {
	$type: unquote($type);
	@include prefixer(box-sizing, $type, webkit moz spec);
}
```

###### Example
```sass
* { @include box-sizing(border-box); }
```

<a name="transitions"></a>
A series of mixins to handle various aspects of transitions.

#### `single-transition`
A mixin designed to create a single transition.

```sass
@mixin single-transition($property, $duration, $function, $delay: false) {
	@if($delay == false) {
		$delay: "";
	}
	$transition: $property $duration $function $delay;
	@include prefixer(transition, $transition, webkit moz ms o spec);
}
```

###### Example
```sass
.fade { @include single-transition(opacity 0.3s linear); }
```

#### `transition`
A mixin designed to create a single transition as well as multiple transitions separated by a comma.

```sass
@mixin transition($transition...) {
	@include prefixer(transition, $transition, webkit moz ms o spec);
}
```

###### Example
```sass
.fancy { @include transition(background 0.3s, background 0.4s ease, background 0.3s linear); }
```

<a name="filter-gradient"></a>
#### `filter-gradient`
A mixin that generates a `filter-gradient` for legacy IE browsers.

```sass
@mixin filter-gradient($start, $stop, $direction) {
	@if $direction < 0 or $direction > 1 {
		@warn "Invalid value for $direction. Defaulting to 0";
		$direction: 0;
	}

	*zoom: 1;
	filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#{ie-hex-str($start)}', endColorstr='#{ie-hex-str($stop)}', gradientType='#{$direction}');
	-ms-filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#{ie-hex-str($start)}', endColorstr='#{ie-hex-str($stop)}', gradientType='#{$direction}');
}
```

###### Example

```sass
.fancy { @include filter-gradient(white, black, 0); }
```

<a name="radial-gradient"></a>
#### `radial-gradient`
A mixin that generates a radial gradient (multiple stops not supported yet)


###### Example

```sass
.fancy {
	width: 100px;
	height: 100px;
	@include radial-gradient(white 0%, black 100%, true); // include IE fallback
}
```

<a name="linear-gradient"></a>
#### `linear-gradient`
A mixin that generates a linear gradient (multiple stops not supported yet).

###### Example

```sass
.fancy {
	width: 100px;
	height: 100px;
	@include linear-gradient(top, 0% red, 100% green, true);
}
```

<a name="reset"></a>
#### Reset Mixins
The reset mixins are great in number and are broke down for your use. To see more about these mixing, view their source code found in `skeleton/themes/sphenoid/marrow/_public.scss`

One helper reset that we would like to point out if the `reset-filter-gradient` reset mixin:

```sass
@mixin reset-filter-gradient {
	// see http://stackoverflow.com/questions/1768161/how-do-i-reset-or-override-ie-css-filters
	filter: "progid:DXImageTransform.Microsoft.gradient(enabled=false)" !important;
	-ms-filter: "progid:DXImageTransform.Microsoft.gradient(enabled=false)" !important;
}
```

This mixin exists for you use to override those pesky `filter` property gradients that simply won't leave.
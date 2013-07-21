This page contains information of and relating to the custom functions in the `_functions.scss` and `_functions.sass` file. I'll be using the SCSS syntax for documentation and examples on this page. SASS data type reference can be viewed [here](http://sass-lang.com/docs/yardoc/file.SASS_REFERENCE.html#data_types).

We only have **three** lovely functions for Skeleton SASS, two of which handle the conversion from an integer number to its English word. See below for additional information.

###### `numToString()`
This function converts a number to its English word.

```
string numToString ( number $int )
	
/**
 * This function generates a number from 1 to 100 using SASS - amazing!
 * @param number $int; number to convert to English word
 * @return String
 */
@function numToString($int) {
	$ones: "one", "two", "three", "four", "five", "six", "seven", "eight", "nine";
	$teens: "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen";
	$tens: "", "twenty", "thirty", "fourty", "fifty", "sixty", "seventy", "eighty", "nintey";
	$int: abs($int); // no nonnegative numbers
	$number: "";
	@if($int > 100) { // I'm sorry Dave; I can't let you do that.
		$number: "No numbers past 100";
	}
	$temp: $int / 10;
	$temp: floor($temp);
	@if($int >= 1 and $int <= 100) {
		@if($temp < 1) { // it's a one!
			$number: nth($ones, $int % 10);
		}
		@if($temp == 1) { // in the teen range
			// in the teen range
			@if($int % 10 == 0) {
				$number: "ten";
			} @else {
				$number: nth($teens, $int % 10);
			}
		}
		@if($temp >= 2 and $temp <= 9) { // more than our teens
			@if($int % 10 == 0) {
				// means it's a number evenly divisible by 10
				$number: nth($tens, $int / 10);
			} @else {
				$number: "#{nth($tens, floor($int / 10))}-#{nth($ones, $int % 10)}";
			}
		}
		@if($temp == 10) { // this is the end...
			$number: "one-hundred";
		}
	} @else {
		$number: "Invalid parameter passed. Number must be between 1 and 100."
	}
	@return $number;
}
```
The next function we have addresses an issue with the `unitless` function in SASS. According to [this GitHub issue](https://github.com/nex3/sass/issues/533) the `unitless` function does not actually strip the units. We have included this function for your convenience.

```
number strip-units ( number $number )

/**
 * This function actually strips the unit!
 * @param number $number; number + unit
 * @return number
 */

@function strip-units($number) {
	@return $number / ($number * 0 + 1);
}
```
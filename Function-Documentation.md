This page contains information of and relating to the custom functions in the `_functions.scss` and `_functions.sass` file. I'll be using the SCSS syntax for documentation and examples on this page. SASS data type reference can be viewed [here](http://sass-lang.com/docs/yardoc/file.SASS_REFERENCE.html#data_types).

We only have **three** lovely functions for Skeleton SASS, two of which handle the conversion from an integer number to its English word. See below for additional information.

###### `getWordFromNum()` **Deprecated since 1.3**
This function converts a number to its English word!

	number getWordFromNum ( number $int )

	/**
	 * The function generates a English equivalent for a number passed in. Range is up to 30.
	 * @param number $int; number to convert to English word
	 * @deprecated 1.3
	 * @return String
	 */
	
	@function getWordFromNum($int) {
		$int: abs($int); // if it is negative, let's make it positive
		$res: "";
		@if $int == 1         { $res: "one";
		} @else if $int == 2  { $res: "two";
		} @else if $int == 3  { $res: "three";
		} @else if $int == 4  { $res: "four";
		} @else if $int == 5  { $res: "five"
		} @else if $int == 6  { $res: "six"
		} @else if $int == 7  { $res: "seven"
		} @else if $int == 8  { $res: "eight"
		} @else if $int == 9  { $res: "nine"
		} @else if $int == 10 { $res: "ten"
		} @else if $int == 11 { $res: "eleven"
		} @else if $int == 12 { $res: "twelve"
		} @else if $int == 13 { $res: "thirteen"
		} @else if $int == 14 { $res: "fourteen"
		} @else if $int == 15 { $res: "fifteen"
		} @else if $int == 16 { $res: "sixteen"
		} @else if $int == 17 { $res: "seventeen"
		} @else if $int == 18 { $res: "eighteen"
		} @else if $int == 19 { $res: "nineteen"
		} @else if $int == 20 { $res: "twenty"
		} @else if $int == 21 { $res: "twenty-one"
		} @else if $int == 22 { $res: "twenty-two"
		} @else if $int == 23 { $res: "twenty-three"
		} @else if $int == 24 { $res: "twenty-four"
		} @else if $int == 25 { $res: "twenty-five"
		} @else if $int == 26 { $res: "twenty-six"
		} @else if $int == 27 { $res: "twenty-seven"
		} @else if $int == 28 { $res: "twenty-eight"
		} @else if $int == 29 { $res: "twenty-nine"
		} @else if $int == 30 { $res: "thirty"
		} @return $res;
	}

###### `numToString()`
This function converts a number to a string similar to the function above. Only difference is that this is waaayyyy smarter.

	$ones: "one", "two", "three", "four", "five", "six", "seven", "eight", "nine";
	$teens: "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen";
	$tens: "", "twenty", "thirty", "fourty", "fifty", "sixty", "seventy", "eighty", "nintey";

	string numToString ( number $int )
	
	/**
	 * This function generates a number from 1 to 100 using SASS - amazing!
	 * @param number $int; number to convert to English word
	 * @return String
	 */
	@function numToString($int) {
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

The next function we have addresses an issue with the `unitless` function in SASS. According to [this GitHub issue](https://github.com/nex3/sass/issues/533) the `unitless` function does not actually strip the units. We have included this function for your convenience.

	number strip-units ( number $number )

	/**
	 * This function actually strips the unit!
	 * @param number $number; number + unit
	 * @return number
	 */

	@function strip-units($number) {
		@return $number / ($number * 0 + 1);
	}
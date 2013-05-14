If you don't know what SASS then I will give you a brief introduction!

> Sass is a meta-language on top of CSS that's used to describe the style of a document cleanly and structurally, with more power than flat CSS allows. Sass both provides a simpler, more elegant syntax for CSS and implements various features that are useful for creating manageable stylesheets. [sass-lang.com](http://sass-lang.com/about.html)

To paraphrase what the authors of SASS have told us, SASS is a lovely CSS pre-processor that allows for a more dynamic approach to writing stylesheets. SASS incorporates basic elements from it's parent language Ruby. SASS offers things like variables, functions, control structures, and *mixins*. Mixins are similar to functions as we know them except they "return" properties, values, and sometimes entire selectors.

Let's see some SASS!

	// using variables
	$blue: #3bbfce;
	$margin: 16px;
	.content-navigation {
		border-color: $blue;
		color:
		darken($blue, 9%);
	}
	.border {
		padding: $margin / 2;
		margin: $margin / 2;
		border-color: $blue;
	}

	// nesting to mimic DOM
	table.hl {
		margin: 2em 0;
		td.ln { text-align: right; }
	}

	li {
		font: {
			family: serif;
			weight: bold;
			size: 1.2em;
		}
	}

	// mixins
	@mixin table-base {
		th {
			text-align: center;
			font-weight: bold;
		}
		td, th { padding: 2px; }
	}

	@mixin left($dist) {
		float: left;
		margin-left: $dist;
	}

	#data {
		@include left(10px);
		@include table-base;
	}

For a more comprehensive idea of what SASS offers (and more) here are some resources:
* [SASS Tutorial on sass-lang.com](http://sass-lang.com/tutorial.html)
* [SASS Tutorials on the AtomicPages Blog](http://www.atomicpages.net/blog/category/sass/)
* [SASS Tutorials on thesassway.com](http://thesassway.com/)

Assuming you have installed:
* [Ruby](http://www.ruby-lang.org/en/downloads/)
* [Ruby Gems](http://rubygems.org/pages/download)

Then the next step is to install **SASS**.

**Note:** if you are unsure if you have Ruby Gems installed then issue the `gem -v` command in Terminal or Command Prompt with Ruby. If you see a result then you have it. If your OS complains then you don't and will need to [install it](http://rubygems.org/pages/download).

## Installing SASS
Thankfully, installing SASS is very easy using Ruby Gems! Open Terminal or Command Prompt with Ruby:

###### OS X, Linux, Unix
    $ sudo gem install sass

###### Windows
    C:\Users\John Doe> gem install sass

**Note:** Both `$` and `C:\Users\John Doe>` are **_placeholders_** and are **not** meant to be typed.

Several dependencies will be met as the installation runs. Don't worry, it should be done in a relatively short period of time.

## Testing SASS
Now that we have SASS installed let's test it! Copy & paste the following text into a file called `style.scss` and then return to the command line.

    // Code from sass-lang.com
    // Variable Definitions
    $page-width:    800px;
    $sidebar-width: 200px;
    $primary-color: #eeeeee;

    // Global Attributes
    body {
        font: {
            family: sans-serif;
            size: 30em;
            weight: bold;
        }
    }

    // Scoped Styles
    #contents {
        width: $page-width;
        #sidebar {
            float: right;
            width: $sidebar-width;
        }
        #main {
            width: $page-width - $sidebar-width;
            background: $primary-color;
            h2 { color: blue; }
        }
    }
    #footer { height: 200px; }

### Using SASS at the command line
Using SASS at the command line really isn't as daunting as one might think. The command is not shrouded in mystery and certainly doesn't spell out death if you accidentally issue an incorrect command - usually.

Now that we have our `style.scss` file we need to navigate to the directory where this is. If you're unfamiliar with directory traversal on your system here are a few good resources to learning about basic BASH and Command Prompt techniques:

* [OS X Terminal](http://mac.appstorm.net/how-to/utilities-how-to/how-to-use-terminal-the-basics/)
* [Windows Command Prompt](http://www.bleepingcomputer.com/tutorials/windows-command-prompt-introduction/)
* [Linux](https://help.ubuntu.com/community/UsingTheTerminal)
* [Linux/Unix](http://www.ee.surrey.ac.uk/Teaching/Unix/unix1.html)

###### Terminal
    # navigate to style.scss
    $ cd path/to/my/style.scss
    
    # convert to css
    $ sass --update style.scss:style.css

###### Windows Command Line
    :: navigate to style.scss
    C:\Users\John Doe>cd path/to/my/style.scss
    
    :: convert to css
    C:\Users\John Doe>sass --update style.scss:style.css

**Note:** `#` and `::` are **_comments_** and are **NOT** meant to be typed.

Like magic SASS will convert your SASS script to a viable CSS file that a web browser can use to style web pages! So awesome!

For additional information about what options you have using the `sass` command, you can simply issue `sass --help` on Windows, Linux, OS X, or some other system to find out more.

## Hate Command Line?
Command line, yuck! If this applies to you, then you're in luck! Two wonderful organizations have created friendly desktop applications to ease your pain!

* [Scout (Windows & OS X; free)](http://mhs.github.io/scout-app/)
 * A contained Ruby and SASS environment
* [Compass.app (Windows, OS X, Linux; $10 USD )](http://compass.handlino.com/)
 * JRuby environment with JSASS
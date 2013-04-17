Assuming you have installed:
* [Ruby](http://www.ruby-lang.org/en/downloads/)
* [Ruby Gems](http://rubygems.org/pages/download)

Then the next step is to install SASS.

**Note:** if you are unsure about Ruby Gems then issue the `gem -v` command in Terminal or Command Prompt with Ruby.

## Installing SASS
Thankfully, installing SASS is very easy using Ruby Gems! Open Terminal or Command Prompt with Ruby:

###### OS X and Linux
    $ sudo gem install sass

###### Windows
    gem install sass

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
Using SASS at the command line really isn't as daunting as one might think. The command is not shrouded in mystery and certainly doesn't spell out death if you mistype - usually.

Now that we have our `style.scss` file we need to navigate to the directory where this is. If you're unfamiliar with directory traversal on your system we recommend these resources:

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
    cd path/to/my/style.scss
    
    :: convert to css
    sass --update style.scss:style.css

Like magic SASS will convert your SASS script to a viable CSS file that a web browser can use to style web pages!

For more advanced used of the SASS executable I recommend reading more information at [sass-lang.com](http://sass-lang.com/).

## Hate Command Line?
Command line, yuck! If this applies to you, then you're in luck! Two wonderful people have created GUI-based applications to ease your pain in rendering SASS scripts!

* [Scout (Windows & OS X; free)](http://mhs.github.io/scout-app/)
* [Compass.app (Windows, OS X, Linux; $10 USD )](http://compass.handlino.com/)
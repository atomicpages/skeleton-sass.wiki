# How to use
If you are unfamiliar with how to use Compass and/or SASS or are new to it, then please read below.

**Note:** this project depends on SASS or SASS + Compass to compile to CSS. If you sure these are installed correctly on your system to please skip the section on testing gems.

## Test to ensure you have the necessary gems installed to use the framework
### SASS Library
1. Do you have [SASS](http://sass-lang.com) installed?
    + To test whether or not you have SASS installed on your system do the following:
        + **Windows:** open command prompt with ruby and type `sass -v`. If the command executes with a version number then you're good to go!
        + **Linux/OS X/Unix** open terminal and type `sass -v`. If the command executes with a version number then you're good to go!
    + SASS was not found!
        + To install SASS on your system issue the following command `gem install sass`.
        + On Linux/OS X/Unix you may need to issue `sudo gem install sass` to install with admin permissions.
    + Reissue `sass -v` to verify the gem is installed.

### Compass
1. Do you have [Compass](http://compass-style.org/) installed?
    + To test whether or not you have Compass installed on your system do the following:
        + **Windows:** open command prompt with ruby and type `compass -v`. If the command executes with a version number then you're good to go!
        + **Linux/OS X/Unix** open terminal and type `compass -v`. If the command executes with a version number then you're good to go!
    + SASS was not found!
        + To install Compass on your system issue the following command `gem install compass`.
        + On Linux/OS X/Unix you may need to issue `sudo gem install compass` to install with admin permissions.
    + Reissue `compass -v` to verify the gem is installed.

## Creating a new Compass project
1. In order to create a new compass project you need to open Ruby with Command Prompt or Terminal.
2. Navigate to your working directory and issue `compass create project_name` *outside* your project directory. For example, your project is in `/var/www/foo` then you would navigate to `/var/www` and then issue `compass create foo`.
3. Delete the generated files and edit the [config.rb](http://compass-style.org/help/tutorials/configuration-reference/) file.
4. Begin editing files and compile the project as you go or watch the project for changes.
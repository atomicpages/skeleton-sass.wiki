### Installing Skeleton Sass as a Dependency
We can install Skeleton Sass three ways:

1. [`bower`](#bower)
2. [`npm`](#npm)
3. [`git`](#git)

Already got Skeleton Sass 3 installed? [Skip to setup](#setup).

<a name="bower"></a>

### Bower
1. Ensure [bower is installed](#install_bower)
2. Open your command line/terminal window and issue the following commands:

~~~bash
cd path/to/my_project
bower install --save-dev skeleton-sass-official
~~~

<a name="install_bower"></a>

##### Installing bower
1. Install [node.js](https://nodejs.org/)
2. Open your console and issue the following command:

~~~bash
npm install --global bower
~~~

<a name="npm"></a>

### NPM

1. Ensure [NPM is installed on your system](#check_npm)
2. Issue the following commands from your console window:

~~~bash
cd path/to/my_project
npm install --save-dev skeleton-sass-official
~~~

<a name="check_npm"></a>

##### Checking if NPM is Installed
* Windows
     1. Open command line and issue the following command `node -v`. If you see a version number, then you have node.js installed.
* macOS/Linux
     1. Open a new terminal window or tab and issue the following command: `command -v node` if you see nothing then node.js is _not_ installed.

<a name="git"></a>

### Git
1. Using your favorite GUI application (e.g. [Github](https://desktop.github.com/), [Sourcetree](https://www.sourcetreeapp.com/), [Gitkraken](https://www.gitkraken.com/), etc.)
2. Via [command line](https://git-scm.com/):

~~~bash
cd path/to/my_project
git clone https://github.com/atomicpages/skeleton-sass
~~~

<a name="setup"></a>
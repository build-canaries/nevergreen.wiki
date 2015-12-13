# Prerequisites

You'll need the follow tools installed to run locally:

* [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Node](https://nodejs.org/)
* [Leiningen](http://leiningen.org/)

## Node

It's recommended to install [Node Version Manager](https://github.com/creationix/nvm) and use that to install the correct version of Node.

## Mac OSX

These tools can be easily installed on OSX using [Homebrew](http://brew.sh/).

# Run locally

You can run the `develop.sh` script to automatically watch all the sources and run tests, see the script for more
information.

Once you are ready, run the ```pre-push.sh``` which mimics what the CI server will build.

# Icon font

The icon font is from [IcoMoon](https://icomoon.io/) and only includes the current set of icons used. If you wish to include more fonts you can upload the [icomoon.json](https://github.com/build-canaries/nevergreen/blob/master/resources/public/fonts/icomoon.json) file into the [IcoMoon App](https://icomoon.io/app/#/projects) to recreate the Nevergreen project and get the correct set of icons.

**Don't forget to re-download the updated project file and check it into the repository!**

# Releases

Alphabetically using the [Crayola colours](http://en.wikipedia.org/wiki/List_of_Crayola_crayon_colors), but not any green variations naturally!

# Some gotchas

If you run into any problems when running npm install you may want to run `ulimit -n`
If this is low eg. 256 try updating it with `ulimit -n 1024`

Ensure your node version matches the version listed in the .nvmrc file

# Contributors

* [Christopher Martin](https://github.com/GentlemanHal) - Founder / Developer
* [Ste Cowley](https://github.com/cowley05) - Founder / Developer
* [Joe Wright](https://github.com/joejag) - Founder / Developer
* Doug Stuart - Logo
* [George Gray](https://github.com/mrgeorgegray) - UI
* [Manasi Kulkarni](https://github.com/manasik) - Developer
* [Livingston Samuel](https://github.com/livingston) - UI
* [Jimmy Thompson](https://github.com/jimmythompson) - Developer
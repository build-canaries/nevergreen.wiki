# Prerequisites

You'll need the follow tools installed to run locally:

* [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Node](https://nodejs.org/)

The following tools are optional but recommended:

* [CircleCI CLI](https://circleci.com/docs/2.0/local-cli/)

## Java

The [jabba Java version manager](https://github.com/shyiko/jabba) is supported and can be used to install the correct version of Java.

If you choose to install Java manually the correct version can be found in the [.jabbarc](https://github.com/build-canaries/nevergreen/blob/master/.jabbarc) file.

## Node

It's recommended to install [Node Version Manager](https://github.com/creationix/nvm) and use that to install the correct version of Node. 

If you choose to install Node manually the correct version can be found in the [.nvmrc](https://github.com/build-canaries/nevergreen/blob/master/.nvmrc) file.

**Note for Mac OSX users**, installing nvm via Homebrew is not recommended by the nvm team, you should use their [install script](https://github.com/creationix/nvm#install-script) instead.

## CircleCI CLI

This can be used to validate the CircleCI configuration file is valid before pushing. See https://circleci.com/docs/2.0/local-cli/ for full details on installing and usage.

## Leiningen

The repo includes a [lein.sh](https://github.com/build-canaries/nevergreen/blob/master/lein.sh) script that will automatically download the latest version of Leiningen if you don't already have it installed.

## Mac OSX

These tools can be easily installed on OSX using [Homebrew](http://brew.sh/).

## Windows

The core team has never tried building on a Windows machine. Please help out by updating this section if any special steps are required!

# Starting the server

You can run the [develop.sh](https://github.com/build-canaries/nevergreen/blob/master/develop.sh) script to automatically watch all the sources and recompile, see the script for more information.

```
./develop.sh
```

**Note**, sourcing the develop script (`. ./develop.sh`) seems to cause it to fail and hang. Currently not sure why, if anyone knows why and can supply a fix please submit a PR!

As we serve the static files from the Clojure backend, hot reloading is currently not supported, so you'll need to manually refresh to see any changes in the browser.

Once you are ready, run the [pre-push.sh](https://github.com/build-canaries/nevergreen/blob/master/pre-push.sh) which mimics what the CI server will build.

# Fonts

Google API fonts can be downloaded for local hosting from [localfont](http://www.localfont.com/).

# Icon font

The icon font is from IcoMoon and only includes the current set of icons used. If you wish to include more icons you can upload the [icomoon.json](https://github.com/build-canaries/nevergreen/blob/master/src/client/common/fonts/icons/icomoon.json) file into the [IcoMoon App](https://icomoon.io/app/#/projects) to recreate the Nevergreen project and get the correct set of icons.

To actually update the font in the repo you'll need to: 

1. [Generate Font](https://icomoon.io/app/#/select/font) in the IcoMoon App and download the zip it creates.
1. Overwrite the files in [src/client/common/fonts/icons](https://github.com/build-canaries/nevergreen/tree/master/src/client/common/fonts/icons) with the corresponding files in the fonts folder from the zip
1. Overwrite the contents of [icon_font.scss](https://github.com/build-canaries/nevergreen/blob/master/src/client/common/fonts/icon-font.scss) with the contents of 'style.css' from the zip
    1. Update the paths e.g. `fonts/icomoon.eot` should be updated to `common/fonts/icons/icomoon.eot`
    1. You'll need to fix linting issues such as quote usage
1. Re-download the project from the [IcoMoon projects page](https://icomoon.io/app/#/projects) and update [icomoon.json](https://github.com/build-canaries/nevergreen/blob/master/src/client/common/fonts/icons/icomoon.json) file

# Schema

If you make changes to the store and want those changes to be persisted between loads you will need to update the Configuration in `Configuration.ts`, otherwise your new field will be filtered out on load and imports.

```
npm run build:schema-validator
```

# Import / Export feature

## GitLab

For testing importing/exporting to GitLab locally you can use Docker with:

```
sudo docker run --detach \
        --hostname gitlab.example.com \
        --publish 443:443 --publish 80:80 \
        --name gitlab \
        --restart always \
        gitlab/gitlab-ce:latest
```

# What to work on?

We maintain a [list of issues/features on GitHub](https://github.com/build-canaries/nevergreen/issues). The core team will assign any issues they are working on to themselves, so anything else is fair game. If you want to try tackling an issue, make sure to leave a comment so someone else doesn't also start working on it at the same time.

Conversely if you no longer have the time to work on an issue, please leave another comment so someone can pick up the issue. ❤️

We also have a label [good first issues](https://github.com/build-canaries/nevergreen/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+first+issue%22) that we use to mark issues that would be good for someone new to the codebase to try picking up.

# Some gotchas

## Building/running the client errors

* Try running `ulimit -n` and if this is low (e.g. 256) try updating it with `ulimit -n 1024`.

* Ensure your node version matches the version listed in the [.nvmrc](https://github.com/build-canaries/nevergreen/blob/master/.nvmrc) file.

* If you previously installed node not via `nvm` your path might not get update correctly even if you install node for Nevergreen using `nvm`. Check your `~/.bashrc` or `~/.bash_profile` files to see if they manually add a path to node.

* Try deleting your `node_modules` folder and re-running `npm install`.

* (MacOSX) Make sure `nvm` was installed via their install script and not Homebrew.

* Run `develop.sh` and `pre-push.sh` without sourcing.

# Contributors

* [Christopher Martin](https://github.com/GentlemanHal) - Founder / Developer
* [Ste Cowley](https://github.com/cowley05) - Founder / Developer
* [Joe Wright](https://github.com/joejag) - Founder / Developer
* Doug Stuart - Logo
* [George Gray](https://github.com/mrgeorgegray) - UI
* [Manasi Kulkarni](https://github.com/manasik) - Developer
* [Livingston Samuel](https://github.com/livingston) - UI
* [Jimmy Thompson](https://github.com/jimmythompson) - Developer
* [Michal Olszewski](https://github.com/molszewski) - Developer
* [Darren Haken](https://github.com/darrenhaken) - Developer
* [Vinh Bachsy](https://github.com/vinh0604) - Developer
* [Arunvel Sriram](https://github.com/arunvelsriram) - Developer
* [Rafael Ferreira](https://github.com/rafasf) - Developer
* [Prateek](https://github.com/jainsahab) - Developer
* [Tharun Rajendran](https://github.com/tharun208) - Developer
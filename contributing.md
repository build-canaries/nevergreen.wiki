# Prerequisites

You'll need the follow tools installed to run locally:

* [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Node](https://nodejs.org/)

The following tools are optional:

* [CircleCI CLI](https://circleci.com/docs/2.0/local-cli/)

## JVM

The [SDKMAN!](https://sdkman.io/) is supported and can be used to install the correct JVM version.

If you choose to install the JVM manually the correct version can be found in the [.sdkmanrc](https://github.com/build-canaries/nevergreen/blob/master/.sdkmanrc) file.

## Node

[Node Version Manager](https://github.com/creationix/nvm) is supported and can be used to install the correct version of Node. 

If you choose to install Node manually the correct version can be found in the [.nvmrc](https://github.com/build-canaries/nevergreen/blob/master/.nvmrc) file.

**Note for Mac OSX users**, installing nvm via Homebrew is not recommended by the nvm team, you should use their [install script](https://github.com/nvm-sh/nvm#install--update-script) instead.

## CircleCI CLI

This can be used to validate the CircleCI configuration file is valid before pushing. See https://circleci.com/docs/local-cli/ for full details on installing and usage.

## Leiningen

The repo includes a [lein.sh](https://github.com/build-canaries/nevergreen/blob/master/lein.sh) script that will automatically download the correct version of Leiningen.

# Developing locally

The following major technologies and libraries are used.

* [TypeScript](https://www.typescriptlang.org/)
* [zod](https://github.com/colinhacks/zod)
* [webpack](https://webpack.js.org/)
* [React](https://reactjs.org/)
* [Sass](https://sass-lang.com/)
* [Clojure](https://clojure.org/)
* [Leiningen](https://leiningen.org/)
* [Ring](https://github.com/ring-clojure/ring)

## Running

You can run the [develop.sh](https://github.com/build-canaries/nevergreen/blob/master/develop.sh) script to automatically watch all the sources and recompile, see the script for more information.

```
./develop.sh
```

**Note**, sourcing the develop script (`. ./develop.sh`) seems to cause it to fail and hang. Currently not sure why, if anyone knows why and can supply a fix please submit a PR!

## Verifying changes

Once you are ready, run the [pre-push.sh](https://github.com/build-canaries/nevergreen/blob/master/pre-push.sh) which mimics what the CI server will build.

### Prettier

The repo uses [Prettier](https://prettier.io/) to format all supported files. The `pre-push` script and CI only run prettier check, which will fail the build if any files aren't correctly formatted.

Formatting using prettier is not done automatically. It is recommended to set up your IDE to automatically run prettier for you. You can also run `npm run prettier` to manually format all files using prettier.

### Linting

The client uses [ESLint](https://eslint.org/) to check TypeScript and [Stylelint](https://stylelint.io/) to check Sass.

The server uses [eastwood](https://github.com/jonase/eastwood) to check Clojure.

Any style based rules for the client have been removed from the linters as we use Prettier to format consistently.

### Tests

The client uses [Jest](https://jestjs.io/) and the [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) for writing tests.

The server uses [clojure.test](https://clojure.github.io/clojure/clojure.test-api.html) for writing tests.

Journey tests are written using [Cypress](https://www.cypress.io/).

## Commits

Commit messages should use the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format.

# Features

## State vs Configuration

Data imported or loaded from local storage is considered `UntrustedData`, which is just an object with unknown entries.

The first thing we do with `UntrustedData` data is migrate it, which produces `UntrustedData`.

We define the Redux reducer state using `zod` which gives us runtime types allowing us to verify and filter this `UntrustedData` to `Configuration`.

The `Configuration` is then dispatched as an action, and each reducer uses that to set it's own `State`.

## Migrations

Migrations were based on [Flyway](https://flywaydb.org/) database migrations. They operate entirely on `UntrustedData` and they must mutate the data given rather than return new data. 

Note: the decision to mutate was made as it just turned out trying to write pure migrations resulted in more complicated, harder to read code 🤷

## Hot reloading

As we serve the static files from the Clojure backend, hot reloading is currently not supported, so you'll need to manually refresh to see any changes in the browser.

## Fonts

The Google API fonts were downloaded for local hosting from [localfont](http://www.localfont.com/).

## Icons

Icons are selected and saved from [IcoMoon](https://icomoon.io/app). The downloaded SVG file should be optimised with [SVGR Playground](https://react-svgr.com/playground/).

A base `Icon.tsx` component has been created, so you should just be able to take the optimised `path` and pass it as a child to `Icon` e.g.

```jsx
import React, { ReactElement, SVGProps } from 'react'
import { Icon } from './Icon'

export function MyNewIcon(props: SVGProps<SVGSVGElement>): ReactElement {
  return (
    <Icon {...props}>
      <path fill="#444" d="some path data"/>
    </Icon>
  )
}
```

See existing icons for real examples.

## Backup

### GitLab

For testing importing/exporting to GitLab locally you can use Docker with:

```
sudo docker run --detach \
        --hostname gitlab.example.com \
        --publish 443:443 --publish 80:80 \
        --name gitlab \
        --restart always \
        gitlab/gitlab-ce:latest
```

# CI

The [main CI pipeline is on CircleCi](https://app.circleci.com/pipelines/github/build-canaries/nevergreen). For commits to main the full pipeline will run, for commits to other branches only the first "build" stage will run.

We also run all the tests using [GitHub actions](https://github.com/build-canaries/nevergreen/actions/workflows/nevergreen.yml) for all branches.

Either of these pipelines can be used to check your branch is working as expected. However, you should note the CircleCi pipeline does not run the journey tests for branches.

# What to work on?

We maintain a [list of issues/features on GitHub](https://github.com/build-canaries/nevergreen/issues). The core team will assign any issues they are working on to themselves, so anything else is fair game. If you want to try tackling an issue, make sure to leave a comment so someone else doesn't also start working on it at the same time.

Conversely if you no longer have the time to work on an issue, please leave another comment so someone can pick up the issue. ❤️

We also have a label [good first issues](https://github.com/build-canaries/nevergreen/issues?q=is%3Aissue+is%3Aopen+label%3A%22Good+first+issue%22) that we use to mark issues that would be good for someone new to the codebase to try picking up.

# Some gotchas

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
* [Chris Shepherd](https://github.com/thesheps) - Developer
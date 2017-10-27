*The build instructions here are for the web app. If you are looking for build instructions for mobile app (iOS and Android, [click here instead](https://github.com/binary-com/binary-next-gen/wiki/Mobile-App-Build-Instructions-(iOS---Android)).*

All commands require [yarn](https://yarnpkg.com) to be installed.

## Run Project
*Note: if any of the yarn commands do not work, try prepend `sudo` to the command*
```
git clone https://github.com/binary-com/binary-next-gen.git
yarn install
yarn start
```
Then open localhost:3000 in a browser

## Update to Latest Version

```
git pull
yarn upgrade
```

## Deploy New Web Version

We build with [Gulp](http://gulpjs.com/) and deploy to [GitHub Pages](https://pages.github.com/)

Only accounts with push access of the repo can publish.

```
cd build
npm install or npm update (may need sudo)
gulp deploy
```


## Deploy for QA testing 

```
gulp deploy-test --appId 1256
```

The appId is configurable so that OAuth redirect works correctly.
To register new app id, go here https://developers.binary.com/applications/
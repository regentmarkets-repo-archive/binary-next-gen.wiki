## Run Project

```
git clone https://github.com/binary-com/binary-next-gen.git
npm install or sudo npm install
npm start
```
Then open localhost:3000 in a browser

## Update to Latest Version

```
git pull
npm update (may need sudo)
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
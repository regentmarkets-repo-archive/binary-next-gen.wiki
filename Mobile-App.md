## Prepare Your Environment

```
npm install -g cordova
cordova platform add ios --save
cordova platform add android --save
npm install -g code-push-cli
```


## Running the App - iOS Emulator
```
cordova build ios
```
then after success,

```
cordova run ios
```

the above command apply for other platforms, simply replace ios for the platform name.


## Build new mobile app version

Use [PhoneGap Build](https://build.phonegap.com/)

Then [Install Shared Apps](https://build.phonegap.com/apps/1774436/share)

## Publish an Update

Login to code-push

```
code-push login
```

List our apps:

```
code-push app ls
```

[code-push cli](https://microsoft.github.io/code-push/docs/cli.html)

[code-push and cordova](https://github.com/Microsoft/cordova-plugin-code-push#how-does-it-work)

[Cordova Plugins](https://cordova.apache.org/docs/en/latest/guide/cli/#add-plugins)


## Build new desktop app version

We use [Electron](http://electron.atom.io/) to run as desktop app.

```
npm i electron-prebuilt -g
brew install gnu-tar libicns graphicsmagick
electron
```
[Submit Apache Cordova Applications to the Apple App Store & Google Play](http://www.9bitstudios.com/2016/01/submit-apache-cordova-applications-for-ios-and-android-to-the-apple-app-store-google-play/)

## Prepare Your Environment

```
npm install -g cordova
cordova platform add ios --save
cordova platform add android --save
npm install -g code-push-cli
```


## Run the App in an iOS Emulator

You need an OSX machine with XCode installed

```
cordova build ios
cordova run ios
```

## Run the App in an Android Emulator

You need JDK + Android SDK + emulator images installed

```
cordova build android
cordova run android
```

For other platforms, replace ios for the platform name.

## Prepare a release binary

```
cordova build --release android
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore tick-trade-key.keystore ./platforms/android/build/outputs/apk/android-release-unsigned.apk TickTrade
~/Library/Android/sdk/build-tools/24.0.0/zipalign -v 4 ./platforms/android/build/outputs/apk/android-release-unsigned.apk ./platforms/android/build/outputs/apk/android-release-aligned.apk
```

## Publish an Update

#### Login to code-push

```
code-push login
```

#### List apps

```
code-push app ls
```

#### Publish update
```
code-push release-cordova binary-next-gen-android android
code-push release-cordova binary-next-gen-ios ios
```

## Build new desktop app version

We use [Electron](http://electron.atom.io/) to run as desktop app.

`
npm i electron-prebuilt -g
brew install gnu-tar libicns graphicsmagick
electron
`

Note: To build new windows installer on MAC you must have mono, wine installed using the commands below.

`brew install wine --without-x11
brew install mono`

Note: To build new linux installer on MAC you must have gnu-tar, libicns, graphicsmagick, xz installed. Please run the command below.

`brew install gnu-tar libicns graphicsmagick xz`

For better explanation , please refer [here](https://github.com/electron-userland/electron-builder/wiki/Multi-Platform-Build)

###build .dmg and squirrel windows installer

After you prepare your machine from the explanation above, its time to build the windows, linux and mac installers. to achieve this, simply run

`npm run dist `

The above command generate the desired .dmg , .exe etc in their respective folders. Check inside the dist folder and you would have access to these files. Alternatively , you can run 

`npm run all ` which generate the electron releases and the mobile builds. 

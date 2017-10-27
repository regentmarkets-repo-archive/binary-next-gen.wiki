*If there are inconsistencies with the build instructions here and the one from the [official cordova docs](https://cordova.apache.org/docs/en/latest/), always favor the latter (and hopefully update the documentation here accordingly!).*

# Preliminaries

First, make sure Cordova is installed globally (you can test by typing `cordova -v`):
```
npm install -g cordova
```
Now you can choose either to build for android or iOS. Each of the following sections are self-contained. 

# Build for Android 
## Setup
If this is the first time you are building the app, add the android platform to Cordova:
```
cordova platform add android
```
This will create a `platform/android` folder in your project repository. 

Now some notes before you [install the requirements](https://cordova.apache.org/docs/en/latest/guide/platforms/android/index.html#installing-the-requirements):
 + Install JDK 8 - as of this writing JDK 9 is NOT supported!
 + If you have installed android-sdk via brew, you need to uninstall it or it will conflict with android studio. To uninstall the brew version of android-sdk, enter to terminal:
```
rm -rf /usr/local/Cellar/android-sdk
rm -rf /usr/local/Caskroom/android-sdk
rm /usr/local/share/android-sdk
```
 + You can find the android sdk directory from the sdk manager itself:
![android-sdk-directory](https://bruceoutdoors.files.wordpress.com/2017/10/sdk-link.png)
   Your `~/.bash_profile` should look something like this (place your android SDK directory in ANDROID_HOME:
```
export ANDROID_HOME=/Users/bruce/Library/Android/sdk/
export PATH=${PATH}:${ANDROID_HOME}platform-tools:${ANDROID_HOME}tools
```
 + Once you successfully installed everything, be sure to run `cordova requirements android` in your project directory to check that you have all the required dependencies installed.

## Build & Deploy
Prior to building for Cordova, be sure that you already built the binary webapp. You can do it by running `yarn build` in your project directory.

Now you can build by running the following command in your project directory:
```
cordova build android
```
> NOTE: If you see `spawn EACCESS` errors, run `cordova build android —verbose` to see which directory it fails in and do `chmod 777 “<directory name that spawns EACESS>”`. It is probably gradle or android-sdk.

If there are no errors, the build command will output an apk file. To automatically build and deploy the app to your android device, first plug in your android device (make sure debugging mode is turned on) and enter the following:
```
cordova run android --device
```

# iOS

*TODO...*
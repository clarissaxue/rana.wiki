# How to get started
---
After cloning the project, open a terminal window to the path directory of your project.  For the latest and greatest features, switch to the dev branch by running:

`git checkout dev`

and install the library dependencies.

`npm install`

## Configuration
rana uses [_react-native-navigation_](https://wix.github.io/react-native-navigation/#/) for its application screen navigation purposes.

If you are using a mac and developing on ios, then you must configure your xCode settings to link the _react-native-navigation_ library.

Here is a good tutorial on setting it up as well as how _react-native-navigation_ is set up in the project.
https://www.youtube.com/watch?v=SyyLvs0W86U

## Running the Simulator

If you are running a mac and developing on ios, run:

`npm run ios`
<br/> 
# Debugging
---
[React Native Debugger](https://github.com/jhen0409/react-native-debugger) allows you to debug react-native and redux.

To get started make sure you have **homebrew** installed and run:

`brew update && brew cask install react-native-debugger`

Once you are running the app simulation, run:

`npm run debugger`

This will open an Electron app where you should see 3 components (redux, react-native, and a virtual code editor).

If you are running a mac and developing on ios, you can open up the simulator settings by pressing _**⌘ + d**_ and select _**Debug JS Remotely**_.


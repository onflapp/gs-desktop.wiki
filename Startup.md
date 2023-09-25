# GSDE Startup Procedure

startgsde will manage the startup procedure in following way

## 1. set up environment

If file `$HOME/.gsderc` is found, it will be source before any process starts.
This is good place to configure any env variables or start background processes.

*WARNING:* you must NOT start any interactive tools or apps from here!

## 2. launch apps in your dock

WindowMaker AutoLaunch in your Dock
this can be an app or document / folder

## 3. open other apps or documents

$HOME/Library/Startup
if a file is executable, it will be executed as a shell script
otherwise it gets opened by registered app

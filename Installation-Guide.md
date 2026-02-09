##Overview
** Get Started**

This tutorial will guide you through your interactions with the F-Droid Fastlane Plugin. We will install Java, Android SDK, Fdroidserver, Fastlane and finally the F-Droid Fastlane Plugin.

 **How you'll do it**

You will install Java, download and install the Android SDK, add the Android SDK to the system path, install Fdroidserver, install Ruby, install Fastlane, initialize a Fastlane Project, install the F-Droid Fastlane Plugin.

By the end of this tutorial,you will have a foundational understanding of how the F-Droid Fastlane Plugin is installed and you'll be ready to explore its more advanced use cases.

** What you'll need**

* Latest Ubuntu Version. 
* An internet connection



**## Update packages**

Run the following commands:

```
sudo apt update
```

**## Install Java**

Install the Java Development Kit (JDK). It includes the Java Runtime Environment (JRE) needed to run Java programs, as well as the development tools needed to compile and debug code.
```
sudo apt install default-jdk
```
Once installation is complete, verify success by checking the java version:
```
java -version
```
**##Download and Install Android SDK**

Create a directory to store the download files of the Android SDK:
```
mkdir ~/android-sdk-linux
```
Now move into the directory and Download the Android SDK
```
cd ~/android-sdk-linux

wget https://dl.google.com/android/repository/commandlinetools-linux-6858069_latest.zip
```
Verify the downloaded files:
```
echo "87f6dcf41d4e642e37ba03cb2e387a542aa0bd73cb689a9e7152aad40a6e7a08  commandlinetools-linux-6858069_latest.zip" | sha256sum -c
```
It should display : commandlinetools-linux-6858069_latest.zip: OK

Unzip the downloaded files:
```
unzip ~/android-sdk-linux/commandlinetools-linux-6858069_latest.zip -d ~/android-sdk-linux/
```
Create a subfolder  called `latest:`:
```
mkdir -p ~/android-sdk-linux/cmdline-tools/latest
```
and move the files there
```
mv ~/android-sdk-linux/cmdline-tools/bin ~/android-sdk-linux/cmdline-tools/latest/
mv ~/android-sdk-linux/cmdline-tools/lib ~/android-sdk-linux/cmdline-tools/latest/
mv ~/android-sdk-linux/cmdline-tools/NOTICE.txt ~/android-sdk-linux/cmdline-tools/latest/
mv ~/android-sdk-linux/cmdline-tools/source.properties ~/android-sdk-linux/cmdline-tools/latest/
```
Accept licenses  
Run:
```
~/android-sdk-linux/cmdline-tools/latest/bin/sdkmanager --sdk_root="$ANDROID_HOME" platform-tools "build-tools;30.0.3"
```
note Without this, builds will fail later.

Add ANDROID_HOME permanently to the shell:
```
echo export ANDROID_HOME=$ANDROID_HOME >> ~/.bashrc
```
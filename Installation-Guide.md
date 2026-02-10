# ** Overview**
**# Get Started**

This tutorial will guide you through your interactions with the F-Droid Fastlane Plugin. We will install Java, Android SDK, Fdroidserver, Fastlane and finally the F-Droid Fastlane Plugin.

 **How you'll do it**

You will install Java, download and install the Android SDK, add the Android SDK to the system path, install Fdroidserver, install Ruby, install Fastlane, initialize a Fastlane Project, install the F-Droid Fastlane Plugin.

By the end of this tutorial,you will have a foundational understanding of how the F-Droid Fastlane Plugin is installed and you'll be ready to explore its more advanced use cases.

** What you'll need**

* Latest Ubuntu Version. 
* An internet connection


## Start by:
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

## Install F‑Droid Server and Fastlane Dependencies

### Install fdroidserver  
This package provides the tools needed to interact with F‑Droid repositories.  
```
sudo apt install fdroidserver
```

### Install Ruby and build essentials  
Ruby is required for Fastlane, and the extra libraries ensure compatibility with plugins and native extensions.  
```
sudo apt install ruby-full build-essential cmake pkg-config libssl-dev libssh2-1-dev libgit2-dev libzstd-dev
```

### Alias bundler commands (Ruby 3.2 on Ubuntu)  
Since Ubuntu ships Ruby 3.2, bundler is installed as `bundle3.2` and `bundler3.2`. Alias them for consistency:  
```
echo 'alias bundle=bundle3.2' >> ~/.bashrc
echo 'alias bundler=bundler3.2' >> ~/.bashrc
source ~/.bashrc
```
### Install Fastlane
Create a directory, `fastlane-directory` and move into it:  
```
mkdir fastlane-directory && cd fastlane-directory
```
Inside the directory, create a Gemfile
```
touch Gemfile
```
open the Gemfile: 
```
nano Gemfile
```
Add the following content:
```
source "https://rubygems.org"

gem "fastlane"
gem "bundler"
```
Then save CTRL+O , ENTER then CRTL+X(to exit)

### Install Fastlane  
```
bundle install
```
Note: If you see a `Bundler::PermissionError`, it means Bundler is trying to write to the system gem cache. Either run `sudo bundle install` (system‑wide) or configure Bundler to install gems locally with:
```
bundle config set --local path 'vendor/bundle'
bundle install
```

### Confirm Fastlane installation  
Run:  
```
bundle exec fastlane --version
```
Expected output:
```
fastlane installation at path:
/home/[user]/android-sdk-linux/fastlane-directory/vendor/bundle/ruby/3.2.0/gems/fastlane-2.232.0/bin/fastlane
-----------------------------
[✔] 🚀 
fastlane 2.232.0
```
### Initialize a Fastlane Project
Initialize a Fastlane project and answer the prompts appropriately.
```
bundler exec fastlane init
```
Expected output:
```
✔] 🚀 
[✔] Looking for iOS and Android projects in current directory...
[09:53:59]: Created new folder './fastlane'.
[09:53:59]: No iOS or Android projects were found in directory '/home/ashleyt/android-sdk-linux/fastlane-directory'
[09:53:59]: Make sure to `cd` into the directory containing your iOS or Android app
[09:53:59]: Alternatively, would you like to manually setup a fastlane config in the current directory instead? (y/n)
y
[09:54:06]: -----------------------------
[09:54:06]: --- Welcome to fastlane 🚀 ---
[09:54:06]: -----------------------------
[09:54:06]: fastlane can help you with all kinds of automation for your mobile app
[09:54:06]: We recommend automating one task first, and then gradually automating more over time
[09:54:06]: ------------------------------------------------------------
[09:54:06]: --- Setting up fastlane so you can manually configure it ---
[09:54:06]: ------------------------------------------------------------
[09:54:06]: It looks like your project isn't set up to do automatic version incrementing
[09:54:06]: To enable fastlane to handle automatic version incrementing for you, please follow this guide:
[09:54:06]: 	https://developer.apple.com/library/content/qa/qa1827/_index.html
[09:54:06]: Afterwards check out the fastlane docs on how to set up automatic build increments
[09:54:06]: 	https://docs.fastlane.tools/getting-started/ios/beta-deployment/#best-practices
[09:54:06]: --------------------------------------------------------
[09:54:06]: --- ✅  Successfully generated fastlane configuration ---
[09:54:06]: --------------------------------------------------------
[09:54:06]: Generated Fastfile at path `./fastlane/Fastfile`
[09:54:06]: Generated Appfile at path `./fastlane/Appfile`
[09:54:06]: Gemfile and Gemfile.lock at path `Gemfile`
[09:54:06]: Please check the newly generated configuration files into git along with your project
[09:54:06]: This way everyone in your team can benefit from your fastlane setup
[09:54:06]: Continue by pressing Enter ⏎

[09:54:10]: fastlane will collect the number of errors for each action to detect integration issues
[09:54:10]: No sensitive/private information will be uploaded, more information: https://docs.fastlane.tools/#metrics
[09:54:10]: ----------------------
[09:54:10]: --- fastlane lanes ---
[09:54:10]: ----------------------
[09:54:10]: fastlane uses a `Fastfile` to store the automation configuration
[09:54:10]: Within that, you'll see different lanes.
[09:54:10]: Each is there to automate a different task, like screenshots, code signing, or pushing new releases
[09:54:10]: Continue by pressing Enter ⏎

[09:54:11]: --------------------------------------
[09:54:11]: --- How to customize your Fastfile ---
[09:54:11]: --------------------------------------
[09:54:11]: Use a text editor of your choice to open the newly created Fastfile and take a look
[09:54:11]: You can now edit the available lanes and actions to customize the setup to fit your needs
[09:54:11]: To get a list of all the available actions, open https://docs.fastlane.tools/actions
[09:54:11]: Continue by pressing Enter ⏎

[09:54:13]: ------------------------------
[09:54:13]: --- Where to go from here? ---
[09:54:13]: ------------------------------
[09:54:13]: 📸  Learn more about how to automatically generate localized App Store screenshots:
[09:54:13]: 		https://docs.fastlane.tools/getting-started/ios/screenshots/
[09:54:13]: 👩‍✈️  Learn more about distribution to beta testing services:
[09:54:13]: 		https://docs.fastlane.tools/getting-started/ios/beta-deployment/
[09:54:13]: 🚀  Learn more about how to automate the App Store release process:
[09:54:13]: 		https://docs.fastlane.tools/getting-started/ios/appstore-deployment/
[09:54:13]: 👩‍⚕️  Learn more about how to setup code signing with fastlane
[09:54:13]: 		https://docs.fastlane.tools/codesigning/getting-started/
[09:54:13]: 
[09:54:13]: To try your new fastlane setup, just enter and run
[09:54:13]: $ fastlane custom_lane
```
**## Install F-Droid Fastlane Plugin into the initialized Fastlane Project**
Let's now add the F-Droid Fastlane Plugin into our Fastlane project.

The F-Droid Fastlane plugin is available on Github at https://github.com/PaulMayero/fastlane-plugin-fdroid . To have it installed in the initialized Fastlane project, execute the command below.
```
bundle exec fastlane add_plugin fdroid
```
The fdroid fastlane plugin will be succesfully installed. 
To verify its installation, run the command:
```
bundle exec fastlane fdroid
```
```
Expected Output:
[✔] 🚀 
+---------------------------------------------------------------------------+
|                               Used plugins                                |
+------------------------+---------+----------------------------------------+
| Plugin                 | Version | Action                                 |
+------------------------+---------+----------------------------------------+
| fastlane-plugin-fdroid | 1.0.0   | fdroid_request_app_for_packaging,      |
|                        |         | fdroid_set_up_nightly_repo_on_github,  |
|                        |         | fdroid_set_up_nightly_repo_on_gitlab,  |
|                        |         | fdroid_submit_repo_to_dapper_registry  |
+------------------------+---------+----------------------------------------+

[10:21:36]: ------------------------------
[10:21:36]: --- Step: default_platform ---
[10:21:36]: ------------------------------
+------------------------+
|      Lane Context      |
+------------------+-----+
| DEFAULT_PLATFORM | ios |
+------------------+-----+
[10:21:36]: Could not find lane 'ios fdroid'. Available lanes: ios custom_lane

+---------------------------------------+
|           fastlane summary            |
+------+------------------+-------------+
| Step | Action           | Time (in s) |
+------+------------------+-------------+
| 1    | default_platform | 0           |
+------+------------------+-------------+

[10:21:36]: fastlane finished with errors

[!] Could not find lane 'ios fdroid'. Available lanes: ios custom_lane
```

You have successfully installed the F-Droid Fastlane plugin. Congratulations!

**# ## Next Steps**

You have installed Fastlane, Fdroidserver and the F-Droid Fastlane Plugin. Curious to see what else you can do with F-Droid Fastlane Plugin?
See our how-to guides, packed with instructions to help you achieve specific goals with the F-Droid Fastlane Plugin.

**# ## How-to Guides**
How-to Request an App to be packaged on fdroid.org
1. Create a GitLab account
Go to https://gitlab.com/users/sign_up and register.

Then log in at https://gitlab.com/users/sign_in.
Explanation: F‑Droid’s repositories are hosted on GitLab, so you need an account to interact with them.

2. Create a GitLab Personal Access Token
Navigate to https://gitlab.com/-/user_settings/personal_access_tokens (gitlab.com in Bing).](https://gitlab.com/-/user_settings/personal_access_tokens?page=1&state=active&sort=expires_asc

Create a new token with API scope enabled.You will see a page as below
<img width="1875" height="892" alt="image" src="https://github.com/user-attachments/assets/6f0fe732-1838-45a6-95fe-638bf9bf0736" />

Click on the "Add new token" button. You will now be at the page as below.
<img width="1871" height="983" alt="image" src="https://github.com/user-attachments/assets/fd642f58-a8e8-460c-befc-e17379e8fb01" />


Copy and save the token securely — you’ll need it for Fastlane.

Explanation: The token allows Fastlane to authenticate and request packaging on your behalf.

Create a token called "fdroid-RFP-token". Its description will be "token used to create a Request for packaging issue on f-droid.org". Its scope will be "api Grants complete read/write access to the API, including all groups and projects, the container registry, the dependency proxy, and the package registry." Select the date you'd want the token to expire. By default Gitlab puts the expiry date a year from the the date of creation.

It will be somewhat as below.
<img width="1881" height="893" alt="image" src="https://github.com/user-attachments/assets/c1fb3d05-20e2-453a-8a4a-f9e034413b1c" />





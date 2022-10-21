Thank you for your contribution, it means greatly to me.

In order to contribute to this project, you can fork out this project and follow the setup below to have your own Firebase and Google Map API setup.

# Firebase setup
You will need to setup your own Firebase project, retrieve your own `firebase_options.dart` file in order to run this project

Note: In order to create Firebase project for development profile, you will need to make changes to App ID (for Android), and Bundle ID (for iOS) before following below steps. 

### Update App IDs
For Android:
- Open android/app/build.gradle
- under buildTypes.debug, comment out the line `applicationIdSuffix '.dev'`

For iOS:
- open ios/Runner.xcodeproj/project.pbxproj
- search for line `PRODUCT_BUNDLE_IDENTIFIER = com.nartus.interactiveDiary.dev;`
- change bundle ID in that line to be `com.nartus.interactiveDiary`

IMPORTANT: Do not commit this changes.


### Steps to setup Firebase project
- open link https://console.firebase.google.com/
- Click on Add project to create new project
- In step 1, give a name to your project, then click Continue
- In step 2, just simply click Continue. Google Analytic is enabled by default, but that's fine.
- In step 3, select an account for your Analytic account. You can either choose any currently available account, or create new account. Finally, click Create Project to complete creating new project

### Steps to create Flutter app in Firebase Project
- Open your newly created Firebase Project
- Click on Flutter icon in list of icons to create your Flutter project
- Follow on-screen instruction to create new Flutter app for your project
- Skip step 3 from the on-screen instruction, as it's already included in my source code.

**NOTE:**
If there’s issue running any commands during Firebase CLI setup, try to logout to your firebase, then login again.

To logout, use command `firebase logout`

And to login again, use command `firebase login`, then follow instructions on the web

### Add Firebase setup to the app
* After generating `firebase_option.dart`, copy that file to `lib/firebase_option.dart`
* You will need to download `google-services.json` from the Firebase Android app, and put it in `android/google-services.json`
* You also need to download file `GoogleService-Info.plist` and put it in `ios/Runner/GoogleService-Info.plist`

# Google Map API setup
You need to create your own Google Map API for this project. If you have completed Firebase App setup above, chances are that you already have your Map SDK enabled.

### Enable Google Map SDK
- Go to [[Google Developers Console]().](https://console.cloud.google.com/)
- Choose the project that you want to enable Google Maps on.
- Select the <img width="34" alt="Screen Shot 2022-08-14 at 5 22 10 pm" src="https://user-images.githubusercontent.com/17781268/184526749-0151becf-e690-45f3-8b0b-f6cc01a0331e.png"> icon on the top left corner, scroll down to Other Google Products, and select Google Maps Platform, then click APIs
- To enable Google Maps for Android, select "Maps SDK for Android" in the "Additional APIs" section, then select "ENABLE".
- To enable Google Maps for iOS, select "Maps SDK for iOS" in the "Additional APIs" section, then select "ENABLE".
- Make sure the APIs you enabled are under the "Enabled APIs" section.

### Create Google API Key
- Go to [[Google Developers Console]().](https://console.cloud.google.com/)
- Choose the project that you want to enable Google Maps on.
- Select the <img width="34" alt="Screen Shot 2022-08-14 at 5 22 10 pm" src="https://user-images.githubusercontent.com/17781268/184526749-0151becf-e690-45f3-8b0b-f6cc01a0331e.png"> icon on the top left corner, scroll down to Other Google Products, and select Google Maps Platform, then click Credentials
- Click Create Credentials to create new credentials, then select API Key
- The created API key is unrestricted, you can use this key directly or continue to restrict your API key

NOTE: If you choose to restrict your API key, each key will be used for 1 platform (Android or iOS), which means you will need to create 2 keys, 1 for each platform, and restrict them using the steps below

### Restrict API Key (Optional)
**Steps to restrict API key for Android App only**
- in your list of API keys, click the 3 vertical dots next to SHOW KEY in your key's row, then select Edit API Key
- Change the name of your API key to a more meaningful name, eg: Android Map API Key
- under Application Restrictions, select 'Android apps'
- Under Restrict usage to your Android App, click on Add an item
- in Package name, enter this package name `com.nartus.interactiveDiary.dev`
- generate your SHA-1 certificate fingerprint from your Android debug key, and copy SHA-1 certificate fingerprint here
- click DONE

Restrict APIs (optional)
- Under API restrictions, select Restrict key
- open Select APIs dropdown menu, and select Maps SDK for Android

**Steps to restrict API key for iOS App only**
- in your list of API keys, click the 3 vertical dots next to SHOW KEY in your key's row, then select Edit API Key
- Change the name of your API key to a more meaningful name, eg: iOS Map API Key
- under Application Restrictions, select 'iOS apps'
- Under Accept request from and iOS application with one of these bundle identifiers, click on Add an item
- in Bundle ID, enter this bundle ID `com.nartus.interactiveDiary.dev`
- click DONE

Restrict APIs (optional)
- Under API restrictions, select Restrict key
- open Select APIs dropdown menu, and select Maps SDK for iOS

### Add Map API key to the app
After creating Map API keys, add Map API key to the app by following steps below,

**For Android app**
Create file appconfig.properties in folder android/, with content

MAP_API_KEY=*Android Map API key*

Use your Map API key here

**For iOS app**

Create file AppConfig.xcconfig in file ios/Flutter/, and add this content

MAP_API_KEY=*iOS Map API key*

Use your Map API key here

### Other setup
For iOS, there’s still another key need to be added to AppConfig.xcconfig

REVERSED_CLIENT_ID=*REVERSED_CLIENT_ID* from GoogleService-Info.plist

# Build the app
Apart from above configs for Firebase and Map, the app also depends on other dependencies that you need to run build_runner to generate them.

There are scripts available under scripts, use them to generate dependencies needed.
* generate_dependencies.sh: to generate dependencies needed to run the app
* check_code_coverage.sh: check code coverage locally using lcov. To use this script, you need to install lcov to your local machine.

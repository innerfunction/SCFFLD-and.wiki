This page gives brief instructions on how to use SCFFLD in a new Android Studio project.

## 1. Create the project
Open Android Studio; select _File > New > New Project_, enter an app name and select a location for the project. Click _Next_ and select an SDK to use; click _Next_ again and select _Add no activity_ on the _Add activity..._ step. Click _Finish_ to create the project.

## 2. Install SCFFLD
Follow the instructions on the [installation page](Installation) to include SCFFLD in the new project.

## 3. Create a root view configuration
First you need to add an _assets_ folder to the project. In the _Android_ view of the project finder, right click on the _app_ entry and select _New > Folder > Assets Folder_, and then click _Finish_ in the dialog that opens. Next, right click on the _assets_ folder and select _New > Directory_. Enter _SCFFLD_ as the name of the new directory and click _OK_ to create. Right click on the _SCFFLD_ folder and repeat the process to create a new folder named _patterns_. At the end, you should have the directory structure _assets/SCFFLD/patterns_.

Create a new file within the _patterns_ folder and name it _RootView.json_. Copy the following JSON into the file:
```json
{
    "-type": "WebView",
    "content": "<h1>Hello World!</h1>"
}
```

## 4. Edit the app manifest
Open the app's _AndroidManifest.xml_ file and make replace its `<application>` element with the following:
```xml
    <application
        android:name="com.innerfunction.scffld.app.SCFFLDApplication"
        android:label="@string/app_name"
        android:theme="@style/Theme.AppCompat.Light.NoActionBar" >
        
        <activity
            android:name="com.innerfunction.scffld.app.ViewControllerActivity"
            android:label="@string/app_name"
            android:screenOrientation="portrait" >

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>
```

This tells the app to use the _SCFFLDApplication_ class as the app's application class, and to launch the app using the _ViewControllerActivity_ activity class.

## 5. Build and run the app
Build and run the app as normal. When the app loads it should display a blank white screen with the text Hello World! displayed at the top.

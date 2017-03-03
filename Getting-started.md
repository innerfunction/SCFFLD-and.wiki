This page gives brief instructions on how to use SCFFLD in a new Android Studio project.

## 1. Create the project
Open Android Studio; select _File > New > New Project_, enter an app name and select a location for the project. Click _Next_ and select an SDK to use; click _Next_ again and select _Add no activity_ on the _Add activity..._ step. Click _Finish_ to create the project.

## 2. Install SCFFLD
Follow the instructions on the [installation page](Installation) to include SCFFLD in the new project.

## 3. Create a root view configuration
Find the directory _app/src/main_ in Studio's _Project Files_ finder tab. Right click on it and select _New > Directory_ and name it _assets_. Repeat the process to create a folder named _SCFFLD_ within the _assets_ folder, and then a folder named _patterns_ within the _SCFFLD_ folder. At the end, you should have a directory path _app/src/main/assets/SCFFLD/patterns_.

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
        android:label="@string/app_name" >
        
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

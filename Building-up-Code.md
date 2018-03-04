Assuming you have correctly setup 
* Git
* Gradle
* Android Studio

Follow the steps below to get project up and running on the emulator or device.

**1. Clone the Repository**
By using 
* Using HTTP : **git clone https://github.com/openMF/Fineract-CN-mobile.git**.

* Using SSH : **git clone git@github.com:openMF/Fineract-CN-mobile.git**. 
[[images/clone_fineract_CN_mobile.png]]

**2. Open in Android Studio**

**4. Click on 'Open an existing Android Studio project'**
[[images/open_existing_project.png]]

**5. Browse to the directory where you cloned Fineract-CN-mobile repo and Click OK**
[[images/browse_project.png]]

**6. Let Android studio Import the project and Perform Gradle Initialisation, if any Error due to VCS Pops Up, click on Ignore Option**
[[images/project_sync_and-seup_vcs.png]]

**7. After gradle tasks finish you will something like this** (You might need to Sync Gradle Files and Build the project manually. For that Click Build -> Rebuild the Project)
[[images/gradle_task_finsihed.png]]

**8. Now Connect your Android Phone and Run the Project by clicking on this play button or (Ctrl + R - on Windows & ^R on Mac)**
[[images/run_app.png]]

**9. Now Choose your device to run the project on. (Click on Use same device for future launches)**

![Choose Launch Device](http://s23.postimg.org/z287afhvf/Screen_Shot_2014_06_23_at_11_29_18_am.png)

**10. Wait for a few seconds and app should start on your device**

I prefer [Genymotion](http://www.genymotion.com/) - Android Emulator it is faster than the emulator Shipped with ADT Bundle.

# Common Errors and their Fixes

## Project SDK Not Defined
1. Close current Project (File->Close project)

You'll get a Welcome to Android Studio Dialog. In that:

2. Click on Configure -> Project Defaults -> Project Structure

3. Click on SDKs in the left column

4. In the middle column Click on Android SDK (with Android icon) OR click + on the top if you don't see an entry with Android icon.

5. Change SDK Home Path and select valid Target

[Android Studio - How to Change Android SDK Path - Stack Overflow ](http://stackoverflow.com/questions/16581752/android-studio-how-to-change-android-sdk-path)
***
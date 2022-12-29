Once you have created a set of segments you would like to make an APK from, you will need to:

 * Copy the segment files to the APK
 * Create a room file (possibly based on Quick Test settings)
 * Create a level XML file
 * Add your level to `game.xml`

If you know how to navigate folders and edit text files, you can probably skip some of this guide.

## What are we doing?

Android ships apps in "packages" that contain the data and libraries needed for the application to work. To distribute your custom segments and load them in game, you need to create an Android package, also called an APK.

To do this, we download a normal Smash Hit APK and add our segments into it.

## Copy segments to the APK

To start, you will want to download [APK Editor Studio](https://qwertycube.com/apk-editor-studio/) if you have not already. It lets you easily edit and save modified APK files, and we will use it here.

Also, if you don't already have a default Smash Hit APK file, you need to [download one](https://archive.org/download/smash-hit-apk/Smash%20Hit%201.4.2.apk).

![image](https://user-images.githubusercontent.com/73200930/210014284-ac83f7b1-2253-4794-b7d2-6997f7ece504.png)

To start, open APK Editor Studio. Click the folder in the top left and browse to the Smash Hit APK, then open it:

![image](https://user-images.githubusercontent.com/73200930/210015118-741e1710-d483-4046-bbe5-65fea52e58f6.png)

Once it is open, wait a few seconds and it will have loaded:

![image](https://user-images.githubusercontent.com/73200930/210015256-9022f90f-6181-4741-b25a-9b19415b647d.png)


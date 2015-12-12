# Prerequisites
You should be familiar with Android SDK.

# 1. Using Android Studio
From v5.2, the OSMBonusPack library is now available as an AAR. 
It is not available on Maven Central. 

## 1.1 Including using JitPack
From v5.6, OSMBonusPack is available through JitPack. 

In the build.gradle of your Project (top level), add the jitpack repository: 

    repositories { 
         ...
         maven { url "https://jitpack.io" }
    }

Then in the build.gradle of your app, add this dependency:

    dependencies {
        ...
        compile 'com.github.MKergall.osmbonuspack:OSMBonusPack:v5.6'
    }

and that's it. 

## 1.2 Including as a local lib

- In Releases, download the latest osmbonuspack.aar file (osmbonuspack_v5.6.aar)
- create a "libs" directory at the root of your project, and copy the file inside. 
- No need to copy default resources for bubbles, as they are already included in the AAR. 
- No need to copy other libraries. 

In your build.gradle, add the following lines:

    repositories {
        mavenCentral()
        flatDir {
          dirs 'libs'
        }
    }

Then set the following dependencies: 

    dependencies {
        compile(name:'osmbonuspack_v5.6', ext:'aar')
        compile 'org.osmdroid:osmdroid-android:5.0.1@aar'
        compile "com.android.support:support-v4:22.2.0"
        compile 'org.apache.commons:commons-lang3:3.3.2'
        compile 'com.google.code.gson:gson:2.3'
        compile 'com.squareup.okhttp:okhttp:2.6.0'
    }

# 2. Using Eclipse (deprecated)

We assume that you have an Android project created. 

First of all, you must include osmdroid library in your Android project.
Refer to [osmdroid](https://github.com/osmdroid/osmdroid) documentation.

OSMBonusPack jars from v5.5 are based on osmdroid v5.0.1

(OSMBonusPack jars from v5.1 to v5.4 are based on osmdroid v4.3;
OSMBonusPack jars from v4.5 to v5.0 are based on osmdroid v4.2;
OSMBonusPack jars from v4.2.6 to v4.4 are based on osmdroid v4.1)

Take care to:
  * put the osmdroid.jar in a "libs" directory
  * configure the Build Path of your project so that osmdroid.jar appears in the "Referenced Libraries"
  * set-up the permissions required by osmdroid in your AndroidManifest.xml (OSMBonusPack doesn't requires anything more than osmdroid).

Done? OK. Now you have to include the lib. 

[Download](https://github.com/MKergall/osmbonuspack/releases) the latest version of osmbonuspack.jar

Copy it in the "libs" directory of your project, with osmdroid.jar.

Right-click on the project, "Build Path", "Configure Build Path...", "Add JARs...".

Select osmbonuspack.jar in libs, and click OK.
It's added to the "Referenced Libraries", ready-to-use.

Following exactly the same method, you will also have to add the following libs:
  * The Google-gson parser: [gson-2.2.4.jar](https://code.google.com/p/google-gson/downloads/list)
  * The Apache Commons Lang: [commons-lang3-3.3.2.jar](http://commons.apache.org/proper/commons-lang/)

You can get all of them [here](https://code.google.com/p/osmbonuspack/source/browse/#svn%2Ftrunk%2FOSMBonusPack%2Flibs).

If you are going to use standard OSMBonusPack "bubbles", browse the source, go to OSMNavigator code repository, and download in your project resources the following files:
  * For a white bubble:
    * drawable-mpi/bonuspack\_bubble.9.png
    * layout/bonuspack\_bubble.xml
  * For a dark-grey bubble:
    * drawable-mpi/bonuspack\_bubble\_black.9.png
    * layout/bonuspack\_bubble\_black.xml
  * For the "more info" button:
    * drawable/btn\_moreinfo.xml
    * drawable-mpi/moreinfo\_arrow.png
    * drawable-mpi/moreinfo\_arrow\_pressed.png


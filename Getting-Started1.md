Here you can find information on how to extend this core to make your own modules using AWARE core. Modules are usually meant to be sensors.

After creating your android module add the lines below in your root `build.gradle` at the end of repositories:

```gradle
allprojects {
    repositories {
        // Other repositories..

        maven { url 'https://jitpack.io' }
    }
}
```
Add the dependency on your android module `build.gradle` file.

```gradle
dependencies {
    //Other dependencies

    api 'com.github.awareframework:com.aware.android.core:master-SNAPSHOT'
}
```

Now you are all set for implementing your own special AWARE module!
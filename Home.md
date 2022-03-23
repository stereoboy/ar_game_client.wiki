## Component and SDK Tool Description
| Name    |  Version |
| --- | --- |
| Android Studio | 4.2.2 |
| Android Gradle Plugin | 3.2.1 |
| Gradle | 4.8.1 |
| NDK | 21.4.7075529 |
| dlib | v19.23 |
| opencv | 4.5.5 |

* Android Studio-AGP-Gradle Version reference
  * https://developer.android.com/studio/releases/gradle-plugin

## Build
* download Opencv 4.5.5 at the top-level
```
$ tree -d -L 1
.
|-- app
|-- dlib
|-- gradle
|-- opencv-4_5_5-android-sdk
`-- vision

```
## Target Hardware
* Pixel 1
  * https://en.wikipedia.org/wiki/Pixel_(1st_generation)

## References
### Camera Handling
* Legacy Camera Sample Code
  * https://github.com/googlearchive/android-Camera2Basic
* Official Camera Sample Applications
  * https://github.com/android/camera-samples
  * https://github.com/android/camera-samples/tree/main/Camera2Basic
* Official NDK Samples
  * https://github.com/android/ndk-samples
* Blog Articles
  * https://www.inducesmile.com/source-code/android/how-to-create-android-opencv-camera-app-and-image-capture/
     * https://github.com/HenryChigbo/OpenCVExample
  * https://stackoverflow.com/questions/40353706/lacking-privileges-to-access-camera-service-in-android-6-0
     * https://github.com/mjohn123/Camera2APIM
* Request app permissions
  * https://developer.android.com/training/permissions/requesting

### OpenCV
* Official Manual (but deprecated)
* https://docs.opencv.org/2.4/doc/tutorials/introduction/android_binary_package/O4A_SDK.html

### Face Detection Feature
* Face Detection work only on Hardware (Google Pixel 1) not on AVD.

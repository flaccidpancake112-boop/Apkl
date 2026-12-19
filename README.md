# Solar Remote
Native Android source project. Open in Android Studio with JDK 17 and Android SDK 35, sync Gradle, then Build > Build APK(s). Install the debug APK on a POCO with a supported built-in IR emitter.

The original Homehop codes are unknown. This app transmits standard 38 kHz NEC frames using Android ConsumerIrManager. It includes 105 unverified candidate address/command pairs and manual hexadecimal input. Point at the light, transmit a candidate, observe the result, and save the code to the corresponding button. Buttons are deliberately unassigned initially. If the light uses another protocol or RF, this app will not control it. No network permission required. Source has not been compiled or hardware tested in this environment.

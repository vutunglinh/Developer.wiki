Tutorial set up IntelliJ IDEA with Android SDK include C++:\n
Download IntelliJ IDEA Community version from website: https://www.jetbrains.com/idea/download/#section=windows
Set up IDE one by one normally.
Open IDE and open according the following link: Settings>Appearance&Behavior>System Settings>Android SDK. Select Android Location.
For C++ compiler in Cmake and Android NDK, go to tab SDK Tools and select CMake and NDK and ok to set up C++ in Android.
Donwload Ninja Component for Cmake: https://github.com/ninja-build/ninja/releases
Exact file ninja-win.zip to C:\ninjar-win\.
Open This PC>Advanced system settings>Environment Variables. Add C:\ninjar-win\ to Variable Path in System variabbles.
Download C/C++ plugin for IntelljJ IDEA : https://plugins.jetbrains.com/plugin/1373-c-c-
Open CppTools.zip file: META-INF>plugin.xml, set until-build = "" and save.
Open Settings>Plugins>Install Plugin from Disk and browse the location of CppTools.zip.
Ok and Restart IDE




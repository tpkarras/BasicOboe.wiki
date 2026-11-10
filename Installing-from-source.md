1. Clone the repository.
2. Change directory into repository and move folder "bridge" to project folder
3. Insert `include(":bridge")` in your project's **settings.gradle.kts** module
4. Make sure `mavenLocal()` is included at the very top of the **repositories** section of the **dependencyResolutionManagement** section
5. Sync the gradle and wait for process to finish
6. In your projects terminal, execute `.\gradle clean publishToMavenLocal`
7. In Android Studio, Navigate to the **Files** menu and click on **Invalidate Caches...**
8. Check **Clear file system cache and Local History** and click **Invalidate and Restart**
9. Include `implementation(libs.basicoboe)` or `implementation("org.tpkarras:BasicOboe:0.0.1")` *(or `implementation("org.tpkarras:BasicOboe:0.0.1-debug")` for the debug variant)* in the **dependencies** section of your app's **build.gradle.kts**
10. Sync the gradle and wait for process to finish

Happy coding.
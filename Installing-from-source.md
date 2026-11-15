1. Clone the repository and import it into Android Studio or let Android Studio clone and import the project for you.
2. In the project's terminal, execute `.\gradlew clean publishToMavenLocal`
3. In Android Studio, Navigate to the **Files** menu and click on **Invalidate Caches...**
4. Check **Clear file system cache and Local History** and click **Invalidate and Restart**
5. Include `implementation(libs.basicoboe)` or `implementation("org.tpkarras:BasicOboe:0.0.2")` *(or `implementation("org.tpkarras:BasicOboe:0.0.2-debug")` for the debug variant)* in the **dependencies** section of your app's **build.gradle.kts**
6. Sync the gradle and wait for process to finish

Happy coding.
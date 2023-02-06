1. Make sure you have the appropriate version of Gradle installed from the `gradle/wrapper/gradle-wrapper.properties` file. I use [SDK Man](https://sdkman.io/) to manage this.

* `sdk list gradle`
* `sdk install <version>`
* `sdk use <version>`

2. Make sure to bump the version numbers in `FanMaker/build.gradle` for both the `versionName` and `getVersionName`.

3. `cd FanMaker`

4. Run `gradle build`

5. Run `gradle publish`
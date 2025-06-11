1. Make sure you have the appropriate version of Gradle installed from the `gradle/wrapper/gradle-wrapper.properties` file. I use [SDK Man](https://sdkman.io/) to manage this.

* `sdk list gradle`
* `sdk install gradle <version>`
* `sdk use gradle <version>`

2. Make sure to bump the version numbers in `FanMaker/build.gradle` for both the `versionName` and `getVersionName`. 

In versions < 2.0.0
As well as the `X-FanMaker-SDK-Version` sent in:
 * `FanMaker/src/main/java/fanmaker/sdk/FanMakerSDKWebview.kt`
 * `FanMaker/src/main/java/fanmaker/sdk/FanMakerSDKWebviewFragment.kt`

In versions >= 2.0.0
Update the `var version: String = "x.x.x"` in the `FanMaker/src/main/java/fanmaker/sdk/FanMakerSDK.kt`

Finally the `com.fanmaker.sdk:fanmaker:<x.x.x>` in app/build.gradle.

3. Run `./gradlew :FanMaker:build`

4. Run `./gradlew :FanMaker:publish`
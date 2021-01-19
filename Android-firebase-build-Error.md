# Android 에서 Firebase SDK 설치시 오류

1) 프로젝트 레벨 `build.gradle` 
- com.android.tools.build:gradle:3.5.0 버전으로 다운 그레이드


2) gradle/wrapper/gradle-wrapper.properties
- distributionUrl=https\://services.gradle.org/distributions/gradle-5.6.2-all.zip 버전 다운그레이드

3) app 레벨 `build.gradle`

```
defaultConfig {
...
        multiDexEnabled true
}

dependencies {
    implementation 'com.android.support:multidex:1.0.3'
}

```
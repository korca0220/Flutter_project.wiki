# IOS build setup (pod)

### Flutter package re-install
- [X] flutter clean
- [X] flutter pub get

## Pod setup
- [X] ios 디렉토리로 이동 후 Podfile.lock, Pods 삭제
- [X] Runner.xcodeproj Xcode로 열음
- PROJECT 탭에 `Runner` 선택
- info 탭에서 `iOS Deployment Taget` 버전 변경 (최신으로)
- [X] pod repo updates
- [X] pod update
- [X] pod install

이후 다시 실행



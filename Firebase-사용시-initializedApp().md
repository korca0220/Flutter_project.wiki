Firebase 를 사용하기 위해선 초기화를 먼저 해줘야 한다.

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  runApp(FlashChat());
}
```

`₩WidgetsFlutterBinding.ensureInitialized();` 의 경우 main()에서 비동기 메서드를 사용하기 위해사용.
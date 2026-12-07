# Monitor Local Notification

Monitor Local Notification is a helper package that shows a persistent local
notification with live stats from the `monitor` package. Tapping the
notification opens the Monitor viewer.

## Installation

```yaml
dependencies:
  monitor_local_notification: ^0.2.0
```

```bash
flutter pub add monitor_local_notification
```

### Android setup

This package depends on `flutter_local_notifications` 23, which requires the
following in your Android app:

- Android Gradle Plugin (AGP) 9.1.1 or later (Flutter recommends 9.3.1 or later), with
  [built-in Kotlin](https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers)
- `compileSdk = 37` or later
- Core library desugaring enabled

In `android/app/build.gradle.kts`:

```kotlin
android {
    compileSdk = 37

    compileOptions {
        isCoreLibraryDesugaringEnabled = true
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
}

kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17
    }
}

dependencies {
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")
}
```

See the [example app](example/android) for a complete setup.

## Usage

Initialize Monitor and register the navigator key:

```dart
import 'package:material_ui/material_ui.dart';
import 'package:monitor/monitor.dart';
import 'package:monitor_local_notification/monitor_local_notification.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  Monitor.navigatorKey = GlobalKey<NavigatorState>();
  Monitor.init();

  await MonitorLocalNotification.instance.startWithPermissions();

  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      navigatorKey: Monitor.navigatorKey,
      home: const Scaffold(body: Center(child: Text('Monitor App'))),
    );
  }
}
```

### Customization

```dart
await MonitorLocalNotification.instance.startWithPermissions(
  config: const MonitorNotificationConfig(
    notificationId: 9100,
    channelId: 'monitor_stats',
    channelName: 'Monitor Stats',
    channelDescription: 'Live Monitor stats',
    updateDebounce: Duration(milliseconds: 800),
  ),
);
```

## Notes

- The persistent (ongoing) notification is supported on Android. On iOS, the
  notification is updated but may not be truly persistent due to platform
  limitations.
- The notification tap handler uses `showMonitor()`, so
  `Monitor.navigatorKey` must be set on your `MaterialApp`.
- This package depends on `flutter_local_notifications` ^23.0.4.

## License

Apache-2.0. See `LICENSE` for details.

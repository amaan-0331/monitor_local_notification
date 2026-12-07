## 0.2.0

- Add `startWithPermissions` convenience method
- Use `InboxStyleInformation` for Android notifications, with new configuration options
- Require `monitor` ^2.0.0, which uses the standalone `material_ui` package
- Migrate from `package:flutter/material.dart` to `material_ui`
- Require Flutter 3.47.0 or later and Dart 3.13.0 or later
- **Breaking:** Upgrade `flutter_local_notifications` to ^23.0.4. Android apps now need
  AGP 9.1.1 or later with built-in Kotlin, `compileSdk` 37 or later, and core library
  desugaring. See the README for the setup.
- Migrate the example app to AGP 9.3.1, built-in Kotlin, Gradle 9.7.1 and `compileSdk` 37
- Upgrade `very_good_analysis` to ^11.1.0

## 0.1.0

- Initial release with persistent Monitor stats notification.

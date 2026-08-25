# SwiftServo

SwiftServo is a SwiftUI starter application for experimenting with servo
control interfaces on Apple platforms. The project currently provides the
application shell and a small `ContentView`; hardware transport and control
surfaces are intentionally left as the next layer of the design.

## Open and run

1. Open `SwiftServo.xcodeproj` in Xcode on macOS.
2. Select the `SwiftServo` scheme and an iPhone simulator or a connected test
   device.
3. Build and run with **Product → Run** (`⌘R`).

The app has no external package dependencies. A simulator is useful for
building the SwiftUI layout, while a physical device is required for future
Bluetooth or accessory integration.

## Project structure

| Path | Responsibility |
|---|---|
| `SwiftServo/SwiftServoApp.swift` | SwiftUI application entry point |
| `SwiftServo/ContentView.swift` | Initial screen and the place to add controls |
| `SwiftServo/Assets.xcassets` | App assets and color resources |
| `SwiftServo.xcodeproj` | Xcode targets, schemes, and build settings |

## Suggested next slice

Keep hardware access behind a small observable model rather than calling
CoreBluetooth or a servo SDK directly from a view. That makes the UI previewable
and leaves room for a fake transport in unit tests:

```text
SwiftUI view → ServoController protocol → Bluetooth or mock transport
```

Before opening a pull request, build the app in Xcode and verify previews in
both light and dark appearance. When a controller is added, include tests for
command bounds, disconnect handling, and recovery after a failed write.

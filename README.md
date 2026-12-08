# AngleLab Mobile

**AngleLab Mobile** is an Android pool/billiards shot-visualisation overlay. It places a transparent geometry layer above a pool game so you can position a table frame, inspect reflected shot paths, and adjust aiming guides while keeping the game visible underneath.

> AngleLab is an independent, third-party utility. It is not affiliated with, endorsed by, or supported by any pool game publisher.

## Features

- **Transparent overlay:** displays shot geometry over another app without replacing the game screen.
- **Edit and play-through modes:** edit the overlay when you need to move controls; switch to play-through mode to let taps reach the game underneath.
- **Adjustable inner table:** position and resize the calculation table, and lock its borders when calibrated.
- **Precision handle and target:** drag the white precision handle beyond the inner table walls, while the green calculation point stays inside the table.
- **Reflection route visualisation:** view reflected shot paths and bounce points, choose AUTO or a specific table edge, and cycle through available paths.
- **Shot power presets:** compare route previews at 100%, 75%, and 50% power.
- **Opacity control:** adjust the drawing overlay's visibility.
- **Local calibration:** settings are saved locally on the device.
- **Offline interface:** the geometry interface is bundled with the app.

## How to Use

1. Open AngleLab Mobile.
2. Grant **Display over other apps** permission.
3. Tap **Start AngleLab overlay**.
4. Switch to your pool game.
5. Tap the floating `∠ EDIT` button to enter EDIT mode.
6. Move the white precision handle and adjust the table.
7. Select the reflection edge, power, and path.
8. Tap the floating control again to switch to PLAY THROUGH mode.

The overlay starts in play-through mode so touches can reach the app underneath.


## Install on Android

1. Transfer the APK to your phone.
2. Open the APK and allow installation from unknown sources if Android asks.
3. Install and open AngleLab Mobile.
4. Grant **Display over other apps** permission.
5. Tap **Start AngleLab overlay**.
6. Switch to your pool game.

An ongoing Android notification may appear while the overlay is active. This is expected.

## Permissions

The application declares:

- `SYSTEM_ALERT_WINDOW` — display over other apps.
- `FOREGROUND_SERVICE` — keep the overlay service running.
- `FOREGROUND_SERVICE_SPECIAL_USE` — declare the overlay service type.
- `POST_NOTIFICATIONS` — foreground-service notification support.

Android device manufacturers may impose additional battery or background activity restrictions.


## No-Ban Disclaimer

AngleLab is designed as an on-screen aiming and geometry overlay. **It does not provide a no-ban guarantee.**

Third-party games set and enforce their own rules, and their policies toward overlays or companion tools can change. Check the rules of the game you use and use AngleLab at your own discretion.

## Bug Reports

When reporting an issue, please include:

- Phone model and Android version.
- Pool game and screen resolution.
- Steps to reproduce the problem.
- Whether it happens in EDIT mode, PLAY THROUGH mode, or both.
- A screenshot or screen recording with personal information hidden.

Never post account passwords or sensitive personal details.


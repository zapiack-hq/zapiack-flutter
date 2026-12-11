# Changelog

All notable changes to zapiack are listed here. Versions follow [semantic versioning](https://semver.org).

## 0.3.2

- Needs Zapiack for Android 0.3.2, which stops laid-out notifications being cut off while collapsed.

## 0.3.1

- Needs Zapiack for Android 0.3.1, which fixes extra text lines not showing and makes laid-out notifications fit the screen.

## 0.3.0

- Needs Zapiack for Android 0.3.0. Urgent pushes drop down from the top on Android.
- Laid-out designs: extra text with its own style, shaped pictures, up to six buttons with icons (your own too, on Android), round and raised buttons.

## 0.2.1

- Voice & Video is in pilot beta. An account needs access before it can create a room, start a call or mint a call token; until then those requests fail with HTTP 403 and the error code `calls_pilot_access_required` (`ZapiackError.code`, the same in every SDK). Request access in the Zapiack dashboard under Voice & Video.

## 0.2.0

This package now depends on `flutter_webrtc` (the WebRTC engine for calls), which adds the native WebRTC library to every app that uses `zapiack`, push-only apps included. Nothing else about push or Realtime changes.

- Calls: `ZapiackCall` (`createZapiackCall`), voice and video for one-to-one and group calls on Android and iOS: microphone, camera (front and back), screen sharing, mute, speaker, and recovery when the phone changes network. The mediasoup client is written for this SDK; the WebRTC engine is `flutter_webrtc`, now a dependency of this package.
- Realtime: `ZapiackRealtime.request` asks a Zapiack service something over the connection, and `RealtimeException.reason` carries the service's word for a refusal.
- Realtime: `ZapiackRealtime` for live messages over one WebSocket (pure Dart): channels, presence, signals, resume after a dropped connection.

## 0.1.0

First release.

Push for Flutter on iOS and Android, as a thin bridge over the native libraries.

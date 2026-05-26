<div align="center">

# MultiPanelLandscapeRRO

**A fully declarative multi-panel landscape infotainment UI for Android Automotive OS, powered by the  [Scalable UI framework](https://source.android.com/docs/automotive/scalableui).**

[![AAOS](https://img.shields.io/badge/AAOS-Baklava%20(API%2036)-3DDC84?logo=android&logoColor=white)](https://source.android.com/docs/automotive)
[![Scalable UI](https://img.shields.io/badge/framework-Scalable%20UI-blue)](https://source.android.com/docs/automotive/scalableui)
[![Overlay Type](https://img.shields.io/badge/overlay-RRO-orange)](https://source.android.com/docs/core/runtime/rros)
[![Zero Code](https://img.shields.io/badge/Java%2FKotlin-0%20lines-success)](#project-stats)


`15 panels` · `54 states` · `93 transitions` · `280 dimensions` · `0 lines of Java/Kotlin`

<br>

<img src="screenshot.png" alt="MultiPanelLandscapeRRO live on AAOS: media panel, phone panel with recent calls, map panel" width="900">

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Demo](#demo)
3. [What's in this repo](#whats-in-this-repo)
4. [Prerequisites](#prerequisites)
5. [Quick start](#quick-start)
6. [Debugging Scalable UI](#debugging-scalable-ui)
7. [Project stats](#project-stats)
8. [Troubleshooting](#troubleshooting)

---

## Overview

In stock Android Automotive, **the home screen is a single full-screen
Activity**: CarLauncher draws the map, the media card, and the status
widgets all inside its own Activity. Switching to another app means
swapping that whole Activity out.

This project takes a different approach with the **Scalable UI framework**:
the screen is split into multiple panels, and **each panel hosts its own
independent Activity** (Dialer, CarSettings, Maps, MockWidgets, our
custom CarLauncher). They run side by side on screen at the same time.
The layout, the bounds, the transitions between states all of it is
described in declarative XML inside the RRO overlay.

---

## Demo

The video walks through the five key interactions of this RRO:

* **Initial home screen** with all three panels visible side by side
* **settings opening** from the left (phone panel shifts left)
* **media source switching** on the right (phone panel shifts right)
* the **AppGrid** sliding up from the bottom while the panels behind it
  blur out
* the custom **`show_page2`** event flipping the entire layout to its
  second page (a feature unique to this overlay)

<div align="center">

<a href="https://youtu.be/UEGR_1c9mAI">
  <img src="https://img.youtube.com/vi/UEGR_1c9mAI/maxresdefault.jpg" alt="MultiPanelLandscapeRRO demo on YouTube" width="700">
  <br>
  <b>▶ Watch on YouTube</b>
</a>

<br><br>

Full architectural write-up:
[*Scalable UI in AAOS: from UI embedding to system window orchestration*](https://medium.com/@passenger6/scalable-ui-in-aaos-from-ui-embedding-to-system-window-orchestration-dae03b335eee)

</div>

---

## What's in this repo

```text
.
├── prebuilt/                                    Ready-to-deploy signed APKs
│   ├── CarLauncher.apk                          Custom CarLauncher (AppGrid + Media only)
│   ├── StubCarLauncher.apk                      Minimal priv-app placeholder for HOME intent
│   ├── MockWidgets.apk                          Activities for clock, climate, agenda, car status
│   └── com.android.systemui.rro.scalableUI.multiPanelLandscape.apk
│                                                The RRO overlay (drop into /product/overlay/)
│
├── MultiPanelLandscapeRRO/                      RRO overlay source (the XML that defines the UI)
│   ├── AndroidManifest.xml
│   └── res/
│       ├── xml/                                 panels, controllers, overlays
│       ├── values/                              dimens, colors, strings, integers, config
│       └── layout/                              DecorPanel layouts (shadows)
│
├── screenshot.png                               Hero screenshot used in this README
└── README.md
```

You can deploy directly using the APKs in **`prebuilt/`**, or rebuild the overlay from the **`MultiPanelLandscapeRRO/`** source folder with your own toolchain.

---

## Prerequisites

| Requirement | Notes |
| --- | --- |
| AAOS device or emulator | Android 16 Baklava or newer |
| Build type | `userdebug` (or `eng`). Will not work on `user` builds |

---

## Quick start

For people already fluent with AAOS internals. Five commands.

```bash
# 1. unlock /system, then reboot
adb root && adb disable-verity && adb reboot && adb wait-for-device

# 2. remount as rw
adb root && adb remount

# 3. push everything
adb push prebuilt/CarLauncher.apk /system/priv-app/CarLauncher/CarLauncher.apk
adb push prebuilt/StubCarLauncher.apk /system/priv-app/StubCarLauncher/StubCarLauncher.apk
adb install -r prebuilt/MockWidgets.apk
adb push prebuilt/com.android.systemui.rro.scalableUI.multiPanelLandscape.apk \
         /product/overlay/com.android.systemui.rro.scalableUI.multiPanelLandscape.apk

# 4. enable overlay
adb shell cmd overlay enable com.android.systemui.rro.scalableUI.multiPanelLandscape

# 5. restart SystemUI
adb shell killall com.android.systemui
```

SystemUI auto-restarts within a few seconds. The multi-panel layout becomes live
on screen. Verify the overlay is active:

```bash
adb shell cmd overlay list | grep multiPanel
# expected output:
# [x] com.android.systemui.rro.scalableUI.multiPanelLandscape
```

---

## Debugging Scalable UI

Two `cmd statusbar` commands let you inspect and drive the panel state
machine at runtime.

**Dump the current state of every panel**:

```bash
adb shell cmd statusbar carsysui-dump-panelstates
```

Output lists every `mId`, its `mCurrentVariant`, `mLayer`, `mBounds`, and
`mIsVisible`. Useful to confirm a panel really moved to the variant you
expected after a transition.

**Dispatch a custom event into the Scalable UI event bus**:

```bash
adb shell cmd statusbar carsysui-dispatch-event <event_id> [tokens]
```

Examples:

```bash
# Flip the layout to its second page
adb shell cmd statusbar carsysui-dispatch-event show_page2

# Built-in system events (anything declared in <Transition onEvent="..."/>)
adb shell cmd statusbar carsysui-dispatch-event _System_OnHomeEvent
adb shell cmd statusbar carsysui-dispatch-event _System_TaskOpenEvent panelId=settings_panel
```

Combine both for a full inspect-then-trigger loop while iterating on
the XML.

---

## Project stats

<table>
<tr>
<td>

| Metric | Count |
| --- | ---: |
| Panels (total) | `15` |
| TaskPanel (app containers) | `12` |
| DecorPanel (overlays, shadows) | `3` |
| Variants (states) | `54` |
| Transitions | `93` |
| Events | `4` |
| Controllers | `2` |

</td>
<td>

| Metric | Count |
| --- | ---: |
| Layouts | `3` |
| Dimensions | `280` |
| Strings | `19` |
| String arrays | `2` |
| Total XML files | `30` |
| Total XML lines | `~1047` |

</td>
</tr>
</table>


Every panel, animation, and state in the shipped overlay is described in
declarative XML on top of the AAOS Scalable UI framework. There are zero
lines of Java or Kotlin in the overlay itself.

---

## Troubleshooting

<details>
<summary><b>CarLauncher still looks like the old one after reboot</b></summary>

PackageManager cached the old APK. Clear it:

```bash
adb shell pm clear com.android.car.carlauncher
adb shell stop && adb shell start
```

</details>

<details>
<summary><b>Overlay shows <code>[ ]</code> instead of <code>[x]</code></b></summary>

`cmd overlay enable` did not run, or the target package
(`com.android.systemui`) does not match. Check details with:

```bash
adb shell cmd overlay dump com.android.systemui.rro.scalableUI.multiPanelLandscape
```

Look for `mState: STATE_ENABLED` and `mIsEnabled: true`.

</details>

<details>
<summary><b>Screen is black or SystemUI crashes after RRO deploy</b></summary>

Resource ID mismatch in the overlay. Pull the SystemUI logs:

```bash
adb logcat -d | grep -E "SystemUI|ResourcesImpl|ScalableUI" | tail -100
```
</details>

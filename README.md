# App Size Optimization Techniques

## Overview

This repository is a **Flutter workspace** that demonstrates multiple **app size optimization techniques** using real-world examples, add-to-app scenarios, platform integrations, and feature-based modules.

The goal of this project is to help developers understand how different Flutter configurations, architectures, and platform-specific integrations can impact **application size**, **build output**, and **performance**.

[A Complete Guide to Reduce Flutter App Size Without Affecting Its Performance.](https://www.sevensquaretech.com/reduce-flutter-app-size-without-affecting-performance-with-github/)

---

## SDK & Environment

- **Flutter SDK**: ^3.9.0-0

---

## Workspace Structure

This repository is organized as a **multi-package workspace**, containing various independent Flutter examples and modules.

### Add-to-App Examples

- add_to_app/android_view/flutter_module_using_plugin_android_view
- add_to_app/books/flutter_module_books
- add_to_app/fullscreen/flutter_module_fullscreen
- add_to_app/multiple_flutters/multiple_flutters_module
- add_to_app/plugin/flutter_module_using_plugin
- add_to_app/prebuilt_module/flutter_module

### Core Examples & Demos

- analysis_defaults
- android_splash_screen
- animations
- asset_transformation
- background_isolate_channels
- context_menus
- date_planner
- dynamic_theme
- form_app
- game_template
- gemini_tasks
- google_maps
- infinite_list
- isolate_example
- material_3_demo
- navigation_and_routing
- pedometer
- place_tracker
- platform_channels
- platform_design
- platform_view_swift
- provider_counter
- provider_shopper
- simple_shader
- simplistic_calculator
- simplistic_editor
- testing_app
- tool

### Code Sharing (Multi-Platform)

- code_sharing/client
- code_sharing/server
- code_sharing/shared

### Desktop Examples

- desktop_photo_search/fluent_ui
- desktop_photo_search/material

### Web Embedding

- web_embedding/element_embedding_demo
- web_embedding/ng-flutter/flutter

### iOS

- ios_app_clip

### Other

- compass_app/app
- compass_app/server
- pedometer/example

---

## App Size Optimization Techniques Covered

- Modular architecture and feature isolation
- Add-to-App integration strategies
- Asset optimization and transformation
- Code sharing between platforms
- Platform channel usage
- Reducing unused dependencies
- Lazy loading and isolates
- Flutter web and desktop size considerations
- App Clip usage for iOS
- Material 3 and UI impact on size

---

## How to Use

1. Navigate into any workspace module.
2. Run `flutter pub get`.
3. Build or run the app:
   ```bash
   flutter run
   ```
4. Analyze build size:
   ```bash
   flutter build apk --analyze-size
   ```

---

## Target Audience

- Flutter developers
- Mobile engineers working on app size reduction
- Teams using Flutter Add-to-App
- Developers targeting Android, iOS, Web, and Desktop

## Credits

This project is inspired by and based on Flutter official samples:
https://github.com/flutter/samples

All credit for the original examples and concepts goes to the Flutter team.

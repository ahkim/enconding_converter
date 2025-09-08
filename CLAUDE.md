# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A native macOS Flutter application for detecting text file encoding and converting between different character encodings, with a focus on EUC-KR to UTF-8 conversion for Korean text files. Currently contains only the Flutter template counter app - the encoding converter functionality needs to be implemented according to the plan below.

## Common Commands

### Development
- `flutter run -d macos` - Run the app on macOS (primary platform)
- `flutter run` - Run in debug mode
- `flutter hot reload` - Hot reload changes (or press 'r' in terminal)
- `flutter hot restart` - Hot restart the app (or press 'R' in terminal)

### Dependencies
- `flutter pub get` - Install dependencies
- `flutter pub upgrade` - Update dependencies
- `flutter pub outdated` - Check for outdated dependencies

### Code Quality
- `flutter analyze` - Run static analysis (uses analysis_options.yaml)
- `flutter test` - Run widget tests
- `flutter test test/widget_test.dart` - Run specific test file

### Build
- `flutter build macos --debug` - Build debug macOS app
- `flutter build macos --release` - Build release macOS app
- `flutter build apk` - Build APK for Android (secondary)
- `flutter build web` - Build for web (secondary)

## Architecture & Implementation Plan

### Planned Project Structure
```
lib/
├── main.dart
├── app.dart
├── core/
│   ├── encoding/
│   │   ├── detector.dart         # Encoding detection logic
│   │   ├── converter.dart        # Conversion engine
│   │   └── codecs/
│   │       ├── euc_kr_codec.dart # EUC-KR codec implementation
│   │       └── extended_codecs.dart
│   ├── models/
│   │   ├── file_info.dart        # File metadata model
│   │   ├── conversion_task.dart  # Conversion task model
│   │   └── encoding_type.dart    # Encoding enumeration
│   └── services/
│       ├── file_service.dart     # File I/O operations
│       ├── conversion_service.dart
│       └── history_service.dart  # Conversion history
├── features/
│   ├── home/
│   │   ├── home_screen.dart      # Main app screen
│   │   └── widgets/
│   │       ├── drop_zone.dart    # Drag-and-drop zone
│   │       ├── file_list.dart    # File list view
│   │       └── encoding_selector.dart
│   ├── preview/
│   │   ├── preview_screen.dart   # File content preview
│   │   └── widgets/
│   │       ├── text_viewer.dart
│   │       └── comparison_view.dart
│   ├── settings/
│   │   └── settings_screen.dart
│   └── history/
│       └── history_screen.dart
├── shared/
│   ├── widgets/
│   │   ├── macos_window.dart     # macOS window configuration
│   │   └── progress_indicator.dart
│   └── theme/
│       └── app_theme.dart
└── utils/
    ├── extensions.dart
    └── constants.dart
```

### Core Features to Implement
1. **Drag-and-drop file input interface**
2. **Automatic encoding detection** (focus on EUC-KR)
3. **Manual encoding selection override**
4. **Preview of file content (before/after conversion)**
5. **Batch file processing**
6. **Conversion history**
7. **Native macOS menu bar integration**

### Supported Encodings (Priority Order)
1. **EUC-KR** (Korean) - Primary focus
2. **UTF-8**
3. **UTF-16** (LE/BE)
4. **CP949** (Windows Korean)
5. **ISO-8859-1** (Latin-1)
6. **Shift-JIS** (Japanese)
7. **GB2312** (Simplified Chinese)
8. **Big5** (Traditional Chinese)

### Key Dependencies to Add
```yaml
dependencies:
  # State Management
  flutter_riverpod: ^2.5.0
  
  # File Operations
  file_picker: ^8.0.0
  path_provider: ^2.1.0
  path: ^1.9.0
  
  # Encoding
  charset_detector: ^3.0.0
  
  # UI Enhancement
  desktop_drop: ^0.4.4
  macos_ui: ^2.0.0
  
  # Storage
  hive_flutter: ^1.1.0
  
  # Utilities
  collection: ^1.18.0
  intl: ^0.19.0
```

## macOS Configuration Required

### Enable macOS Support
```bash
flutter config --enable-macos-desktop
```

### entitlements.plist (to be added)
```xml
<key>com.apple.security.files.user-selected.read-write</key>
<true/>
<key>com.apple.security.files.downloads.read-write</key>
<true/>
<key>com.apple.security.network.client</key>
<true/>
```

## Implementation Phases

### Phase 1: Project Setup
- Configure macOS entitlements for file access
- Set up project structure and dependencies
- Implement basic macOS window configuration

### Phase 2: Core Encoding Logic
- Implement EUC-KR codec support (critical - Dart doesn't have built-in support)
- Create encoding detection service
- Build conversion engine with error handling

### Phase 3: File Operations
- Implement file picker integration
- Create drag-and-drop zone
- Build file reading/writing service with streaming for large files

### Phase 4: User Interface
- Design main window layout
- Create file list view with status indicators
- Implement preview panel with split view

### Phase 5: Advanced Features
- Add conversion history
- Implement keyboard shortcuts
- Add native menu bar items

## Critical Implementation Notes

### EUC-KR Codec Challenge
Since Dart doesn't have built-in EUC-KR support:
1. Use `charset_converter` package or implement custom codec
2. Consider FFI for native encoding support if needed
3. Ensure data integrity during conversion

### Performance Considerations
- Stream large files (>10MB) instead of loading entirely into memory
- Use isolates for heavy conversion tasks
- Implement progress indicators for long operations
- Add cancellation support

### Testing Strategy
Create test files with:
- Various Korean text files (EUC-KR, CP949)
- Mixed encoding documents
- Large files (>100MB)
- Edge cases (empty, corrupted files)

## Current State

- Uses Material Design (Cupertino icons also available)
- Flutter SDK: ^3.9.0
- Lint rules: Uses flutter_lints package for code quality
- Currently only contains the template counter app - all encoding converter functionality needs to be implemented
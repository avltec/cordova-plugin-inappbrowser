# Cordova InAppBrowser Modernization Plan

**Date:** February 2026
**Current Version:** 6.0.1-dev
**Target Version:** 7.0.0

---

## Executive Summary

This plan addresses three urgent concerns and five structural modernization tracks for `cordova-plugin-inappbrowser`. The plugin has had only 3 commits since its 6.0.0 release (Nov 2023), while 25 PRs sit unreviewed and 90+ issues remain open — many dating back years. The codebase uses Java (Android), Objective-C (iOS), and ES5-era JavaScript. This plan proposes incremental, pragmatic modernization that can be executed in phases without breaking existing consumers.

---

## Table of Contents

1. [Current State Assessment](#1-current-state-assessment)
2. [Phase 0 — Critical Fixes (Pre-Modernization)](#2-phase-0--critical-fixes-pre-modernization)
3. [Phase 1 — JavaScript & API Modernization](#3-phase-1--javascript--api-modernization)
4. [Phase 2 — Android Modernization](#4-phase-2--android-modernization)
5. [Phase 3 — iOS Modernization](#5-phase-3--ios-modernization)
6. [Phase 4 — TypeScript Definitions & Developer Experience](#6-phase-4--typescript-definitions--developer-experience)
7. [Phase 5 — Test & CI Infrastructure](#7-phase-5--test--ci-infrastructure)
8. [Phase 6 — Security Hardening](#8-phase-6--security-hardening)
9. [PR Triage & Community Backlog](#9-pr-triage--community-backlog)
10. [Breaking Changes & Migration Guide](#10-breaking-changes--migration-guide)
11. [Non-Goals](#11-non-goals)

---

## 1. Current State Assessment

### Codebase Overview

| Component | Language | LOC | State |
|-----------|----------|-----|-------|
| Android | Java | ~1,737 | Contains deprecated APIs, typos, dead code |
| iOS | Objective-C | ~1,703 | Uses modern WKWebView; needs iOS 26 fixes |
| Browser | JavaScript | ~245 | Partial implementation; navigation broken |
| JS Interface | JavaScript (ES5-era) | ~124 | Callback-only; no Promise support |
| TypeScript Defs | TypeScript | ~110 | Incomplete — missing 2 methods, 2 event types |
| Tests | JavaScript | ~989 | Manual-heavy; limited automated coverage |

### Critical Issues

1. **iOS 26 / Liquid Glass compatibility** — toolbar transparency, layout breakage (#1087, #1097, #1098)
2. **cordova-ios 8.0.0 support** — InAppBrowser does not show (#1091)
3. **Android WebView memory leak** — WebView not destroyed after close (#290, PR #982 pending since 2022)

### Deprecated API Usage (Android)

| Location | Issue |
|----------|-------|
| `InAppBrowser.java:950` | `settings.setPluginState(PluginState.ON)` — removed in Android 8.0+, no-op |
| `InAppBrowser.java:755,835,857` | `activityRes.getDrawable(resId)` — use `ContextCompat.getDrawable()` |
| `InAppBrowser.java:437` | `StringTokenizer` — legacy; use `String.split()` |

### Code Quality Issues

- **Android typos**: `setInAppBroswer` (InAppBrowserDialog.java:582), `hadwareBackButton` (used consistently, so low-risk)
- **Android dead code**: `getAdjustViewBounds()` return values discarded (lines 759, 841, 863)
- **Android redundant expressions**: `show.equals("yes") ? true : false` → `"yes".equals(show)` (multiple locations)
- **iOS**: Multiple `NSLog` calls should use a proper logging level system
- **iOS dead code**: Commented-out line at CDVWKInAppBrowser.m:671
- **Browser**: ESLint suppression comments scattered through InAppBrowserProxy.js
- **4 TODO comments** across Android and iOS for unimplemented POST request handling in `beforeload`

---

## 2. Phase 0 — Critical Fixes (Pre-Modernization)

These fixes should ship as **6.0.1** before any modernization work begins.

### 2.1 iOS 26 / Liquid Glass Compatibility

**Issues:** #1087, #1097, #1098
**Impact:** Apps targeting iOS 26 have broken/transparent toolbars.

**Work:**
- Review and merge PR #1097 (liquid glass toolbar fix) after testing
- Ensure safe-area insets are respected (#1044)
- Test with Xcode 17 / iOS 26 SDK

### 2.2 cordova-ios 8.0.0 Support

**Issue:** #1091
**Impact:** InAppBrowser fails to render on cordova-ios 8.x.

**Work:**
- Debug UIScene lifecycle integration (builds on existing fix in commit `e2d8429`)
- Validate that `CDVWKInAppBrowser` correctly attaches to the UIScene window hierarchy
- Update engine requirement: `cordova-ios >= 7.0.0` (drop 6.x)

### 2.3 Android WebView Memory Leak

**Issue:** #290 (open since 2018), PR #982
**Impact:** WebView resources are never released, causing OOM in long-lived apps.

**Work:**
- Review PR #982 — ensures `WebView.destroy()` is called on dialog dismiss
- Add `onDestroy` cleanup in `InAppBrowserDialog`
- Null out references to `WebView`, `ChromeClient`, `InAppBrowser` instance
- Test with Android Studio memory profiler

### 2.4 Remove Deprecated Android APIs

**Work:**
- Remove `settings.setPluginState(PluginState.ON)` (no-op since Android 8.0)
- Replace `activityRes.getDrawable(resId)` with `ContextCompat.getDrawable(context, resId)`
- Replace `StringTokenizer` with `String.split()` in `parseFeature()`

---

## 3. Phase 1 — JavaScript & API Modernization

### 3.1 Promise-Based API

Add Promise return values to all async methods while preserving backward-compatible callback signatures.

**Current (callback-only):**
```js
iab.executeScript({ code: '...' }, function(results) { });
```

**Proposed (Promise + callback):**
```js
// Callback style still works
iab.executeScript({ code: '...' }, function(results) { });

// Promise style
const results = await iab.executeScript({ code: '...' });
```

**Implementation:**
- `executeScript()` — return Promise when no callback provided
- `insertCSS()` — same pattern
- `open()` — already synchronous (returns instance), no change needed
- `close()`, `show()`, `hide()` — fire-and-forget, no Promise needed

**Approach:** Wrap `cordova.exec` calls: if no callback argument is passed, return a `new Promise()` that resolves/rejects via the exec success/error callbacks.

### 3.2 Event Listener Improvements

- Add support for `once` option: `iab.addEventListener('loadstop', fn, { once: true })`
- Expose a `removeAllListeners()` convenience method
- Document all 8 event channels in the API (currently only 6 are documented)

### 3.3 Modern JavaScript Cleanup

- The JS interface (`www/inappbrowser.js`) already uses `const`; no var-to-const migration needed
- Remove the IIFE wrapper if Cordova's module system already provides scoping (verify first)
- Add input validation in `open()` for the URL parameter (check for null/undefined)

---

## 4. Phase 2 — Android Modernization

### 4.1 Kotlin Migration (Optional / Long-Term)

**Recommendation:** Do NOT convert to Kotlin in this cycle. The Java code is functional and Cordova's plugin ecosystem is still Java-dominant. A Kotlin migration adds build complexity (Kotlin stdlib dependency, version management) with limited practical benefit for a plugin of this size.

**If pursued later:**
- Convert `InAppBrowserDialog.java` first (57 LOC, isolated)
- Then `InAppChromeClient.java` (127 LOC)
- Finally `InAppBrowser.java` (1,490 LOC)

### 4.2 Android API Target Updates

**Current minimum:** API 24 (Android 7.0) in CI, but plugin.xml declares no explicit `minSdkVersion`.

**Work:**
- Declare explicit `android-minSdkVersion` of 24 in plugin.xml
- Remove API level guards for < 24 (e.g., `Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP` checks)
- Use `WebViewCompat` from AndroidX where applicable
- Target `compileSdk 35` (Android 15) in CI testing

### 4.3 Fix Long-Standing Android Issues

| Issue | PR | Description |
|-------|----|-------------|
| #328 | #1061, #916 | Camera/file upload from `<input type="file">` |
| #290 | #982 | WebView memory leak on close |
| — | #1004, #892 | Fullscreen HTML5 video support |
| — | #1018 | Crash on `dialog.dismiss()` |
| — | #1023 | Zoom without on-screen controls |
| — | #1026 | `window.print()` support |

**Priority order:** Memory leak → File upload → Crash fix → Fullscreen video → Print → Zoom

### 4.4 Code Cleanup

- Fix typo: `setInAppBroswer` → `setInAppBrowser` in `InAppBrowserDialog.java`
- Remove dead `getAdjustViewBounds()` calls
- Simplify boolean expressions: `x.equals("yes") ? true : false` → `"yes".equals(x)`
- Replace `Integer.valueOf(id)` with direct `id` where autoboxing suffices
- Add `@NonNull` / `@Nullable` annotations to public API methods

---

## 5. Phase 3 — iOS Modernization

### 5.1 Swift Migration (Optional / Long-Term)

**Recommendation:** Do NOT convert to Swift in this cycle. Same reasoning as Kotlin — the Objective-C code works, and Cordova's iOS plugin API is Objective-C. Swift interop adds complexity without proportional benefit.

### 5.2 iOS Version Floor

**Current minimum in CI:** iOS 15.x.

**Work:**
- Set deployment target to iOS 16.0 minimum (drops iOS 15 which is EOL)
- Remove `@available(iOS 13.0, *)` guards — iOS 13 code paths become unconditional
- Update engine requirement in plugin.xml: `cordova-ios >= 7.0.0`

### 5.3 iOS-Specific Fixes

| Issue | Description |
|-------|-------------|
| #1087 | iOS 26 Liquid Glass compatibility |
| #1091 | cordova-ios 8.0.0 rendering |
| #1044 | Safe area inset handling |
| #1083 | Close animation on redirect |
| #1088 | `limitsNavigationsToAppBoundDomains` support |
| #566 / PR #914 | App freeze when closed without pressing close button |

### 5.4 Code Cleanup

- Replace scattered `NSLog` calls with a unified logging approach (e.g., `os_log` or a CDV logging wrapper)
- Remove dead commented-out code (e.g., line 671 in CDVWKInAppBrowser.m)
- Implement POST request handling for `beforeload` (resolves all 4 TODO comments)

---

## 6. Phase 4 — TypeScript Definitions & Developer Experience

### 6.1 Complete TypeScript Definitions

The current `types/index.d.ts` is missing:

| Missing Item | Location in JS |
|--------------|----------------|
| `addDownloadListener(success, error)` method | `inappbrowser.js:95-96` |
| `beforeload` event type | Channel at line 20 |
| `customscheme` event type | Channel at line 22 |
| `message` event type | Channel at line 23 |
| `download` event type | Channel at line 24 |
| Promise return types (after Phase 1) | New |

### 6.2 Improved Type Definitions

```typescript
// Add missing event types
type InAppBrowserEventType =
  | 'loadstart' | 'loadstop' | 'loaderror'
  | 'beforeload' | 'exit'
  | 'customscheme' | 'message' | 'download';

// Add missing method
addDownloadListener(
  success: (event: InAppBrowserDownloadEvent) => void,
  error?: (error: any) => void
): void;

// Add Promise overloads (Phase 1)
executeScript(details: { code?: string; file?: string }): Promise<any[]>;
insertCSS(details: { code?: string; file?: string }): Promise<void>;
```

### 6.3 JSDoc in Source

Add JSDoc comments to `www/inappbrowser.js` methods — this feeds IDE intellisense even without TypeScript and keeps docs co-located with code.

---

## 7. Phase 5 — Test & CI Infrastructure

### 7.1 Expand Automated Tests

**Current state:** Tests are almost entirely manual (button-click interactions). The auto-test suite only validates that methods exist.

**Work:**
- Add automated tests for `executeScript` and `insertCSS` with local HTML resources
- Add automated event-firing tests (loadstart, loadstop, exit) using timer-based navigation
- Add automated test for the memory leak fix (open/close cycle, check no crash)
- Add a test for Promise-based API (after Phase 1)
- Test `beforeload` event on Android and iOS

### 7.2 CI Matrix Updates

**Current CI matrix:**
- Android: API 24–34
- iOS: 15.x–17.x
- Node: 20

**Proposed updates:**
- Android: API 28–35 (drop 24–27; add 35)
- iOS: 16.x–18.x (drop 15.x; add 18.x)
- Add iOS 26 / Xcode 17 when available in runners
- Add Node 22 to the matrix
- Add a `cordova-ios@8` + `cordova-android@13` integration test job

### 7.3 Add Linting for Native Code

- **Android:** Add Checkstyle or Android Lint configuration
- **iOS:** Add `clang-format` or `swift-format` (if Swift is adopted)
- Run native lint in CI alongside JavaScript ESLint

---

## 8. Phase 6 — Security Hardening

### 8.1 Third-Party Cookie Control

**Current:** `setAcceptThirdPartyCookies(true)` is hardcoded on Android (line 1021).

**Work:**
- Add an `enablethirdpartycookies` option (PR #967 already proposes this)
- Default to `false` (more secure default)
- Document the option and migration path

### 8.2 Content Security Policy

- Add an optional `contentsecuritypolicy` option that sets a CSP meta tag or header on the WebView
- Default: no CSP (backward compatible)
- Document recommended CSP configurations

### 8.3 URL Validation

- Validate URLs in `open()` before passing to native code
- Reject `javascript:` URLs by default (XSS vector) with an option to allow them
- Add allowlist/blocklist options for URL schemes

### 8.4 Cookie SameSite Handling

- Document behavior of SameSite cookies in InAppBrowser
- Add an option to control cookie policies where the platform allows it

---

## 9. PR Triage & Community Backlog

The following open PRs should be reviewed as part of this modernization effort. They are grouped by recommendation:

### Merge (after review & testing)

| PR | Description | Rationale |
|----|-------------|-----------|
| #982 | Fix WebView memory leak | Fixes #290, open since 2018 |
| #1018 | Try-catch around dialog.dismiss() | Prevents crash, low risk |
| #1097 | iOS Liquid Glass toolbar fix | Fixes #1087/#1098 |
| #1117 | iOS code cleanup | Housekeeping |
| #967 | `enablethirdpartycookies` option | Security improvement |

### Merge with Modifications

| PR | Description | Needed Changes |
|----|-------------|----------------|
| #1061 | File chooser for camera/upload | Needs testing across Android versions, may overlap with #916 |
| #1004 | Android fullscreen video | Needs review for completeness |
| #1023 | Zoom without on-screen controls | Needs option naming consistency check |
| #921 | Location bar color customization | Needs consistency with existing color options |
| #1024 | Custom request headers | Needs security review for header injection |

### Needs Discussion / Deferral

| PR | Description | Concern |
|----|-------------|---------|
| #1094 | Multi-instance support | Significant architectural change; needs RFC |
| #985 | Request headers (iOS/Android) | Overlaps with #1024; consolidation needed |
| #989 | Custom font size | Niche feature; consider as an option only |
| #896 | Data URI support with `_system` | Security implications need review |

### Close (Stale / Superseded)

| PR | Description | Reason |
|----|-------------|--------|
| #914 | Fix #566 (app freeze) | Needs rebase; original author inactive — recreate if still relevant |
| #895 | Camera capture attribute | Superseded by #1061 |
| #916 | Android 11 file chooser fix | Superseded by #1061 |
| #976 | iOS footer overlap | Needs rebase; may conflict with liquid glass fixes |
| #892 | Fullscreen video | Superseded by #1004 |

---

## 10. Breaking Changes & Migration Guide

### Proposed Breaking Changes for 7.0.0

1. **Drop cordova-ios < 7.0.0 support** — required for UIScene lifecycle
2. **Drop iOS < 16.0 support** — aligns with Apple's support lifecycle
3. **Default `enablethirdpartycookies` to `false`** — security improvement
4. **Fix typo in internal API** — `setInAppBroswer` → `setInAppBrowser` (only affects subclassers)

### Migration Guide Outline

```markdown
## Migrating from 6.x to 7.0

### Minimum Requirements
- cordova-ios 7.0.0+ (was 6.0.0)
- iOS 16.0+ (was no enforced minimum)
- No changes to Android minimum requirements

### Behavioral Changes
- Third-party cookies are now disabled by default on Android.
  Add `enablethirdpartycookies=yes` to your options string to restore
  the previous behavior.

### New Features
- Promise-based API for executeScript() and insertCSS()
- New event types in TypeScript definitions: beforeload, customscheme,
  message, download
- New addDownloadListener() method in TypeScript definitions
- New options: enablethirdpartycookies, contentsecuritypolicy
```

---

## 11. Non-Goals

The following are explicitly **out of scope** for this modernization:

1. **Kotlin migration** — Deferred. Java is functional and the Cordova ecosystem is Java-oriented.
2. **Swift migration** — Deferred. Same reasoning as Kotlin.
3. **Rewrite the browser platform** — The browser platform is a best-effort iframe wrapper. Full feature parity with native is not achievable.
4. **Service Worker support** — WebViews have limited Service Worker support; this is a platform limitation.
5. **WebRTC integration** — Out of scope for an in-app browser plugin.
6. **React Native / Capacitor ports** — This plugin targets Cordova only.

---

## Implementation Timeline

| Phase | Scope | Depends On |
|-------|-------|------------|
| **Phase 0** | Critical fixes → ship as 6.0.1 | Nothing |
| **Phase 1** | JS API modernization (Promises, events) | Phase 0 |
| **Phase 2** | Android modernization & bug fixes | Phase 0 |
| **Phase 3** | iOS modernization & bug fixes | Phase 0 |
| **Phase 4** | TypeScript definitions & DX | Phase 1 |
| **Phase 5** | Test & CI infrastructure | Phases 1–3 |
| **Phase 6** | Security hardening | Phases 1–3 |

Phases 1, 2, and 3 can proceed in parallel after Phase 0 ships.
Phases 4, 5, and 6 can proceed in parallel after Phases 1–3.

The final result ships as **7.0.0** with the breaking changes and migration guide.

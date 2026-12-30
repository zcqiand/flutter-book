# Flutter from Basics to Practice - Code Listings

## 📖 Buy the Book · 购买本书

This repository is the companion code for the book. All editions & purchase links: **[https://author.xiangru.uk/books/flutter](https://author.xiangru.uk/books/flutter)**

- Kindle（繁體中文）: https://www.amazon.com/dp/B0HP83QH4L

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## About This Book

Flutter from Basics to Practice is a Flutter cross-platform development tutorial anchored to the current stable baseline and aimed at engineering practice: built on Flutter 3.4x stable + Dart 3, it covers generational features such as the Material 3 default theme, the Impeller default rendering engine, and records/patterns, directly filling the roughly 3-4-year version vacuum in Chinese-language Flutter content. The whole book uses "everything is a Widget + constraints go down + UI = f(state)" as its core mental model, starting with preparatory Dart lessons and moving to the engineering mainline of state management, navigation, networking, and testing, before finishing with Android/Web dual-client project practice on two real case repositories with frozen tags. The main text does not pin specific patch numbers; the version baseline follows the actual measurements of the frozen pubspec in the case repositories, and version drift is documented in the appendix.

The book has 32 chapters in four volumes: Volume 1, Foundations, builds the mental model of Flutter (environment setup, the Widget model, Material 3, list rendering); Volume 2, Advanced, covers lifecycle, layout principles, and component design (constraints go down, async concurrency, animation, and performance control); Volume 3, Comprehensive Skills, covers routing, data, state, and quality assurance (go_router, dio, Riverpod and the four-option selection decision, three-layer testing, and CI gates); and Volume 4, Project Practice, moves from cross-platform engineering to two real runnable projects (platform channels, build and release, backend integration, legacy migration, delivering two Flutter clients: the laboratory management system and the SaaS multi-tenant multi-app identity platform). Basic syntax in any programming language and command-line familiarity are all you need to start reading; native Android/iOS engineers can enter at the cross-platform option comparison in Chapter 20, and frontend/backend engineers can enter at Chapters 13 and 15.

## What Makes This Book Different

**First, a locked version baseline and runnable code.** Every example is written and tested against Flutter 3.4x stable + Dart 3, with the version baseline taken from the lock records in the companion repositories; generational features such as Material 3, Impeller, and records/patterns are all covered in the main text—the code you learn runs on the current SDK; this is not a historical textbook.

**Second, two real case repositories run through the book, and the destination is not a toy demo.** The 8 case-study chapters in Volume 4 land on two enterprise-grade repositories with frozen tags and all-green tests: the laboratory management system client (native login, 401 session guard, sample intake order CRUD, seven-stage process engine) and the SaaS multi-tenant multi-app identity platform client (multi-tenancy, RBAC authorization chain, OAuth app integration, CI regression, and production release). Follow the README to start and it runs on both Android and Web without any third-party API key.

**Third, decision-oriented: every technology choice has a rationale.** The four state-management options—setState, InheritedWidget, Riverpod, and Bloc—answer the same problem side by side, producing a selection decision table that includes a new AI-friendliness dimension; the Flutter/React Native/KMP cross-platform comparison is also produced from hands-on tests—"which option in which scenario" is the judgment trained repeatedly throughout the book.

**Fourth, one codebase, multiple platforms, end to end.** Multi-platform differences across Android/iOS/Web, platform channels, multi-environment flavors, l10n internationalization, signed releases, and CI deployment are covered in one place; the case repositories' production chain—"CI regression → Web release → Docker static container → VPS deployment"—is presented in full in the book.

**Fifth, every chapter is deliverable-oriented, with deliberate failures built into the teaching.** The test for having finished a chapter is whether you built that chapter's runnable result on your own; for high-frequency accidents (missing-key state mismatch, memory leaks from forgetting dispose, async races after widget disposal), dedicated "deliberate failure" segments let you reproduce the issue by hand first and then fix it by hand—step into the pit in the book so you don't step into it in your project.

**Sixth, a contract-driven enterprise frontend-backend pipeline.** TypeSpec contract → dart-dio generated client → token-injection interceptor → 401 session guard—this real integration chain is presented in full in Chapter 22 and both case repositories, aligned with the same backend repositories; it is the deep engineering water rarely covered by Flutter tutorials on the market.

## Case Repositories

| Repository | Description |
| :--- | :--- |
| lab-management-system-flutter @ v0.2.1-20261011 | Flutter client for the construction engineering laboratory management system (Web dev port 5208), the project running through Chapters 24-27: native login and 401 session guard, sample intake order CRUD, seven-stage process engine, testing, and delivery |
| saas-identity-platform-flutter @ v0.2.2-20261010 | Flutter client for the SaaS multi-tenant multi-app identity platform (Web dev port 5108), the project running through Chapters 28-31: SaaS architecture and multi-tenancy, role and menu authorization, member management and app integration, integration acceptance, and production release |

> The companion case repositories are real, standalone runnable projects, all published under frozen tags and anchored to the book's chapters; after cloning, check out the corresponding tag and follow along chapter by chapter; the repository URLs are announced with the book's companion resources.

## About the Code Listings

All code listings in the book are collected in this directory, corresponding to the "代码清单 N-M" (Listing N-M) caption blocks in the manuscript.

### Environment

```bash
# Flutter SDK installation and self-check (all measurements in the book are anchored to Flutter 3.47.6 stable + Dart 3.13.5; Chapter 2 includes a dedicated environment-setup section)
flutter doctor    # Target: all green
flutter --version
git --version
# Target platforms: Android + Web (either Android Studio or VS Code as editor; the Web side requires Chrome)
# In mainland China, mirrors can be configured via PUB_HOSTED_URL / FLUTTER_STORAGE_BASE_URL (see the case repository README for setup)
# Case-study volumes (Chapters 24-31): clone both case repositories, then check out the frozen tags (repository URLs are announced with the book's companion resources)
git checkout v0.2.1-20261011   # lab-management-system-flutter (Chapters 24-27)
git checkout v0.2.2-20261010   # saas-identity-platform-flutter (Chapters 28-31)
flutter create --platforms=android,web .   # Generate platform directories (once per repository)
flutter pub get
flutter run -d chrome --web-port 5208      # Use --web-port 5108 for saas-identity-platform-flutter
# The API base URL for backend integration is passed via --dart-define=API_BASE_URL=...; see Volume 4 for chapter-by-chapter details
```

### Directory Structure

```
src/
├── 代码清单1-* … 代码清单31-*   # Chapters 1-31, 161 listing files in total (named 代码清单N-M_ 描述.扩展名)
└── extracted_code_manifest.json   # Index of all listings (title/lang/chapter_file/line/extracted_file/source)
```

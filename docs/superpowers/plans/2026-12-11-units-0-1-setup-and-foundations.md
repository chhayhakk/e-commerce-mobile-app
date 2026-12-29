# Units 0–1: Setup and Foundations Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **For this course:** the instructor types every line. Claude guides: before each task it explains what is being built and the concept behind it, and after each step it reviews what was typed. Claude does not edit files under `lib/` or `test/` unless asked. "Teach:" lines are the point to make to the class.

**Goal:** Sessions 1–4 of the course: a Windows + Android emulator setup, the `corner` Flutter project in git, the Dart utilities the app relies on, a feature-first folder structure, and the first tested domain rules (money in cents, shop hours) with a fake catalog repository.

**Architecture:** One Flutter app in `E:\Lessons\e-commerce-mobile`. Feature-first folders (`lib/app`, `lib/core`, `lib/features/<feature>/{presentation,application,domain,data}`). Everything in this plan is pure Dart under `core/` and `features/catalog/domain|data`, so it is tested with plain unit tests and no widgets.

**Tech Stack:** Flutter 3.41.x stable, Dart 3.11, Android emulator, `flutter_test`, `flutter_lints`.

**Spec:** `docs/superpowers/specs/2026-12-11-flutter-course-reference-app-design.md`

## Global Constraints

- Flutter stable 3.41.x / Dart 3.11 (installed: Flutter 3.41.8 at `D:\flutter_windows_3.38.10-stable\flutter`).
- Android only (`--platforms android`); students run on the Android emulator on Windows.
- Project name `corner`, org `dev.sandbox` (placeholder; changed in session 28 before release).
- English UI copy, sentence case.
- Money is always integer cents inside the app. Sale price = `round(priceCents * (100 - discount) / 100)`; $1.75 at 10% off = 158 cents; $1.15 at 10% off = 104 cents (doubles give 103).
- Base URL `https://ecommerceapi.kcblocks.com/api/v1`.
- Every session ends with `flutter analyze` clean, `flutter test` passing, the app running on the emulator, and a git tag `session-NN`.
- No code generation packages.

## Review Focus

1. **Discount of 0 or 100, or outside 0–100.** 0% keeps the price, 100% gives 0 cents, anything else throws `ArgumentError`. Test in Task 7.
2. **Half-cent results.** 199 cents at 50% off is 99.5 and must round up to 100. Test in Task 7.
3. **Shops open past midnight and the exact closing minute.** 18:00–02:00 is open at 01:00; a shop closing at 21:00 is closed at 21:00 exactly. Test in Task 8.
4. **Malformed times from the API**, such as `"7:00"`, `"25:00"` or `"07-00"`. `"7:00"` is accepted; the others throw `FormatException`. Test in Task 4.
5. **An empty product list.** `total: 0`, `lastPage: 0` must give `hasMore == false`, not an endless scroll. Test in Task 9.

---

## Session 1: Set up on Windows

### Task 1: Toolchain and emulator

**Files:** none (machine setup).

- [ ] **Step 1: Check the toolchain**

Run: `flutter doctor -v`
Expected: ✓ for Flutter, Windows version, Android toolchain, Android Studio, VS Code (or IntelliJ), Connected device may say none yet. Accept the Android licences if asked: `flutter doctor --android-licenses`.

Teach: what each doctor line checks; why the Android SDK and Java come from Android Studio.

- [ ] **Step 2: Create an emulator**

In Android Studio → Device Manager, create a Pixel 8 with a current Android system image (x86_64, Google APIs). Start it.

Run: `flutter devices`
Expected: the emulator is listed (`emulator-5554 • android-x64`).

Teach: hardware acceleration (Windows Hypervisor Platform) is the usual reason an emulator is slow or won't start.

### Task 2: Create the project and put it in git

**Files:**
- Create: the Flutter project in `E:\Lessons\e-commerce-mobile` (alongside the existing `docs/`)
- Modify: `.gitignore` (add `.claude/`)

- [ ] **Step 1: Create the project**

Run, in `E:\Lessons\e-commerce-mobile`: `flutter create --project-name corner --org dev.sandbox --platforms android .`
Expected: "All done!" and `lib/main.dart`, `test/widget_test.dart`, `android/`, `pubspec.yaml` exist; `docs/` is untouched.

- [ ] **Step 2: Run it and explore**

Run: `flutter run`
Expected: the counter app on the emulator. Change the title text, press `r` (hot reload, counter keeps its value), then `R` (hot restart, counter resets). Press `v` to open DevTools and show the widget inspector.

Teach: hot reload keeps state, hot restart does not; DevTools from day one.

- [ ] **Step 3: Run the starting test**

Run: `flutter test`
Expected: `All tests passed!`

- [ ] **Step 4: Ignore local tool settings**

Append the line `.claude/` to `.gitignore`.

- [ ] **Step 5: First commit and tag**

```powershell
git init
git add .
git commit -m "chore: create corner Flutter project"
git tag session-01
```

Expected: `git log --oneline` shows one commit; `git tag` lists `session-01`.

Teach: every session ends with a tag so anyone can `git checkout session-NN`.

---

## Session 2: Dart that Flutter code relies on

Each utility here is used later in the app, so the Dart features have a reason to exist.

### Task 3: `Result` with sealed classes and pattern matching

**Files:**
- Create: `lib/core/result.dart`
- Test: `test/core/result_test.dart`

**Interfaces:**
- Produces:
  - `sealed class Result<T>`; `final class Ok<T> extends Result<T>` with `final T value`; `final class Err<T> extends Result<T>` with `final Object error`.
  - `R when<R>({required R Function(T value) ok, required R Function(Object error) err})` on `Result<T>`.
  - `Result<U> map<U>(U Function(T value) f)` on `Result<T>` (an `Err` passes through unchanged).

- [ ] **Step 1: Write the failing tests**

```dart
test('switch on Ok gives the value', () {
  const Result<int> r = Ok(3);
  final text = switch (r) { Ok(:final value) => 'ok $value', Err() => 'err' };
  expect(text, 'ok 3');
});
test('map transforms Ok', () => expect((const Ok(2).map((v) => v * 10) as Ok).value, 20));
test('map leaves Err alone', () {
  final r = Err<int>(StateError('x')).map((v) => v * 10);
  expect(r, isA<Err<int>>());
});
test('when picks the right branch', () {
  expect(Err<int>('boom').when(ok: (v) => 'ok', err: (e) => 'err $e'), 'err boom');
});
```

- [ ] **Step 2: Run to see them fail**

Run: `flutter test test/core/result_test.dart`
Expected: FAIL, `Result` is not defined.

- [ ] **Step 3: Implement `lib/core/result.dart`**

Use `switch` expressions inside `when` and `map`.

Teach: `sealed` means the compiler knows every subtype, so a `switch` without a default is checked for completeness. Remove the `Err()` case from the first test and show the compile error.

- [ ] **Step 4: Run to see them pass**

Run: `flutter test test/core/result_test.dart`
Expected: PASS.

### Task 4: Clock times with records and patterns

**Files:**
- Create: `lib/core/clock_time.dart`
- Test: `test/core/clock_time_test.dart`

**Interfaces:**
- Produces:
  - `typedef ClockTime = ({int hour, int minute});`
  - `ClockTime parseClockTime(String text)`: accepts `"HH:MM"` and `"H:MM"`, hour 0–23, minute 0–59; otherwise throws `FormatException`.
  - `int minutesOfDay(ClockTime t)` = `hour * 60 + minute`.
  - `String formatClockTime12h(ClockTime t)`: `21:00 → "9:00 PM"`, `12:00 → "12:00 PM"`, `00:30 → "12:30 AM"`, `07:05 → "7:05 AM"`.

- [ ] **Step 1: Write the failing tests**

```dart
test('parses API times', () => expect(parseClockTime('07:00'), (hour: 7, minute: 0)));
test('accepts a single-digit hour', () => expect(parseClockTime('7:00'), (hour: 7, minute: 0)));
test('rejects bad hours', () => expect(() => parseClockTime('25:00'), throwsFormatException));
test('rejects other separators', () => expect(() => parseClockTime('07-00'), throwsFormatException));
test('minutes of day', () => expect(minutesOfDay((hour: 21, minute: 30)), 1290));
test('12-hour format', () {
  expect(formatClockTime12h((hour: 21, minute: 0)), '9:00 PM');
  expect(formatClockTime12h((hour: 12, minute: 0)), '12:00 PM');
  expect(formatClockTime12h((hour: 0, minute: 30)), '12:30 AM');
  expect(formatClockTime12h((hour: 7, minute: 5)), '7:05 AM');
});
```

- [ ] **Step 2: Run to see them fail**

Run: `flutter test test/core/clock_time_test.dart`
Expected: FAIL, `parseClockTime` is not defined.

- [ ] **Step 3: Implement `lib/core/clock_time.dart`**

Destructure with a list pattern on `text.split(':')`, then `int.tryParse` each part; use a `when` guard for the ranges.

Teach: records as lightweight return values (no class needed); record equality is by value, which is why `expect(..., (hour: 7, minute: 0))` works.

- [ ] **Step 4: Run to see them pass**

Run: `flutter test test/core/clock_time_test.dart`
Expected: PASS.

### Task 5: A countdown stream

Used later by the "try again in 12 seconds" banner after a 429.

**Files:**
- Create: `lib/core/countdown.dart`
- Test: `test/core/countdown_test.dart`

**Interfaces:**
- Produces: `Stream<int> countdown(int seconds, {Duration tick = const Duration(seconds: 1)})`: emits `seconds`, `seconds - 1`, … `0`, then closes. `seconds < 0` throws `ArgumentError`.

- [ ] **Step 1: Write the failing tests**

```dart
test('counts down to zero and closes', () {
  expect(countdown(3, tick: const Duration(milliseconds: 5)), emitsInOrder([3, 2, 1, 0, emitsDone]));
});
test('zero emits once', () {
  expect(countdown(0, tick: const Duration(milliseconds: 5)), emitsInOrder([0, emitsDone]));
});
test('negative is rejected', () => expect(() => countdown(-1), throwsArgumentError));
```

- [ ] **Step 2: Run to see them fail**

Run: `flutter test test/core/countdown_test.dart`
Expected: FAIL, `countdown` is not defined.

- [ ] **Step 3: Implement with an `async*` generator**

Check the argument before the generator starts (a plain function that validates, then returns the `async*` stream) so the `ArgumentError` is thrown immediately rather than when someone listens.

Teach: `async*` / `yield` / `await Future.delayed`; the difference between a single `Future` and a `Stream` of values.

- [ ] **Step 4: Run all tests, then commit and tag**

Run: `flutter test`
Expected: `All tests passed!`

```powershell
git add lib/core test/core
git commit -m "feat: add Result, clock time and countdown utilities"
git tag session-02
```

---

## Session 3: Project structure



### Task 6: Folders, lints and configuration

**Files:**
- Create: `lib/app/app.dart`, `lib/core/config/app_config.dart`, `lib/features/catalog/{presentation,application,domain,data}/.gitkeep`, and the same four folders for `auth`, `cart`, `orders`, `favorites`, `profile`
- Modify: `lib/main.dart`, `analysis_options.yaml`, `test/widget_test.dart`

**Interfaces:**
- Produces:
  - `class CornerApp extends StatelessWidget` in `lib/app/app.dart`: a `MaterialApp` titled `Corner` whose home is a placeholder `Scaffold` with the text `Corner`.
  - `abstract final class AppConfig { static const String apiBaseUrl = String.fromEnvironment('API_BASE_URL', defaultValue: 'https://ecommerceapi.kcblocks.com/api/v1'); }` in `lib/core/config/app_config.dart`.
  - `lib/main.dart` contains only `void main() => runApp(const CornerApp());`.

- [ ] **Step 1: Replace the counter test with an app smoke test**

```dart
testWidgets('app starts and shows its name', (tester) async {
  await tester.pumpWidget(const CornerApp());
  expect(find.text('Corner'), findsWidgets);
});
```

- [ ] **Step 2: Run to see it fail**

Run: `flutter test test/widget_test.dart`
Expected: FAIL, `CornerApp` is not defined.

- [ ] **Step 3: Create `CornerApp`, `AppConfig`, slim down `main.dart`, add the feature folders**

Teach: feature-first vs layer-first folders; what goes in `app/` (wiring), `core/` (shared, no feature knowledge) and each feature's four layers; dependencies point inward to `domain`.

- [ ] **Step 4: Tighten the lints**

In `analysis_options.yaml`, under `linter: rules:`, enable `prefer_const_constructors`, `prefer_final_locals`, `always_declare_return_types`, `avoid_print`, `require_trailing_commas`, `directives_ordering`.

Run: `dart fix --apply` then `flutter analyze`
Expected: `No issues found!`

Teach: lints as the team's agreed style; `dart fix` applies the mechanical ones.

- [ ] **Step 5: Show configuration from the command line**

Temporarily show `AppConfig.apiBaseUrl` in the placeholder screen, run `flutter run --dart-define=API_BASE_URL=https://example.test`, see it change, then put the placeholder text back to `Corner`.

Teach: `--dart-define` for per-environment values without editing code (flavors build on this in session 28).

- [ ] **Step 6: Verify, commit, tag**

Run: `flutter analyze` → `No issues found!`; `flutter test` → `All tests passed!`; `flutter run` shows "Corner".

```powershell
git add .
git commit -m "refactor: feature-first structure, lints and app config"
git tag session-03
```

---

## Session 4: Layers and the first domain rules

**Starter file for students:** `lib/features/catalog/data/fake_catalog_data.dart` (the sample shops, categories and products in Task 9). Students receive it; they type everything else.

### Task 7: Money in cents

**Files:**
- Create: `lib/core/money.dart`
- Test: `test/core/money_test.dart`

**Interfaces:**
- Produces:
  - `int dollarsToCents(num dollars)` = `(dollars * 100).round()`.
  - `int salePriceCents(int priceCents, int discountPercent)` = `(priceCents * (100 - discountPercent) / 100).round()`; throws `ArgumentError` unless `0 <= discountPercent <= 100`.
  - `String formatUsd(int cents)` → `"$1.58"`, `"$0.00"`, `"$12.50"`.

- [ ] **Step 1: Write the failing tests**

```dart
test('the docs example: 1.75 at 10% off is 1.58', () {
  expect(salePriceCents(dollarsToCents(1.75), 10), 158);
});
test('doubles get it wrong, which is why we use cents', () {
  expect(((1.15 * (1 - 10 / 100)) * 100).round(), 103); // the bug we avoid: $1.035 should be $1.04
  expect(salePriceCents(115, 10), 104);
});
test('no discount keeps the price', () => expect(salePriceCents(175, 0), 175));
test('100% off is free', () => expect(salePriceCents(175, 100), 0));
test('half a cent rounds up', () => expect(salePriceCents(199, 50), 100));
test('discount outside 0..100 is rejected', () {
  expect(() => salePriceCents(175, -1), throwsArgumentError);
  expect(() => salePriceCents(175, 101), throwsArgumentError);
});
test('formats dollars', () {
  expect(formatUsd(158), r'$1.58');
  expect(formatUsd(0), r'$0.00');
  expect(formatUsd(1250), r'$12.50');
});
```

- [ ] **Step 2: Run to see them fail**

Run: `flutter test test/core/money_test.dart`
Expected: FAIL, `salePriceCents` is not defined. (Before writing the tests, run the double version of $1.15 at 10% off in DartPad and show the class it gives 103 cents.)

- [ ] **Step 3: Implement `lib/core/money.dart`**

Teach: why money never lives in a `double`; the API sends dollars, the app converts once at the edge (`dollarsToCents`) and formats once at the screen (`formatUsd`).

- [ ] **Step 4: Run to see them pass**

Run: `flutter test test/core/money_test.dart`
Expected: PASS.

### Task 8: Shop hours

**Files:**
- Create: `lib/features/catalog/domain/shop_hours.dart`
- Test: `test/features/catalog/domain/shop_hours_test.dart`

**Interfaces:**
- Consumes: `ClockTime`, `parseClockTime`, `minutesOfDay`, `formatClockTime12h` (Task 4).
- Produces:
  - `class ShopHours { const ShopHours({required ClockTime opens, required ClockTime closes}); factory ShopHours.fromApi(String opening, String closing); bool isOpenAt(DateTime now); String statusLabel(DateTime now); }`
  - Open means `opens <= now < closes`. When `closes <= opens` the shop is open past midnight: open if `now >= opens` or `now < closes`.
  - `statusLabel`: open → `"Open until 9:00 PM"`; closed and opening later today → `"Opens at 7:00 AM"`; otherwise → `"Opens tomorrow at 7:00 AM"`.

- [ ] **Step 1: Write the failing tests**

```dart
final riverside = ShopHours.fromApi('07:00', '21:00');
final lateNight = ShopHours.fromApi('18:00', '02:00');
DateTime at(int h, int m) => DateTime(2026, 12, 11, h, m);

test('open during the day', () => expect(riverside.isOpenAt(at(12, 0)), isTrue));
test('opens on the minute', () => expect(riverside.isOpenAt(at(7, 0)), isTrue));
test('closed at the closing minute', () => expect(riverside.isOpenAt(at(21, 0)), isFalse));
test('past midnight is still open', () => expect(lateNight.isOpenAt(at(1, 0)), isTrue));
test('late-night shop closed in the afternoon', () => expect(lateNight.isOpenAt(at(15, 0)), isFalse));
test('labels', () {
  expect(riverside.statusLabel(at(12, 0)), 'Open until 9:00 PM');
  expect(riverside.statusLabel(at(6, 0)), 'Opens at 7:00 AM');
  expect(riverside.statusLabel(at(22, 0)), 'Opens tomorrow at 7:00 AM');
});
```

- [ ] **Step 2: Run to see them fail**

Run: `flutter test test/features/catalog/domain/shop_hours_test.dart`
Expected: FAIL, `ShopHours` is not defined.

- [ ] **Step 3: Implement `shop_hours.dart`**

Compare `minutesOfDay` values; build a `ClockTime` from `now.hour` and `now.minute`. For the late-night shop, "opening later today" means `now < opens`.

Teach: domain code is plain Dart with no Flutter import, which is why it is fast to test and easy to reuse.

- [ ] **Step 4: Run to see them pass**

Run: `flutter test test/features/catalog/domain/shop_hours_test.dart`
Expected: PASS.

### Task 9: Catalog models, a page of results and a fake repository

(Named `PageResult`, not `Page`, because Flutter already has a `Page` class in `widgets.dart`; the same name would clash in screen files.)

**Files:**
- Create: `lib/core/page.dart`, `lib/features/catalog/domain/catalog_models.dart`, `lib/features/catalog/domain/catalog_repository.dart`, `lib/features/catalog/data/fake_catalog_repository.dart`, `lib/features/catalog/data/fake_catalog_data.dart` (starter file)
- Test: `test/core/page_test.dart`, `test/features/catalog/data/fake_catalog_repository_test.dart`

**Interfaces:**
- Consumes: `salePriceCents` (Task 7), `ShopHours` (Task 8).
- Produces:
  - `class PageResult<T> { const PageResult({required List<T> items, required int page, required int perPage, required int total, required int lastPage}); bool get hasMore => page < lastPage; }` in `lib/core/page.dart`.
  - In `catalog_models.dart`, immutable classes whose fields mirror the API's names in camelCase:
    - `Category(id, name, productCount)`
    - `ShopSummary(id, name)`
    - `Shop(id, name, address, phone, hours: ShopHours)`
    - `CategorySummary(id, name)`
    - `ProductSummary(id, name, priceCents, discountPercent, thumbnailUrl, rating, isAvailable, shop: ShopSummary, category: CategorySummary)` with `int get salePriceCents` (uses Task 7) and `bool get isDiscounted => discountPercent > 0`.
  - `abstract interface class CatalogRepository { Future<List<Category>> categories(); Future<List<Shop>> shops(); Future<PageResult<ProductSummary>> products({int page = 1, int perPage = 10}); }`
  - `class FakeCatalogRepository implements CatalogRepository { FakeCatalogRepository({this.delay = const Duration(milliseconds: 600), List<ProductSummary>? products}); }`: waits `delay`, then serves `fakeCategories`, `fakeShops`, and slices `products ?? fakeProducts` into pages (`lastPage = (total / perPage).ceil()`, so an empty list gives `lastPage == 0`).
  - `fake_catalog_data.dart` exports `fakeCategories`, `fakeShops`, `fakeProducts`: 4 categories (Coffee, Drinks, Bakery, Meals); 3 shops (Riverside Roasters id 3, `Sisowath Quay, Daun Penh`, `023 000 101`, 07:00–21:00; Golden Crumb, 06:30–18:00; Green Bowl, 10:00–20:00); 12 products including Iced Latte (id 12, 175 cents, 10% off, rating 4.6, Riverside Roasters, Drinks).

- [ ] **Step 1: Write the failing tests**

```dart
// test/core/page_test.dart
test('more pages left', () => expect(const PageResult(items: [1], page: 1, perPage: 1, total: 3, lastPage: 3).hasMore, isTrue));
test('last page', () => expect(const PageResult(items: [1], page: 3, perPage: 1, total: 3, lastPage: 3).hasMore, isFalse));
test('empty result has no more', () => expect(const PageResult<int>(items: [], page: 1, perPage: 10, total: 0, lastPage: 0).hasMore, isFalse));

// test/features/catalog/data/fake_catalog_repository_test.dart
final repo = FakeCatalogRepository(delay: Duration.zero);
test('first page has 10 of 12 products', () async {
  final p = await repo.products();
  expect(p.items.length, 10);
  expect((p.total, p.lastPage, p.hasMore), (12, 2, true));
});
test('second page has the last 2', () async {
  final p = await repo.products(page: 2);
  expect(p.items.length, 2);
  expect(p.hasMore, isFalse);
});
test('iced latte sale price is 158 cents', () async {
  final latte = (await repo.products()).items.firstWhere((p) => p.id == 12);
  expect(latte.salePriceCents, 158);
});
test('no products gives an empty last page', () async {
  final p = await FakeCatalogRepository(delay: Duration.zero, products: const []).products();
  expect(p.items, isEmpty);
  expect((p.total, p.lastPage, p.hasMore), (0, 0, false));
});
```

- [ ] **Step 2: Run to see them fail**

Run: `flutter test test/core/page_test.dart test/features/catalog`
Expected: FAIL, `PageResult` and `FakeCatalogRepository` are not defined.

- [ ] **Step 3: Implement the models, `PageResult`, the repository interface and the fake**

Teach: the repository interface lives in `domain`, the fake in `data`; screens will depend on the interface only, so session 18 swaps the fake for a dio version without touching a screen. Domain models are not JSON classes: hand-written `fromJson` arrives in session 17, in `data`.

- [ ] **Step 4: Run everything**

Run: `flutter analyze` → `No issues found!`; `flutter test` → `All tests passed!`; `flutter run` still shows "Corner".

- [ ] **Step 5: Commit and tag**

```powershell
git add .
git commit -m "feat: money, shop hours, catalog models and fake repository"
git tag session-04
```

---

## Next plans

Written when the class reaches them:
- **Unit 2 (sessions 5–10), Flutter UI:** theme and tokens from the canvas, Log in, Home, Shop, Product, go_router, Cart and order screens. This plan lists the starter files for each big screen.
- **Units 3–4 (sessions 11–15), state and validation.**
- **Unit 5 (sessions 16–24), API integration:** needs the login endpoint details before session 19.
- **Unit 6 (sessions 25–33), production:** next semester.

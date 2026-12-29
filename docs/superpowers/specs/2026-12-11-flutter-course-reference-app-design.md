# Flutter course and reference app: design

Date: 2026-12-11
Status: approved by the instructor on 2026-12-11

## 1. Intent

The instructor teaches Mobile Application I to senior-year students. They already know Dart. The course now covers Flutter end to end: setup, project structure, architecture, UI, state management, validation, API integration, and building a release. It runs into next semester.

Two deliverables come out of this work:

1. **A course outline** of numbered 90-minute sessions, each with a goal, the concepts it teaches, and the point the app reaches by the end.
2. **A reference app**, built in this folder, in the same order as the sessions. The app's history is the lesson sequence.

**Why it is built this way:** the students are seniors and get bored by toy examples. The course earns their attention by building one real shopping app against a real API, and by letting them feel a problem before giving them the fix. For example, they manage a cart with `setState` across screens and see where it breaks, then move to Riverpod.

## 2. How the work is done

- **The instructor types every line of the app. Claude guides.** For each step, Claude explains what is being built and why, names the concept to teach, reviews what the instructor wrote, and points out mistakes students are likely to make. Claude does not edit the app's source unless asked.
- The plan that follows this document must be written as guided steps the instructor types, not as code Claude commits.
- **Claude's call on the plan's form:** each step says what to build, the concept it teaches, and how to check it works, with short code sketches only for the tricky parts (interceptors, the cents rule, the router redirect, 422 mapping). It is a teaching guide, not a transcript. Claude reviews what the instructor wrote after each step and gives full code only when asked.

## 3. Audience and constraints

- Senior students who know Dart (async/await is covered again briefly, not from scratch).
- **Windows laptops with the Android emulator.** No iOS. Setup targets Windows + Android Studio's emulator + VS Code (or Android Studio).
- Sessions are 90 minutes. The outline is numbered by session, not by week, so it can run across semesters.
- Every session ends with the app building and running on every student's laptop: a point the class can stop at.
- **Students type along, in a mix (instructor's decision):** they type the parts that teach something (state, validation, API, routing, the key widgets) and receive long UI markup as starter files at the start of a session (theme, photos, fake data, and the repetitive layout of big screens such as Home, Shop and the order screens). The plan marks which files are starter files for each session. The reference repo, its session tags and the starter files are shared with students.
- **API access (instructor's answer):** each student logs in with their own Sandbox account, and the 30-requests-a-minute limit is counted per account, so live sessions need no shared-network workaround.
- English UI copy.

## 4. Goals, non-goals, anti-goals

**Goals**
- Students can build, structure and ship a multi-screen Flutter app that talks to a real authenticated API.
- Each topic in the instructor's list is taught with a real need from the app behind it.
- Students leave with a signed release build that passed CI (end of the second semester).

**Non-goals**
- iOS builds, Firebase, push notifications, real payments. (Payments and push may be mentioned, not built.)
- Teaching every state-management library. One is taught in depth.
- Code generation for JSON (freezed, json_serializable). Models are written by hand.

**Anti-goals (would make it a failure even if it works)**
- An app that is simpler than a real delivery app, so seniors switch off.
- Claude writing the app for the instructor.
- Lessons that hand over the "right" answer without the problem that justifies it.
- An app that only runs on the emulator with no release path.

## 5. Decisions made by the instructor

| Area | Decision |
|---|---|
| State management | **Riverpod**, used without code generation (instructor chose it over GetX after discussion) |
| Routing | **go_router** |
| HTTP | **dio**. The first API call is written with `http` so students write the header and error handling by hand, then the class moves to dio. |
| JSON | **Written by hand** (`fromJson` / `toJson`) |
| Login | **A login screen** (email + password) against a Sandbox login endpoint. The instructor will supply the endpoint. No "paste your API key" screen. |
| Look | Its own warm consumer look, not the Sandbox admin design system. Real food photos, layout patterns like foodpanda and WOWNOW (home layout, shop page, floating cart bar, checkout feel), without copying their branding. |
| Screens | Approved on the canvas: https://claude.ai/artifact/NMzSSxraChAsBMDu8qWDyi |

## 6. The Sandbox API (facts the app depends on)

Base URL `https://ecommerceapi.kcblocks.com/api/v1`. All JSON. Docs: https://ecommerceapi.kcblocks.com/docs

- **Auth:** `Authorization: Bearer <token>` on every request. 401 = missing or wrong credential. 403 = account disabled, class paused, or feature turned off.
- **Login:** endpoint, request body, success response and failure response **to be supplied by the instructor**. The design assumes email + password in, a bearer token out.
- **Errors:** status ≥ 400 with `{ "message": ... }`. 422 adds `errors`, a map from field path to messages, e.g. `"items.0.quantity": ["Quantity must be between 1 and 20."]`. Other codes: 400, 404, 413 (body over 16 KB), 429, 500, 503.
- **Practice errors:** add `?simulate=500` (or 401, 404, 429) to any URL.
- **Rate limit:** 30 requests a minute; 429 carries `Retry-After`.
- **Pagination:** `?page=` and `?per_page=` (default 10, max 50). Response `meta`: `page`, `per_page`, `total`, `last_page`.
- **Endpoints:**
  - `GET /profile`
  - `GET /categories` (`id`, `name`, `product_count`)
  - `GET /shops`, `GET /shops/{id}` (`name`, `address`, `phone`, `opening_time`, `closing_time`)
  - `GET /products` with `search`, `category_id`, `shop_id`, `min_price`, `max_price`, `sort` (`price_asc`, `price_desc`, `rating`, `newest`), list items carry `price`, `discount_percent`, `thumbnail`, `rating`, `is_available`, `shop`, `category`
  - `GET /products/{id}` adds `description`, `images[]`, `tags[]`, `stock`, `review_count`, shop hours
  - `POST /orders` with `items[]` (`product_id`, `quantity`) and optional `note`; returns server-calculated item prices, `subtotal`, `delivery_fee`, `total`
  - `GET /orders`, `GET /orders/{id}`, `POST /orders/{id}/cancel`
  - Favorites: `GET` list, `PUT` add, `DELETE` remove
- **Order status moves by itself:** `pending` (1 minute) → `preparing` (3 minutes) → `delivering` (5 minutes) → `completed`. `canceled` (one L) only from `pending`; cancelling later returns 422. Cancelling twice is safe.

## 7. Business rules the app owns

These live in the app's domain layer and are the first unit tests students write.

1. **Sale price:** `final_price` is not sent. Compute it from `price` and `discount_percent` **in integer cents**: `round(priceCents * (100 - discount) / 100)`. $1.75 at 10% off must show $1.58. Doubles can round the wrong way: $1.15 at 10% off is $1.035, which must show $1.04, but double maths gives $1.03.
2. **One shop per order:** every cart item must come from the same shop. Adding an item from a second shop asks the user to clear the cart first.
3. **Quantity:** 1 to `min(20, stock)` per line; 1 to 20 lines per order.
4. **Note:** up to 200 characters, with a live counter.
5. **Price filter:** min ≤ max, checked before any request is sent.
6. **Totals:** the cart shows a subtotal estimate; after ordering, show the server's subtotal, delivery fee and total.
7. **Open now:** "Open until 9:00 PM" is computed on the phone from `opening_time` and `closing_time`.
8. **Cancel:** only offered while `pending`; always confirmed first.
9. **Validation split:** the phone checks what it can for fast feedback; the server is the final judge. A 422's `errors` keys are mapped back to the matching field or cart line.

## 8. The app

### Screens (approved)

Log in → Home → Shop → Filters sheet → Product → Cart → Order placed → Orders → Order detail, plus a states board (loading skeleton, rate-limited, server error, failed login). Bottom tabs: Home, Favorites, Orders, Profile. Favorites and Profile screens are not drawn yet (see section 11).

### Look

- Colours: white ground `#FFFFFF`, ink `#221A15`, muted text `#6B5E55`, chili red accent `#C8331C`, warm surface `#F6F1EA`, success green `#2E6B4E`, error red `#B02A16`. Status tints for pending, preparing, delivering, completed, canceled as on the canvas.
- Type: Bricolage Grotesque for headings, Figtree for body, through the `google_fonts` package.
- Rounded controls (16–18 px), 44 px minimum touch targets, press feedback scale 0.97, motion under 300 ms, respects reduced motion.
- Photos come from the API's `thumbnail` and `images`.
- Placeholder app name: **Corner**.

### Architecture

Feature-first folders with three layers inside each feature. Dependencies point inward: presentation → application → domain ← data.

```
lib/
  main.dart
  app/            app widget, router, theme
  core/           network (dio client, interceptors, error mapping), storage, money, widgets shared by features
  features/
    auth/         login
    catalog/      categories, shops, products, filters
    cart/
    orders/
    favorites/
    profile/
      <feature>/presentation/   screens, widgets, Riverpod providers that drive them
      <feature>/application/    notifiers and use cases
      <feature>/domain/         models and rules (pure Dart, unit-tested)
      <feature>/data/           repositories, DTOs with hand-written fromJson, API calls
```

- **Errors:** dio errors are turned into one sealed `AppException` family (unauthorized, forbidden, notFound, validation with field map, rateLimited with retry-after, server, network) so screens switch on types, not status codes.
- **Interceptors:** attach the bearer token; log requests in debug; on 401 clear the session and send the user to login; on 429 wait for `Retry-After` and retry once.
- **Session:** the token lives in `flutter_secure_storage`. A go_router redirect keeps the user on Log in until a session exists.
- **Repositories** start as fakes with an artificial delay. That lets UI and state be taught before the network, and makes them easy to swap in tests.

## 9. Course outline

Each session is 90 minutes and ends with a running app. The sessions run strictly in order; whatever does not fit this semester simply continues next semester (the instructor said the split does not matter). **Claude's call:** because the fake repositories may carry several weeks of teaching, they get realistic data (the API's real field names and sample values) and a configurable delay, so swapping to the live API later changes only the data layer.

### Unit 0: Setup and Dart for Flutter
1. **Set up on Windows.** Flutter SDK, Android Studio, emulator, `flutter doctor`, VS Code extensions. Create the project. Hot reload vs hot restart. Open DevTools.
2. **Dart that Flutter code relies on.** Futures and async/await, Streams, records, pattern matching, sealed classes. Build a small `Result` type used later.

### Unit 1: Project structure and architecture
3. **Project structure.** Feature-first folders, `analysis_options.yaml` lints, base URL as configuration, git with a tag at the end of every session.
4. **Layers.** Domain models and the money rule (cents) with the first unit tests. A fake repository. Why the layers stay separate.

### Unit 2: Flutter UI
5. **Widgets and layout constraints.** Rows, columns, Expanded, constraints going down and sizes going up. Theme and design tokens, `google_fonts`.
6. **Log in screen (static).** Reusable text field and button widgets.
7. **Home.** Slivers, horizontal lists, network images, category tiles, shop cards.
8. **Shop and Product.** Menu rows, photo hero, reusable price widget.
9. **Navigation with go_router.** Routes with parameters, a shell route for the bottom tabs, back behaviour, deep links.
10. **Cart, Orders, Order detail.** Bottom sheets, dialogs, Hero transitions for photos, implicit animations, the states board.

### Unit 3: State management
11. **Feel the pain.** Cart with `setState` passed through constructors across screens; a peek at InheritedWidget.
12. **Riverpod.** Providers, `Notifier`, `ref.watch` vs `ref.read`. Cart notifier with the one-shop rule, unit-tested.
13. **Async state.** `AsyncNotifier`, `AsyncValue` loading, error and data against the fake repository. Skeletons only after 300 ms.

### Unit 4: Validation
14. **Forms.** `Form`, `TextFormField` validators, login rules, validate on blur and on submit, moving focus to the first invalid field.
15. **Rules across fields and from data.** Min ≤ max price, quantity limited by stock, the 200-character note. Mapping a 422's `errors` back to fields and cart lines (with a faked response).

### Unit 5: API integration
16. **First call with `http`.** `GET /categories`, header and JSON parsing by hand. Note what hurts.
17. **Models by hand.** `fromJson`, nullable and nested fields, money as cents, dates.
18. **dio.** Client setup, interceptors (auth, logging), turning errors into `AppException`.
19. **Log in for real.** Login endpoint, token in secure storage, router redirect, logout on 401. A minimal Profile tab: `GET /profile` and a Log out button with confirmation.
20. **Products.** Infinite scroll with `meta.last_page`, debounced search, filters as query parameters.
21. **Shop, Product, Favorites.** Live data. Favorites added and removed straight away on screen, undone if the server says no.
22. **Place an order.** `POST /orders`, 422 mapped to cart lines, showing the server's totals.
23. **Orders and tracking.** Paginated list, polling `GET /orders/{id}` for the tracker, cancel with confirmation, 422 when it is too late.
24. **Error drills.** `?simulate=429/500/401`: retry after `Retry-After`, Try again, offline handling.

### Unit 6: Production (next semester)
25. **Local persistence.** Cart survives an app restart.
26. **Widget tests.** Screens with fake repositories through Riverpod overrides.
27. **Golden and integration tests.**
28. **Environments.** Dev and prod flavors, app icon and splash screen.
29. **Performance.** DevTools, rebuild counts, image caching.
30. **Accessibility and translation.** Semantics, text scaling, a second language.
31. **CI.** GitHub Actions running analyze, test, and an APK build.
32. **Release.** Signing, app bundle, Play Console internal testing track.
33. **Optional:** a GetX vs Riverpod comparison lecture, and a capstone in which students add a feature of their own on top of the finished app (for example reordering a past order, search history, or a shop's full menu with sections).

## 10. Reference app repository

- Lives in `E:\Lessons\e-commerce-mobile`.
- **Claude's call:** start a git repository and tag the end of each session (`session-01`, `session-02` …) so students can check out any point.

## 11. Open items

1. **Login endpoint details** (path, request fields, success response, error response). Needed before session 19, not before session 6.
2. **Favorites and Profile screens** have not been designed. **Claude's call:** the reference app builds both (Profile in session 19, Favorites in session 21); until then their tabs show a simple "Coming soon" placeholder screen. Claude designs both on the canvas before session 19, reusing the existing patterns.
3. **App name** "Corner" is a placeholder.
4. **Release accounts (next semester):** whose GitHub and Google Play Console accounts sessions 31–32 use, and whether each student publishes their own build or the instructor demos one. Not needed until session 31.

## 12. Left to the builder

- Exact package versions; a third-party package for skeleton shimmer or image caching if wanted.
- File and class names within the architecture above.
- How each session's 90 minutes splits between explanation and typing.
- Wording of the outline's student-facing handouts.

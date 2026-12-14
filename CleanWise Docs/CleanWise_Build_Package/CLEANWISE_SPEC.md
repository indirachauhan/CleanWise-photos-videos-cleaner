# CleanWise — iOS Build Specification

**Version:** 1.0 (single launch release) · **Date:** 2026-11-28 · **Owner:** Indira
**Bundle ID:** `com.indira.cleanwise` · **App Store name:** `CleanWise: Photo and Videos Cleanup`
**Platform:** iPhone only · iOS 18.0+ · SwiftUI · Swift 6 · no third-party dependencies

---

## 0. Instructions for Claude (read first)

You are building CleanWise in Xcode from this document. Follow these rules:

1. **This spec is the source of truth.** If something here conflicts with your defaults, follow the spec. If something is missing, ambiguous or seems wrong, **stop and ask Indira** before inventing behavior. Section 18 lists known open items.
2. **Build in the milestone order in Section 16.** Each milestone must compile, run on a real iPhone and pass its "done when" check before you start the next.
3. **Never weaken the trust rules (Section 2).** No auto-deletion, no "junk/cache/virus/speed" language, no networking code, no analytics or crash SDKs, no third-party packages.
4. **Reference screens** are in the `reference-screens/` folder that comes with this file (HTML mockups, 390×844). Use them for layout, spacing and copy. Where a mockup and this spec disagree, **this spec wins**. The Paywall and Settings screens are not drawn; build them from Sections 5.12–5.13.
5. Keep all PhotoKit, Vision and StoreKit code inside services. SwiftUI views never import `Photos` or `StoreKit` directly (except `StoreKit` view modifiers such as `.manageSubscriptionsSheet`).
6. Write unit tests as listed in Section 15 alongside each milestone.

---

## 1. Product summary

CleanWise is an honest iPhone photo and video cleaner. It finds **screenshots**, **similar photos** and **large videos**, lets the user review them by grid or swipe, and deletes only what the user confirms. Everything runs on-device. Nothing is uploaded. The app never claims to do anything iOS doesn't allow (no "junk", "cache", "speed up", "virus").

**Business model:** scanning, browsing and marking are always free. The **first 1 GB of cleanup is free** (lifetime allowance per device). After that, **CleanWise Pro** gives unlimited cleanup: **$2.99/month** or **$9.99/year** (auto-renewable subscriptions, no free trial, Family Sharing on).

**Audience:** iPhone owners with full storage, including older users and adult children setting up a parent's phone. Design for large text and plain language.

### In scope for this release
- Screenshot group
- Similar-photo groups (time buckets + Vision feature prints)
- Largest-videos list (delete only, no compression)
- Swipe triage with undo
- Review tray (layout "C · What happens next") with one batched delete
- Space counter with Recently Deleted explanation
- Free 1 GB cleanup allowance + subscription paywall (StoreKit 2)
- Settings screen (subscription, restore, allowance, privacy, support)
- Light and dark mode following the system

### Out of scope (do not build; see Section 17)
Blur detection, best-shot auto-pick, bulk select across groups, video compression, iPhone-vs-iCloud split counter, Appearance picker / Blue theme, widgets, background scanning, iPad layout, localization.

---

## 2. Trust rules (non-negotiable)

1. **Nothing is deleted until the user reviews it.** Screens only *mark*. Deletion happens once, from the Review tray, after the app's own confirmation sheet **and** the iOS system prompt.
2. **Every delete explains where items go:** "These go to Recently Deleted for 30 days. You can recover them there."
3. **Every mark can be undone** — in triage, group detail, lists and the Review tray.
4. **Numbers are honest.** Sizes are estimates and always say "about". Never claim space is freed before Recently Deleted is emptied.
5. **Nothing leaves the device.** No network code, no analytics, no crash SDKs, no accounts. App Privacy label: **Data Not Collected**. (StoreKit purchases are handled by Apple and don't change this.)
6. **No scare tactics.** Never use "junk", "cache", "virus", "speed up", "boost", "critical", red warning gauges, countdown timers or fake progress.
7. **Scanning is never paywalled.** Users can always scan, browse and mark for free. Only cleanup beyond the free 1 GB requires Pro.
8. **Favorites are protected.** Photos marked Favorite in Apple Photos show a heart and are never included by "select all", "select month" or "keep this one, mark the rest". They can only be marked one at a time.

---

## 3. Project setup

| Item | Value |
|---|---|
| Product name | CleanWise |
| Bundle ID | `com.indira.cleanwise` |
| Deployment target | iOS 18.0 |
| Devices | iPhone only (uncheck iPad, Mac, Vision) |
| Orientation | Portrait only |
| Language | Swift 6, strict concurrency on |
| UI | SwiftUI, `NavigationStack` |
| Persistence | SwiftData (local only, no CloudKit) |
| Capabilities | **In-App Purchase** only |
| Dependencies | None |

### Info.plist keys

| Key | Value |
|---|---|
| `NSPhotoLibraryUsageDescription` | `Scans your photos on this iPhone to find screenshots, similar shots and large videos you can delete. Your photos never leave your device.` |
| `PHPhotoLibraryPreventAutomaticLimitedAccessAlert` | `YES` |
| `ITSAppUsesNonExemptEncryption` | `NO` |
| `UIRequiredDeviceCapabilities` | default |

### Privacy manifest (`PrivacyInfo.xcprivacy`)
- `NSPrivacyTracking` = false
- `NSPrivacyTrackingDomains` = empty
- `NSPrivacyCollectedDataTypes` = empty
- `NSPrivacyAccessedAPITypes`: `NSPrivacyAccessedAPICategoryUserDefaults` with reason `CA92.1`. Add any other required-reason API the code ends up using (e.g. file timestamps `C617.1`) — check before release.

### Other setup
- Add a **StoreKit Configuration file** (`CleanWise.storekit`) with the two products in Section 10 for local testing; select it in the scheme's Run options.
- App icon: photo-stack symbol on blue (#1D5FD1), no sparkles, brooms or spray bottles. Provide light, dark and tinted variants. (Placeholder acceptable until Indira supplies final art.)
- Display name under icon: `CleanWise`.

---

## 4. Architecture

### Layers
1. **Views (SwiftUI):** screens and reusable components. No PhotoKit/Vision/StoreKit logic.
2. **View models:** `@Observable`, `@MainActor`. One per screen where needed.
3. **Services:** protocols with a live implementation and a test fake.
4. **Platform:** PhotoKit, Vision, StoreKit 2, SwiftData, Keychain.

### Services

| Service | Responsibility |
|---|---|
| `AccessService` | Photo authorization status (full / limited / denied / restricted / notDetermined), request access, present limited picker, re-check on foreground. |
| `ScanEngine` (actor) | Runs every `CleanupCategory`, streams results, caches feature prints, resumes after relaunch. |
| `CleanupCategory` (protocol) | One per category: `ScreenshotsCategory`, `SimilarCategory`, `LargeVideosCategory`. Each fetches candidates, builds items/groups and reports estimated size. |
| `SizeEstimator` (protocol) | Estimates bytes per asset (Section 11). |
| `MarkStore` | Marks (`.remove` / `.keep`), undo stack, persistence. |
| `DeletionService` | The **only** code that calls `PHAssetChangeRequest.deleteAssets`. Checks allowance/entitlement first. |
| `EntitlementService` | StoreKit 2 products, purchase, restore, current entitlement, transaction updates. |
| `AllowanceService` | Free 1 GB lifetime allowance stored in Keychain. |
| `PhotoLibraryClient` (protocol) | Thin wrapper over PhotoKit so services can be tested with fakes. |

### Suggested folder structure
```
CleanWise/
  App/            CleanWiseApp.swift, AppRouter.swift
  Design/         Theme.swift (tokens), Components/ (Card, PrimaryButton, ThumbTile, CounterCard, CategoryRow, Banner…)
  Features/
    Onboarding/   WelcomeView, AccessExplainerView, AccessDeniedView
    Home/         HomeView, HomeViewModel
    Screenshots/  ScreenshotsView, …
    Similar/      SimilarGroupsView, GroupDetailView, …
    Videos/       LargeVideosView, …
    Triage/       TriageView, TriageViewModel
    Review/       ReviewView, ConfirmDeleteSheet, DoneView
    Paywall/      PaywallView
    Settings/     SettingsView
  Services/       AccessService, ScanEngine, Categories/, SizeEstimator, MarkStore, DeletionService, EntitlementService, AllowanceService, PhotoLibraryClient
  Models/         SwiftData models (Section 12)
  Resources/      Assets, PrivacyInfo.xcprivacy, CleanWise.storekit
CleanWiseTests/
```

### Navigation
- Root decides: onboarding not finished → Welcome; access `.notDetermined` → Access explainer; `.denied`/`.restricted` → Access denied; otherwise Home.
- Home is the root of a `NavigationStack`. A **Review** toolbar button (with marked count badge) is visible on Home and every category screen.
- Paywall and Confirm Delete are sheets. Settings opens from a gear icon on Home.

---

## 5. Screens

### Design tokens (`Theme.swift`)
Use semantic roles only — never hard-coded colors in views. Light/dark follow the system (`@Environment(\.colorScheme)`).

| Role | Light | Dark |
|---|---|---|
| `bg` | #F2F2F7 | #000000 |
| `card` | #FFFFFF | #1C1C1E |
| `panel` (bottom bars) | #FFFFFF | #121214 |
| `text` | #1C1C1E | #FFFFFF |
| `sub` (secondary text) | #5B5B62 | #AEAEB2 |
| `line` (dividers) | #E3E3E8 | #38383A |
| `accent` (Keep, links, primary) | #1D5FD1 | #6AA5FF |
| `accentSoft` (chips, soft buttons) | #E8EFFC | #2C2C2E |
| `onAccent` | #FFFFFF | #000000 |
| `danger` (Remove, Delete) | #B4440E | #F28C4E |
| `onDanger` | #FFFFFF | #1C1C1E |
| `disabled` (button bg) | #636366 | #48484A |

Keep these as roles so a future Appearance picker (System / Light / Dark / Blue) is a one-file change. Blue palette for later: bg #0B2A5B, card #133B76, panel #0E3268, line #2A5294, text #FFFFFF, sub #B9CBEA, accent #A9CBFF, accentSoft #1E4C8F, danger #F28C4E, onDanger #1C1C1E.

**Type:** system font, Dynamic Type everywhere. Large title 34 bold; screen title 28 bold; card number 30–40 bold; body 17; secondary 15; caption 13. Must remain usable at **XXXL accessibility sizes** (stack horizontally laid-out rows vertically when needed).
**Shape:** cards radius 16–20, buttons radius 14, height 52 (primary), min tap target 44×44.
**Color meaning:** blue = Keep / normal actions; orange (`danger`) = Remove / Delete. Never red/green pairs. Never color alone — always a label or icon.
**Icons:** SF Symbols.
**No:** fake status bars, gradients as decoration, confetti, count-up animations.

---

### 5.1 Welcome — `reference-screens/Main.dc.html`
- App icon tile, title **"Free up photo space, honestly."**, subtitle "Find screenshots, similar shots and large videos, then decide what goes."
- Three promise rows (icon + title + line):
  1. **Everything stays on this iPhone** — "Your photos are never uploaded. No account, no tracking."
  2. **Nothing is deleted without your review** — "You check every item first. Deleted items wait in Recently Deleted for 30 days."
  3. **Your first 1 GB is free** — "Then CleanWise Pro, $2.99 a month or $9.99 a year. No weekly plans, no scare messages."
  *(Mockup shows "Free means free"; use this copy instead.)* Show prices from StoreKit (`product.displayPrice`), never hard-coded.
- Primary button **Continue** → Access explainer. Shown once (store `hasSeenWelcome` in `UserDefaults`).

### 5.2 Access explainer — `reference-screens/Access.dc.html`
- Title **"Look at your photos, on this iPhone"**, body text, gray box with three checks: on-device; "You can share only some photos and add more later."; "iOS asks you to confirm before anything is deleted."
- **Allow Access** → `PHPhotoLibrary.requestAuthorization(for: .readWrite)`. Caption: "iOS will ask next. You can change this anytime in Settings."
- Result routes to Home (full/limited) or Access denied.

### 5.3 Home — `reference-screens/Home.dc.html`, `HomeLimited.dc.html`
- Large title **Cleanup**. Toolbar: gear (Settings) on the left, **Review** pill with orange count badge on the right (no badge when 0).
- **Counter card** (Section 11): "FOUND SO FAR" / "About 4.2 GB" / "you could review"; rows "Marked to delete — About 310 MB" and "In Recently Deleted — About 1.1 GB" with an info button that opens the Recently Deleted explainer sheet.
- **Allowance row** (non-subscribers only), inside or under the counter card: "Free cleanup left: about 0.6 GB of 1 GB" with a small progress bar and a **See Pro** link → Paywall. Subscribers instead see nothing (or "CleanWise Pro" label in Settings only).
- **Scan progress card** while scanning: "Scanning 4,210 of 12,880 photos · Newest first" + progress bar. Hide when done.
- **Category cards** (tap → category screen): Screenshots "1,204 · about 2.1 GB"; Similar photos "86 groups · about 1.4 GB" (+ "· still finding" while scanning); Large videos "Biggest 100 · about 0.7 GB". Cards open even mid-scan.
- Footnote: "Sizes are estimates. Space returns to your iPhone after items leave Recently Deleted."
- **Limited access:** banner at top (`HomeLimited`): "You're sharing 240 photos — Cleanup works on these. Share more to find more." Buttons **Select More Photos** (`presentLimitedLibraryPicker`) and **Allow Full Access** (open Settings URL). Dismiss ✕ hides it until a category is opened. Counter label becomes "IN THE PHOTOS YOU'VE SHARED".
- **Empty states:** no photos → "No photos to check yet."; limited with 0 shared → explain and offer Select More Photos; category with 0 results → "Nothing here right now."

### 5.4 Access denied — `reference-screens/Denied.dc.html`
- Title **"Photo access is off"**, explanation, numbered steps (Open Settings → Photos → Full Access or Limited), **Open Settings** button (`UIApplication.openSettingsURLString`). Caption: "When you come back, the app checks again automatically."
- `.restricted`: same layout, text "Photo access is restricted on this iPhone, for example by Screen Time or a device profile." and **no** Settings button.

### 5.5 Screenshots — `reference-screens/Screenshots.dc.html`
- Back "Cleanup", "Review (n)" link. Title **Screenshots**, subtitle "1,204 · about 2.1 GB · newest first".
- Sections by month ("November 2026 · 8") with **Select month** (respects favorites rule).
- 4-column grid of tall tiles. Tap toggles selection (orange ring + check). Long-press opens full-screen preview.
- Bottom bar: **Swipe** button (→ Triage with this list) and primary **Mark N to delete** (disabled "Select screenshots" when 0). Marking adds to `MarkStore` as one undo step and shows a toast "N marked · Undo".

### 5.6 Similar groups — `reference-screens/Similar.dc.html`
- Title **Similar photos**, subtitle "86 groups · about 1.4 GB".
- Segmented control **Newest | Biggest**.
- One card per group: strip of 4 thumbnails + "+N" tile, "6 photos · about 21 MB", date/time. Tap → Group detail.

### 5.7 Group detail — `reference-screens/GroupDetail.dc.html`
- Back "Similar", **Undo** (disabled when nothing to undo). Header "6 photos · Today, 9:41 AM" and live summary "1 to keep · 2 to remove · about 7 MB".
- Large photo viewer with tag ("Keep" blue / "Remove" orange / "Not decided" dark), Favorite badge with heart when applicable, time + size caption.
- Thumbnail rail (all photos) with status dot; tap to switch.
- **Keep** / **Remove** toggle buttons for the current photo; **Keep this one, mark the rest** (skips favorites).
- **Done** returns to the list; decisions are already in `MarkStore`.

### 5.8 Large videos — `reference-screens/Videos.dc.html`
- Title **Large videos**, subtitle "Biggest first · sizes are estimates".
- Rows: thumbnail with duration badge, "About 612 MB", "Jul 4 · 4K", "In iCloud" badge when the original isn't local, round checkbox.
- Show top 100, **Show more** at the end.
- Bottom bar: **Swipe**, primary **Mark N · about X MB**.

### 5.9 Swipe triage — `reference-screens/Triage.dc.html`
- Opens on any list (all screenshots, a month, a similar group, videos).
- Top bar: **Done**, progress "12 of 140", **Undo** (unlimited steps this session; also shake-to-undo).
- Card stack: drag left = Remove, right = Keep, up = Skip, with rotation and a "REMOVE"/"KEEP" label fading in as you drag. Tap card = full preview. Haptic on each decision.
- Hint row "← Swipe left to remove · Swipe right to keep →".
- Buttons **Remove / Skip / Keep** repeat the gestures (required for accessibility and VoiceOver; add accessibility actions too).
- Footer link: "14 marked · about 96 MB · **Review now**" → Review.
- Leaving keeps all marks.

### 5.10 Review tray — layout C — `reference-screens/ReviewC.dc.html`
*(ReviewC's blue/black/light theme switch is design-only; the app uses the light/dark tokens above. The mockup's "Delete" button shows no allowance line — add it as described here.)*
- Back "Cleanup", **Edit selection** (→ the category with the most marks). Title **Before you delete**.
- **Receipt card:** rows "Screenshots × 14 — about 25 MB", "Similar photos × 8 — about 28 MB", "Large videos × 1 — about 257 MB", divider, total "23 items — about 310 MB". Tapping a row opens a list of those marked items with per-item **Unmark** (undoable) and **Unmark all**.
- **WHAT HAPPENS NEXT** card with 3 numbered steps:
  1. **Today** — "Moved to Recently Deleted. With iCloud Photos, removed from your other devices too." (iCloud sentence only if iCloud Photos appears to be on; if you can't detect it reliably, always show it.)
  2. **For 30 days** — "You can recover anything from Recently Deleted."
  3. **Space comes back** — "When Recently Deleted is emptied, by you or by iOS after 30 days."
- **Allowance line** (non-subscribers): "Free cleanup left: about 0.6 GB." If the selection is bigger than what's left, show under it: "This selection is about 1.3 GB. Subscribe to CleanWise Pro or remove some items."
- Primary **Delete 23 items** (orange). Secondary **Keep reviewing** (→ back).
- If nothing is marked: empty state "Nothing marked yet" + button back to Home.

### 5.11 Confirm delete sheet — `reference-screens/ConfirmDelete.dc.html`
- Bottom sheet: trash icon, **"Delete 23 items?"**, "14 screenshots · 8 photos · 1 video · about 310 MB".
- Box: "These go to **Recently Deleted for 30 days**. You can recover them there." / "Your iPhone gets the space back after they're removed from Recently Deleted." / iCloud sentence.
- Caption "iOS will ask you to confirm once more."
- **Delete 23 items** (orange) → deletion flow (Section 9). **Cancel** closes.

### 5.12 Done — `reference-screens/Done.dc.html`
- Check icon, **"23 items moved to Recently Deleted"**, "About 310 MB".
- Card **Free the space now**: "They stay in Recently Deleted for 30 days, then iOS removes them. To free the space sooner:" + chips Photos › Collections › Utilities › Recently Deleted › Select › Delete All.
- Card **Changed your mind?**: "You can recover them from Recently Deleted for 30 days. This app can't undo a delete."
- Non-subscribers: line "Free cleanup left: about 0.4 GB."
- **Back to Cleanup**. Request a rating with `RequestReviewAction` here when this delete was ≥ ~200 MB, at most once per app version.

### 5.13 Paywall (sheet, not drawn — build from this)
Shown when: (a) the user taps Delete and the selection exceeds the remaining free allowance, or (b) the user taps **See Pro** on Home/Settings.
- Header: **CleanWise Pro** — "Unlimited cleanup. Same honest app."
- Context line when triggered by a delete: "You've used about 0.6 GB of your free 1 GB. This selection is about 1.3 GB."
- What Pro includes (plain list): "Delete as much as you want, whenever you want" · "Everything stays on your iPhone" · "Cancel anytime in Settings".
- Two plan options (radio cards), prices from StoreKit:
  - **Yearly — $9.99/year** (preselected; label "Best value", show per-month equivalent only if computed from `product.price`, e.g. "about $0.83/month")
  - **Monthly — $2.99/month**
- Primary **Subscribe** → `product.purchase()`.
- Secondary **Not now** (closes; selection stays marked). If triggered by delete, also offer **Edit selection**.
- Footer (required by App Review 3.1.2): "Payment is charged to your Apple Account. Subscription renews automatically unless cancelled at least 24 hours before the end of the period. Manage or cancel in Settings › Apple Account › Subscriptions." Links **Terms of Use (EULA)** and **Privacy Policy**, and **Restore Purchases**.
- No countdowns, no fake discounts, no "limited time", no free trial, no pre-checked upsells. Closing button always visible.
- After a successful purchase: dismiss and continue the delete flow automatically if it was triggered by a delete.

### 5.14 Settings (not drawn — build from this)
Grouped `List`:
- **CleanWise Pro**: status ("Free — about 0.6 GB of 1 GB cleanup left" or "Pro — Yearly, renews Mar 3, 2027"), **See Pro** (free users) or **Manage Subscription** (`.manageSubscriptionsSheet`), **Restore Purchases** (`AppStore.sync()`).
- **Photo access**: current status text + **Change in Settings**.
- **About**: Privacy Policy (link), Terms of Use (link), Contact Support (mailto), version/build.
- **How CleanWise works**: short page restating the trust rules and Recently Deleted explanation.

### 5.15 Recently Deleted explainer (sheet)
"Deleted photos and videos stay in Recently Deleted for 30 days, so you can recover them. Your iPhone gets the space back when they're removed from there, either by you or automatically after 30 days." + the Photos › … › Delete All path.

---

## 6. Photo access

| Status | Behavior |
|---|---|
| `.notDetermined` | Show Access explainer; request only on button tap. |
| `.authorized` | Scan entire library. |
| `.limited` | Scan shared assets only; banner (5.3); counts say "in the photos you've shared". |
| `.denied` | Access denied screen; never re-prompt. |
| `.restricted` | Restricted variant, no Settings button. |

- Re-check status on launch and whenever `scenePhase` becomes `.active`.
- Register `PHPhotoLibraryChangeObserver`; when the limited selection grows, scan only the new assets.
- Marks for assets that become invisible are hidden but kept; they reappear if access returns.

---

## 7. Scanning

All scanning uses **local thumbnails**, newest first, `isNetworkAccessAllowed = false`. Works the same with Optimize iPhone Storage.

### Screenshots
`PHFetchOptions` predicate `(mediaSubtypes & %d) != 0` with `PHAssetMediaSubtype.photoScreenshot.rawValue`, sorted by `creationDate` desc. No image loading — fills first.

### Similar photos
1. Candidates: images that are not screenshots, sorted by `creationDate` asc (bursts return their representative by default — fine).
2. **Time buckets:** new bucket when the gap to the previous photo > 60 s. Skip single-photo buckets. Split buckets > 50 photos into windows of 50.
3. **Thumbnail:** `PHImageManager.requestImage` 360×360 pt, `.aspectFit`, `deliveryMode = .highQualityFormat`, `resizeMode = .fast`, `isNetworkAccessAllowed = false`. No local image → mark asset `notLocal`, continue.
4. **Feature print:** Vision `GenerateImageFeaturePrintRequest`. Cache as `Data` + Vision revision, keyed by `localIdentifier`.
5. **Grouping:** in time order, each photo joins the first group whose **anchor** (first photo) is within `SimilarityConfig.maxDistance`; else it starts a new group. Compare to the anchor, not the previous photo (prevents chaining).
6. Keep groups with ≥ 2 photos. Default sort newest first; toggle biggest first.

`SimilarityConfig.maxDistance` is one constant. **Do not guess a final value** — expose it for tuning and ship a debug-only calibration screen or test that prints false matches/misses for a labeled pair set. Ask Indira for the calibrated value before release (Section 18).

### Large videos
Fetch `.video` assets, estimate size, sort desc, show top 100 with "Show more". "In iCloud" badge: lazily for visible rows, `PHImageManager.requestAVAsset` with `isNetworkAccessAllowed = false`; `PHImageResultIsInCloudKey == true` → badge.

### Performance
- `ScanEngine` actor, `TaskGroup` with max 4 concurrent thumbnail+Vision jobs, `autoreleasepool` per image, UI updates throttled to every 0.5 s.
- Cached prints reused across launches; rescans only process new identifiers.
- Pause scanning in background; resume on foreground. Resume after app kill from the cache.
- On memory warning: cancel in-flight Vision jobs, drop concurrency to 2, resume.

---

## 8. Marks and undo

- `MarkStore` holds one decision per asset: `.remove`, `.keep` or none. `.keep` hides the asset from future suggestions in that category.
- Every change goes through `MarkStore.apply(_ action: MarkAction)`, which pushes the inverse onto an in-memory undo stack. Bulk actions are one undo step.
- Marks persist in SwiftData and survive relaunch. The undo stack does not (cleared on successful delete or app quit).
- The Review badge count = number of `.remove` marks on currently visible assets.

---

## 9. Deletion flow

1. User taps **Delete N items** in the Review tray.
2. **Entitlement/allowance check** (Section 10). If not Pro and `selectionBytes > remainingAllowance` → show Paywall; stop.
3. Show **Confirm delete sheet** (5.11).
4. On Delete: re-fetch marked identifiers with `PHAsset.fetchAssets(withLocalIdentifiers:)`. Drop missing ones and note "2 items were already deleted".
5. **One call:** `PHPhotoLibrary.shared().performChanges { PHAssetChangeRequest.deleteAssets(assets as NSFastEnumeration) }`.
6. iOS shows its own prompt (cannot be skipped or changed).
7. **Success:** clear those marks; add a `CleanupRecord` (count, estimated bytes); if not Pro, add the bytes to `AllowanceService.used`; show Done.
8. **User cancelled** (`PHPhotosError.userCancelled`): change nothing; toast "Nothing was deleted. Your selections are still here."
9. **Other error:** keep marks; plain message "Couldn't delete right now. Your selections are saved." + Retry. Log the error code with `os.Logger` (on-device only).

**Hard rules:** only `DeletionService` calls `deleteAssets`; `DeletionService` is only reachable from the Review tray; never pre-select during scans; favorites excluded from bulk actions.

---

## 10. Free allowance and subscription (StoreKit 2)

### Products (App Store Connect → Subscriptions)
| Item | Value |
|---|---|
| Subscription group | `CleanWise Pro` |
| Monthly | Product ID `com.indira.cleanwise.pro.monthly` · $2.99 · 1 month |
| Yearly | Product ID `com.indira.cleanwise.pro.yearly` · $9.99 · 1 year |
| Free trial / intro offers | None |
| Family Sharing | On |
| Level order | Yearly and Monthly at the same level (crossgrade) |

Requires the **Paid Applications agreement** (tax + banking) in App Store Connect before testing in sandbox/TestFlight.

### `EntitlementService`
- Load products with `Product.products(for:)`; display `displayPrice` and `subscription.subscriptionPeriod` — never hard-code prices.
- `isPro` = any verified transaction in `Transaction.currentEntitlements` for either product that isn't revoked/expired.
- Listen to `Transaction.updates` at app launch; `finish()` verified transactions.
- `purchase(product)` → handle `.success(.verified)`, `.userCancelled`, `.pending` (show "Waiting for approval" — Ask to Buy).
- Restore: `try await AppStore.sync()`.
- Manage: `.manageSubscriptionsSheet(isPresented:)`.
- Only treat **verified** transactions as entitlements. No server, no receipt upload.

### `AllowanceService` (free 1 GB)
- **Allowance:** 1,000,000,000 bytes (1 GB, decimal — matches how iOS shows storage).
- **Counts:** the estimated bytes of assets **successfully** deleted while not Pro. Cancelled or failed deletes don't count.
- **Storage:** Keychain item (`kSecClassGenericPassword`, service `com.indira.cleanwise.allowance`, accessible `AfterFirstUnlock`) so it survives reinstall on the same device. Store `{ usedBytes: Int64 }` as JSON.
- **Check before delete:** if `!isPro && selectionBytes > remaining` → Paywall. (A selection that fits within `remaining` proceeds normally.)
- If `remaining == 0`, scanning and marking still work; only Delete leads to the Paywall.
- Pro users: allowance not checked or shown.
- If a subscription lapses, the user returns to the free state with whatever allowance remains (usually 0).

### App Review notes for subscriptions
- Paywall must show title, length, price, auto-renew terms, Terms of Use and Privacy Policy links (5.13).
- Metadata must say the first 1 GB is free and cleanup beyond that requires a subscription.

---

## 11. Space counter and size estimates

| Line | Calculation | Copy |
|---|---|---|
| Found | Sum of estimated bytes for all category items, minus `.keep` marks (de-duplicate assets appearing in more than one category) | "About 4.2 GB you could review" |
| Marked | Sum for `.remove` marks | "About 310 MB marked to delete" |
| Moved | Sum of `CleanupRecord` in the last 30 days | "About 1.1 GB in Recently Deleted" |

- Always "about". Format with `ByteCountFormatter` (`.file` style).
- Never compare to total device storage or show a percentage gauge.

### `SizeEstimator` (documented APIs only)
- **Videos:** `duration × perMinuteRate(pixelWidth, pixelHeight)`, using the HEVC rates iOS lists under Settings › Camera › Record Video; higher rate for slow-motion (`mediaSubtypes` contains `.videoHighFrameRate`). Put the rate table in one place.
- **Photos:** `pixelWidth × pixelHeight × bytesPerPixel`, with factors per type (HEIC photos, JPEG, PNG screenshots). Put the factors in one place.
- Before release, calibrate the rates/factors against Settings › General › iPhone Storage › Photos on 3+ devices (goal: within ~20% on large selections) — see Section 18.
- Do **not** use `PHAssetResource` `value(forKey: "fileSize")` (undocumented).

---

## 12. Data model (SwiftData, local only, excluded from iCloud backup)

| Model | Fields |
|---|---|
| `ScannedAsset` | `localIdentifier` (unique), `mediaType`, `creationDate`, `isScreenshot`, `isFavorite`, `pixelWidth`, `pixelHeight`, `duration`, `estimatedBytes`, `scanState` (pending / scanned / notLocal / failed), `lastSeen` |
| `FeaturePrintRecord` | `localIdentifier`, `data`, `visionRevision`, `createdAt` (discard on revision change) |
| `SimilarGroup` | `id`, `anchorIdentifier`, `memberIdentifiers: [String]`, `startDate`, `estimatedBytes` (rebuilt each scan) |
| `Mark` | `localIdentifier`, `decision` (remove / keep), `category`, `markedAt` |
| `CleanupRecord` | `date`, `itemCount`, `estimatedBytes` |

- Include a schema version from day one (`VersionedSchema`).
- Housekeeping after each scan: delete rows for identifiers PhotoKit no longer returns; drop `CleanupRecord` older than 30 days.
- Allowance lives in Keychain, **not** SwiftData. Entitlement comes from StoreKit, never cached as truth.

---

## 13. Edge cases

| Case | Behavior |
|---|---|
| Library changes during scan | Queue via change observer; scan new assets after the current pass; removed assets disappear from lists and marks. |
| Marked item deleted elsewhere | Dropped at re-fetch; "N items were already deleted". |
| User cancels iOS prompt | Nothing changes; marks stay; allowance unchanged. |
| Access changes while app open | Re-check on foreground; hide-but-keep marks for invisible assets. |
| Thumbnail not local | `notLocal`; Home note "312 photos couldn't be checked because they're only in iCloud". No retry loop. |
| Empty library / 0 shared | Empty states (5.3). |
| 50,000+ photos | Stream results newest first; no cap; cache makes relaunch fast. |
| App killed mid-scan | Resume from cache. |
| Favorites | Heart badge; excluded from bulk actions. |
| Hidden album / shared albums | Not fetched. |
| Live Photos | One item; note "includes its video" in detail. |
| Huge selection (5,000+) | Still one `deleteAssets` call; test timing on device. |
| Purchase pending (Ask to Buy) | Paywall shows "Waiting for approval"; selection stays marked. |
| Subscription expires | Back to free state; allowance remaining shown. |
| Offline | Everything works; prices may fail to load → Paywall shows "Can't load prices right now" + Retry. |

Error copy: plain language, what happened + what to do. Never show raw error codes.

---

## 14. Privacy and App Store

### Build checklist
- [ ] No third-party packages (check `Package.resolved`).
- [ ] No `URLSession`/WebKit/networking code (StoreKit is allowed). Add a unit test that fails if networking symbols appear in the app target.
- [ ] Privacy manifest matches Section 3.
- [ ] `os.Logger` only, photo identifiers marked `.private`.

### App Store Connect
- **Name:** CleanWise: Photo Cleanup · **Subtitle:** Clear storage & duplicates
- **Keywords (≤100 chars, no spaces):** `space,full,screenshots,similar,delete,video,declutter,free,up,remove,organize,gallery,camera,roll` (check ≤100 characters before saving)
- **Category:** Utilities · **Age rating:** 4+
- **App Privacy:** Data Not Collected
- **Privacy policy URL / Support URL / Terms of Use:** see Section 18
- **Screenshot 1 caption:** "Your first 1 GB free. Everything on your iPhone. You decide what goes."
- **Pricing and Availability:** turn **off** "iPhone and iPad Apps on Apple Silicon Macs". Remove the accidental macOS platform if still present.
- **Review notes:** "CleanWise reads the photo library only to find screenshots, similar photos and large videos for the user to review and delete. All analysis is on-device with Apple Vision; the app makes no network requests and collects no data. Nothing is deleted until the user confirms in the Review screen and the standard PhotoKit system prompt. Items go to Recently Deleted. The first 1 GB of cleanup is free; unlimited cleanup requires the CleanWise Pro auto-renewable subscription. The app works with Limited photo access."

### Metrics (no SDKs)
App Store Connect Analytics (impressions, conversion, downloads, retention, subscriptions), Xcode Organizer (crashes), ratings/reviews.

---

## 15. Testing

**Unit tests (XCTest/Swift Testing, fakes for PhotoKit/StoreKit):**
- `MarkStore`: every action + undo, bulk undo, persistence.
- Time bucketing & grouping: gaps, 50-photo windows, anchor rule.
- `SizeEstimator`: known inputs → expected outputs.
- `DeletionService`: success, cancel, missing assets, other error; marks cleared only on success; allowance updated only on success and only when not Pro.
- `AllowanceService`: remaining math, Keychain round-trip, paywall trigger when selection > remaining.
- `EntitlementService` with StoreKit Configuration file / `SKTestSession`: purchase, cancel, pending, restore, expiry, revocation.
- No-networking-symbols test.

**Device checklist (3+ iPhones incl. the oldest iOS 18 device):**
- [ ] Fresh install → full access → scan → mark → delete → appears in Recently Deleted.
- [ ] Limited with 20 photos → banner → add 20 → incremental rescan.
- [ ] Deny → Settings → grant → return.
- [ ] Cancel iOS prompt → nothing deleted, marks kept, allowance unchanged.
- [ ] Use ~1 GB free → next delete shows Paywall; Not now keeps marks.
- [ ] Subscribe (sandbox) → delete continues → unlimited afterwards; restore on second device; cancel/expire → back to free.
- [ ] Reinstall app → allowance used is remembered (Keychain).
- [ ] Optimized iCloud library → scan completes, "couldn't be checked" count correct.
- [ ] 10,000+ library: scan time, memory, relaunch speed.
- [ ] Largest Dynamic Type, VoiceOver through the whole delete and purchase flows, dark mode.
- [ ] Airplane mode: everything except loading prices works.
- [ ] Size estimates vs Settings › iPhone Storage.

**TestFlight:** 1 week, 10–20 testers including 3+ people over 60. Watch whether they understand Recently Deleted and the free 1 GB without help.

---

## 16. Build milestones (in order)

| # | Build | Done when |
|---|---|---|
| 1 | Project setup, Theme tokens, `AccessService` (all states), Welcome, Access explainer, Denied, Limited banner, SwiftData models, `ScanEngine` skeleton, **Screenshots** category + screen | Screenshots fill on a real device under full and Limited access |
| 2 | `MarkStore` + undo, Review tray (C), Confirm sheet, `DeletionService`, Done, **Large videos** with size estimates | Mark → undo → cancel prompt → delete works end to end |
| 3 | Thumbnail pipeline, feature prints + cache, time buckets, grouping, Similar list + Group detail, calibration tooling | Groups look right on a real library; false matches rare |
| 4 | Swipe triage on all lists, Home counter + scan progress, empty/error states | All Home and category flows work |
| 5 | `AllowanceService`, `EntitlementService`, Paywall, Settings, StoreKit config file, paywall trigger in delete flow | Free 1 GB → paywall → sandbox purchase → unlimited; restore works |
| 6 | Accessibility pass (XXXL, VoiceOver), privacy manifest, app icon, App Store assets, device checklist | Every checklist item in Section 15 passes |
| 7 | TestFlight, fixes, submit | Approved; phased release on |

---

## 17. Later (do not build now — keep hooks)

- Blur detection (new `CleanupCategory`)
- Best-shot auto-pick and bulk select
- HEVC/1080p video compression with metadata preserved (extend `DeletionService` with "replace original")
- iPhone-vs-iCloud split counter (counter view model already separates the two)
- Appearance picker: System / Light / Dark / Blue (tokens already in `Theme.swift`)
- "Set up for a parent" mode, widget, background scans

---

## 18. Open items — confirm with Indira before release

1. **Privacy policy URL, Terms of Use URL (or use Apple's standard EULA), support email/URL.**
2. **Final app icon artwork.**
3. **`SimilarityConfig.maxDistance`** — calibrated value from the labeled pair set.
4. **Size estimate factors** — calibrated rates for videos and photos.
5. **Free allowance on subscription lapse** — spec assumes no reset (users keep whatever was left). Confirm.
6. **Paid Applications agreement** completed in App Store Connect (needed for subscription testing).

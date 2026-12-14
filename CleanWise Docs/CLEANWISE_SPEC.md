# CleanWise — iOS Build Specification

**Version:** 1.0 (single launch release) · **Spec revision:** 3 · **Updated:** 2026-12-04 · **Owner:** Indira

> **Revision 3 changes (2026-12-04):** Home screen (5.3) now documents the **current built Home** exactly — keep it. **Blurry photos and Duplicates are Pro features** (open item 18.7 resolved): free users see their counts, Pro is needed to act on them (5.16, 5.17, trust rule 7). The paywall line "Find blurry photos and duplicates" is now correct and stays (5.13). App Store metadata must say which features are Pro (14).

> **Revision 2 changes (2026-12-04):** Blurry photos and Duplicates are **built and in scope** — do not remove or rebuild them (sections 1, 4, 5.3, 5.16–5.17, 7, 11, 13, 15). Home screen copy fixes added (5.3). Paywall benefit list depends on open item 18.7. Product ID conflict added as open item 18.8. Section 17 backlog updated with the next feature ideas.
**Bundle ID:** `com.indira.cleanwise` · **App Store name:** `CleanWise: Photo Cleanup`
**Platform:** iPhone only · iOS 18.0+ · SwiftUI · Swift 6 · no third-party dependencies

---

## 0. Instructions for Claude (read first)

You are building CleanWise in Xcode from this document. Follow these rules:

1. **This spec is the source of truth.** If something here conflicts with your defaults, follow the spec. If something is missing, ambiguous or seems wrong, **stop and ask Indira** before inventing behavior. Section 18 lists known open items.
2. **Build in the milestone order in Section 16.** Each milestone must compile, run on a real iPhone and pass its "done when" check before you start the next.
3. **Never weaken the trust rules (Section 2).** No auto-deletion, no "junk/cache/virus/speed" language, no networking code, no analytics or crash SDKs, no third-party packages.
4. **Reference screens** are in the `reference-screens/` folder that comes with this file (HTML mockups, 390×844). Use them for layout, spacing and copy. Where a mockup and this spec disagree, **this spec wins**. The Paywall, Settings, Blurry photos and Duplicates screens are not drawn; see Sections 5.13–5.14 and 5.16–5.17.
5. Keep all PhotoKit, Vision and StoreKit code inside services. SwiftUI views never import `Photos` or `StoreKit` directly (except `StoreKit` view modifiers such as `.manageSubscriptionsSheet`).
6. Write unit tests as listed in Section 15 alongside each milestone.
7. **The app already exists in the Xcode project.** Before changing anything, read the existing code. In particular, the **Blurry photos** and **Duplicates** categories are already implemented: keep them, keep their existing detection logic, and only change them when Indira asks or when they break a trust rule (Section 2).

---

## 1. Product summary

CleanWise is an honest iPhone photo cleaner. It finds **screenshots**, **similar photos**, **blurry photos**, **exact duplicates** and **large videos**, lets the user review them by grid or swipe, and deletes only what the user confirms. Everything runs on-device. Nothing is uploaded. The app never claims to do anything iOS doesn't allow (no "junk", "cache", "speed up", "virus").

**Business model:** scanning, browsing and marking are always free. The **first 1 GB of cleanup is free** (lifetime allowance per device). After that, **CleanWise Pro** gives unlimited cleanup: **$2.99/month** or **$9.99/year** (auto-renewable subscriptions, no free trial, Family Sharing on).

**Audience:** iPhone owners with full storage, including older users and adult children setting up a parent's phone. Design for large text and plain language.

### In scope for this release
- Screenshot group
- Similar-photo groups (time buckets + Vision feature prints)
- Largest-videos list (delete only, no compression)
- **Blurry photos** (built) — out-of-focus shots
- **Duplicates** (built) — identical copies
- Swipe triage with undo
- Review tray (layout "C · What happens next") with one batched delete
- Space counter with Recently Deleted explanation
- Free 1 GB cleanup allowance + subscription paywall (StoreKit 2)
- Settings screen (subscription, restore, allowance, privacy, support)
- Light and dark mode following the system

### Out of scope (do not build; see Section 17)
Best-shot auto-pick, bulk select across groups, video compression, iPhone-vs-iCloud split counter, Appearance picker / Blue theme, widgets, background scanning, iPad layout, localization.

---

## 2. Trust rules (non-negotiable)

1. **Nothing is deleted until the user reviews it.** Screens only *mark*. Deletion happens once, from the Review tray, after the app's own confirmation sheet **and** the iOS system prompt.
2. **Every delete explains where items go:** "These go to Recently Deleted for 30 days. You can recover them there."
3. **Every mark can be undone** — in triage, group detail, lists and the Review tray.
4. **Numbers are honest.** Sizes are estimates and always say "about". Never claim space is freed before Recently Deleted is emptied.
5. **Nothing leaves the device.** No network code, no analytics, no crash SDKs, no accounts. App Privacy label: **Data Not Collected**. (StoreKit purchases are handled by Apple and don't change this.)
6. **No scare tactics.** Never use "junk", "cache", "virus", "speed up", "boost", "critical", red warning gauges, countdown timers or fake progress.
7. **Scanning is never paywalled.** Every category is scanned for every user, and its count and size are always shown on Home. Screenshots, Similar photos and Large videos can be browsed and marked for free; cleanup beyond the free 1 GB requires Pro. **Blurry photos and Duplicates are Pro features** and carry a visible **Pro** label wherever they appear, so free users know before tapping.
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
| `NSPhotoLibraryUsageDescription` | `Scans your photos on this iPhone to find screenshots, duplicates, similar or blurry shots and large videos you can delete. Your photos never leave your device.` |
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
| `CleanupCategory` (protocol) | One per category: `ScreenshotsCategory`, `SimilarCategory`, `LargeVideosCategory`, `BlurryCategory` (built), `DuplicatesCategory` (built). Each fetches candidates, builds items/groups and reports estimated size. (If the existing code names these differently, keep the existing names.) |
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
    Blurry/       BlurryPhotosView, … (built)
    Duplicates/   DuplicateGroupsView, … (built)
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
**Current built Home (Dec 4, 2026) — this layout is approved; keep it.** The mockup `Home.dc.html` is older; where they differ, follow this section.

- **Navigation bar:** centred title **CleanWise**; round gear button (Settings) on the left; **Review** pill button on the right. When items are marked, the Review pill shows the count, e.g. "Review (23)" or an orange badge; with nothing marked it shows just "Review".
- **Counter card** (Section 11), in this order:
  1. Large number **"About 3.32 GB"** with the line "found so far, you could review" under it.
  2. Row **Marked to delete** — "None yet" when nothing is marked, otherwise "About 310 MB".
  3. Row **In Recently Deleted** — "About 152.4 MB" with an ⓘ button that opens the Recently Deleted explainer sheet (5.15); "None" when 0.
  4. **Allowance row** (free users only): "Free cleanup left: about 847.6 MB of 1 GB", a progress bar under it showing the share **left**, and an **Unlock Pro** link on the right → Paywall. Pro users don't see this row.
- **Scan progress card** while scanning: "Scanning 4,210 of 12,880 photos · Newest first" + progress bar. Hide when done.
- **Category cards** (rounded card, icon tile on the left, title, subtitle, chevron), in this order:

| Card | Example subtitle | Label |
|---|---|---|
| Screenshots | "18 · about 24.4 MB" | — |
| Similar photos | "7 groups · about 73.2 MB" (+ "· still finding" while scanning) | — |
| Large videos | "9 videos · about 3.24 GB" ("100 biggest · about X" when capped) | — |
| Blurry photos | "7 · about 17.1 MB" | **Pro** pill next to the title (free users only) |
| Duplicates | "5 · about 12.2 MB" | **Pro** pill next to the title (free users only) |

  Cards open even mid-scan. Pro users see no Pro pills.
- **Footnote:** "Sizes are estimates. Space returns to your iPhone after items leave Recently Deleted."
- **Card subtitle rules (fixes from the current build):**
  - Every card shows a **count and size** once results exist — never a description like "Find out-of-focus shots" in place of results.
  - While a category is still being checked: "Checking…" (with count so far if any). When finished with nothing found: "Nothing found".
  - Large videos: "N videos · about X" when there are fewer than 100; "100 biggest · about X" when capped. Never "Biggest 9".
  - Pro-only categories show the **Pro** pill (done in the current build).
- **Counter copy:** "None yet" / "None" for zero amounts; "about" only for non-zero amounts (done in the current build).
- **Found total** includes Blurry photos and Duplicates (they are real findings), counting each asset once (Section 11).
- **Limited access:** banner at top (`HomeLimited`): "You're sharing 240 photos — Cleanup works on these. Share more to find more." Buttons **Select More Photos** (`presentLimitedLibraryPicker`) and **Allow Full Access** (open Settings URL). Dismiss ✕ hides it until a category is opened. The line under the big number becomes "found so far in the photos you've shared".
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
- Opens on any list (all screenshots, a month, a similar group, videos, blurry photos, a duplicate set).
- Top bar: **Done**, progress "12 of 140", **Undo** (unlimited steps this session; also shake-to-undo).
- Card stack: drag left = Remove, right = Keep, up = Skip, with rotation and a "REMOVE"/"KEEP" label fading in as you drag. Tap card = full preview. Haptic on each decision.
- Hint row "← Swipe left to remove · Swipe right to keep →".
- Buttons **Remove / Skip / Keep** repeat the gestures (required for accessibility and VoiceOver; add accessibility actions too).
- Footer link: "14 marked · about 96 MB · **Review now**" → Review.
- Leaving keeps all marks.

### 5.10 Review tray — layout C — `reference-screens/ReviewC.dc.html`
*(ReviewC's blue/black/light theme switch is design-only; the app uses the light/dark tokens above. The mockup's "Delete" button shows no allowance line — add it as described here.)*
- Back "Cleanup", **Edit selection** (→ the category with the most marks). Title **Before you delete**.
- **Receipt card:** one row per category that has marks, e.g. "Screenshots × 14 — about 25 MB", "Similar photos × 8 — about 28 MB", "Blurry photos × 5 — about 12 MB", "Duplicates × 6 — about 18 MB", "Large videos × 1 — about 257 MB", divider, total "23 items — about 310 MB". Tapping a row opens a list of those marked items with per-item **Unmark** (undoable) and **Unmark all**.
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
Shown when: (a) the user taps Delete and the selection exceeds the remaining free allowance, (b) the user taps **Unlock Pro** on Home or Settings, or (c) a free user tries to act in a Pro category (Blurry photos, Duplicates).
- Header: **CleanWise Pro** — "Unlimited cleanup. Same honest app."
- Context line when triggered by a delete: "You've used about 0.6 GB of your free 1 GB. This selection is about 1.3 GB."
- What Pro includes (plain list, in this order): "Delete as much as you want, whenever you want" · "Find blurry photos and duplicates" · "Everything stays on your iPhone" · "Cancel anytime in Settings". (Blurry photos and Duplicates are Pro-only, so this line is accurate. If either ever becomes free, remove the line — the paywall must never list something free users already have or that the app doesn't do.)
- When opened from a Pro category, the context line names it: "Unlock Pro to review and delete the 7 blurry photos we found."
- Plan labels come from `product.subscription?.subscriptionPeriod` — never hard-coded. Yearly must read "Yearly — $9.99/year", Monthly "Monthly — $2.99/month". (A build showed "Monthly — $9.99/month" for the yearly plan; check the StoreKit configuration file durations and the label code.)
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
- **CleanWise Pro**: status ("Free — about 0.6 GB of 1 GB cleanup left" or "Pro — Yearly, renews Mar 3, 2027"), **Unlock Pro** (free users) or **Manage Subscription** (`.manageSubscriptionsSheet`), **Restore Purchases** (`AppStore.sync()`).
- **Photo access**: current status text + **Change in Settings**.
- **About**: Privacy Policy (link), Terms of Use (link), Contact Support (mailto), version/build.
- **How CleanWise works**: short page restating the trust rules and Recently Deleted explanation.

### 5.15 Recently Deleted explainer (sheet)
"Deleted photos and videos stay in Recently Deleted for 30 days, so you can recover them. Your iPhone gets the space back when they're removed from there, either by you or automatically after 30 days." + the Photos › … › Delete All path.

### Pro gating for Blurry photos and Duplicates (applies to 5.16 and 5.17)
- **Free users:** the Home card shows count, size and the **Pro** pill. Tapping it opens the category so they can **see** what was found (honest preview, nothing hidden), with a banner at the top: "Blurry photos is part of CleanWise Pro. Unlock Pro to review and delete these." + **Unlock Pro** → Paywall. Selecting, marking, **Swipe** and "Keep one copy in every set" are disabled (or open the Paywall when tapped). If the existing build simply opens the Paywall on tap instead of a preview, keep it — ask Indira before changing.
- **Pro users:** full access; no Pro pill; marks go to the Review tray like any category; no allowance check.
- These items **are** included in the Home "Found" total for everyone (they are real findings) but never in a free user's Review tray.
- If a Pro subscription lapses, existing marks from these categories are hidden from the Review tray (kept in storage) until Pro is active again.

### 5.16 Blurry photos — Pro (built — not drawn; keep existing UI, align with these rules)
- Title **Blurry photos**, subtitle "42 · about 96 MB · blurriest first".
- One-line explanation under the title: "Out-of-focus or shaky shots. Check before deleting — some blur is on purpose."
- 3- or 4-column grid, blurriest first; tap to select, long-press for full-screen preview (blur is hard to judge in a thumbnail).
- Bottom bar: **Swipe** and **Mark N to delete**. No "select all" that includes favorites.
- Portrait-mode and Live Photos may look soft by design: if the existing detector flags them, keep them but never pre-select.

### 5.17 Duplicates — Pro (built — not drawn; keep existing UI, align with these rules)
- Title **Duplicates**, subtitle "17 sets · about 58 MB".
- One-line explanation: "Identical copies of the same photo. Keeping one loses nothing." (Different from **Similar photos**, which are near-identical shots where you choose the best.)
- One card per set: thumbnails, "3 copies · about 7 MB", which copy is oldest.
- Set detail: all copies side by side with date, size and album info; **Keep this one, mark the rest**.
- Optional bulk action **Keep one copy in every set** — only on the user's tap, keeps the oldest copy (or the favorite if one is a favorite), shows "Marks 23 copies · about 58 MB" before applying, and is one undo step.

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

### Blurry photos (built)
Keep the existing detector. Requirements it must meet:
- Runs on local thumbnails only (`isNetworkAccessAllowed = false`), excludes screenshots and videos.
- Uses one tunable constant for the blur threshold (e.g. `BlurConfig.threshold`) kept in one place — see open item 18.9.
- Results sorted blurriest first; never pre-selected.
- Document the method used (e.g. Laplacian variance via Accelerate, or Vision aesthetics score) in a code comment at the top of `BlurryCategory`.

### Duplicates (built)
Keep the existing detector. Requirements it must meet:
- Only **true copies** (same pixel dimensions and visually identical, e.g. feature-print distance ≈ 0 or identical perceptual hash). Near-identical shots belong in Similar, not here.
- Never offers to delete the last remaining copy of a set.
- An asset that is both a duplicate and in a similar group is counted **once** in the Home total and the Review receipt (see Section 11).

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
- **Pro unlocks two things:** unlimited cleanup, and the Blurry photos and Duplicates categories (5.16–5.17 gating rules).
- If a subscription lapses, the user returns to the free state with whatever allowance remains (usually 0).

### App Review notes for subscriptions
- Paywall must show title, length, price, auto-renew terms, Terms of Use and Privacy Policy links (5.13).
- Metadata must say the first 1 GB is free and that unlimited cleanup **and the Blurry photos and Duplicates features** require a subscription (App Review 2.3.2).

---

## 11. Space counter and size estimates

| Line | Calculation | Copy |
|---|---|---|
| Found | Sum of estimated bytes for all category items, minus `.keep` marks. **Count each asset once** even if it appears in several categories (e.g. a photo that is blurry and a duplicate). For a duplicate set or similar group, count only the copies that could be removed, not the one that would be kept. | "About 4.2 GB you could review" |
| Marked | Sum for `.remove` marks | "About 310 MB marked to delete" — or "None yet" when 0 |
| Moved | Sum of `CleanupRecord` in the last 30 days | "About 1.1 GB in Recently Deleted" — or "None" when 0 |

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
| Same photo in several categories | One mark per asset: marking it in Duplicates shows it as marked in Blurry/Similar too; counted once in totals and the receipt. |
| Deleting would remove every copy in a duplicate set | Not possible from Duplicates screens; if marks from other categories would do it, warn in the Review tray: "This removes every copy of 1 photo." |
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
- **Keywords (≤100 chars, no spaces):** `space,full,screenshots,similar,blurry,delete,video,declutter,free,up,remove,organize,gallery,roll` (check ≤100 characters before saving)
- **Category:** Utilities · **Age rating:** 4+
- **App Privacy:** Data Not Collected
- **Privacy policy URL / Support URL / Terms of Use:** see Section 18
- **Screenshot 1 caption:** "Your first 1 GB free. Everything on your iPhone. You decide what goes."
- **Pricing and Availability:** turn **off** "iPhone and iPad Apps on Apple Silicon Macs". Remove the accidental macOS platform if still present.
- **Review notes:** "CleanWise reads the photo library only to find screenshots, duplicates, similar or blurry photos and large videos for the user to review and delete. All analysis is on-device with Apple Vision; the app makes no network requests and collects no data. Nothing is deleted until the user confirms in the Review screen and the standard PhotoKit system prompt. Items go to Recently Deleted. The first 1 GB of cleanup is free; unlimited cleanup and the Blurry photos and Duplicates features require the CleanWise Pro auto-renewable subscription, and these features are labelled Pro in the app. Users keep generating new screenshots, duplicates and videos, so Pro provides ongoing value. The app works with Limited photo access."
- **Description:** include a short "Free vs Pro" section: Free — scan everything, review screenshots, similar photos and large videos, first 1 GB of cleanup. Pro ($2.99/month or $9.99/year) — unlimited cleanup, blurry photos, duplicates.

### Metrics (no SDKs)
App Store Connect Analytics (impressions, conversion, downloads, retention, subscriptions), Xcode Organizer (crashes), ratings/reviews.

---

## 15. Testing

**Unit tests (XCTest/Swift Testing, fakes for PhotoKit/StoreKit):**
- `MarkStore`: every action + undo, bulk undo, persistence.
- Time bucketing & grouping: gaps, 50-photo windows, anchor rule.
- `SizeEstimator`: known inputs → expected outputs.
- Blurry: a fixed set of sharp and blurred test images classified correctly at the chosen threshold.
- Duplicates: identical copies grouped; near-identical shots **not** grouped; last copy never offered for deletion.
- Totals: an asset in several categories is counted once.
- Home copy: "None yet" at 0 marked; "N videos" wording under 100 videos.
- Pro gating: free user sees Blurry/Duplicates counts and Pro pills but cannot mark; Pro user can; lapse hides those marks from the Review tray.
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

**Already built beyond the original plan:** Blurry photos and Duplicates categories (with Home cards). Before submission, bring them in line with 5.3, 5.16, 5.17, Section 7 and Section 11, and fix the paywall labels (5.13).

---

## 17. Later (do not build now — keep hooks)

Suggested order for the first updates after launch (Indira to confirm before building any of them):

1. **Smart screenshot sorting** — on-device text recognition (Vision) groups screenshots into one-time codes, expired boarding passes/tickets, delivery and order confirmations, maps, receipts, chats; suggests the obvious ones to delete and suggests **Keep** for receipts and tickets.
2. **Recently Deleted safety reminder** — local notification ~5 days before deleted items are permanently removed ("23 items you deleted will be gone for good on Dec 12"). Free for everyone.
3. **Monthly "new clutter" check** — opt-in local notification summarising new screenshots/videos since the last cleanup. No server.
4. **HEVC/1080p video compression** with date, location and favorite preserved; says "not worth compressing" when savings are small (extend `DeletionService` with "replace original").
5. **"I need X GB" goal mode** — builds the shortest route to a space target, biggest wins first.
6. **"Set up for a parent" mode** — extra-large text, fewer choices, guided Recently Deleted, shareable summary.
7. Quick wins: Live Photo → still photo; **screen recordings** and **short accidental clips** (< 3 s) as categories; similar videos.
8. Also later: best-shot auto-pick, iPhone-vs-iCloud split counter, Appearance picker (System / Light / Dark / Blue — tokens already in `Theme.swift`), Siri/Shortcuts and widget, background scans, cleanup history.

---

## 18. Open items — confirm with Indira before release

1. **Privacy policy URL, Terms of Use URL (or use Apple's standard EULA), support email/URL.**
2. **Final app icon artwork.**
3. **`SimilarityConfig.maxDistance`** — calibrated value from the labeled pair set.
4. **Size estimate factors** — calibrated rates for videos and photos.
5. **Free allowance on subscription lapse** — spec assumes no reset (users keep whatever was left). Confirm.
6. **Paid Applications agreement** completed in App Store Connect (needed for subscription testing).
7. ~~Are Blurry photos and Duplicates free or Pro-only?~~ **Resolved (rev 3): Pro-only**, with counts visible to everyone and a Pro pill. Still to confirm: when a free user taps one of these cards, should it show a read-only preview with an Unlock Pro banner (recommended, 5.16 gating) or go straight to the Paywall (keep whatever the current build does until confirmed)?
8. **Product IDs.** App Store Connect reported "The Product ID you entered is already used…". Confirm the final IDs (existing `com.indira.cleanwise.pro.monthly` / `.yearly`, or replacements such as `.pro.month1` / `.pro.year1`) and keep them in one constants file plus the StoreKit configuration file.
9. **Blur threshold** — calibrated value from a set of sharp vs blurry test photos.

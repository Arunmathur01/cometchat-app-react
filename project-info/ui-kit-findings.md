# UI Kit Builder QA (Steps 4–5)

## Step 4 – React implementation
- Used the generated `COMETCHAT_CONSTANTS` in `src/index.tsx` (`APP_ID 1672187817dd7dbe8`, region `in`, auth key `80224...`) so `UIKitSettingsBuilder` could initialize CometChat before React renders ```42:51:src/index.tsx
  CometChatUIKit.init(uiKitSettings)?.then((response) => {
    setupLocalization();
    const root = ReactDOM.createRoot(
      document.getElementById("root") as HTMLElement
    );
    root.render(
      <CometChatProvider>
        <App />
      </CometChatProvider>
    );
  });
```
- Installed the required packages with `npm install` and started the CRA dev server via `npm start`, confirming the login screen that fetches sample users from `https://assets.cometchat.io/...` before falling back to bundled seed data ```32:52:src/CometChat/components/CometChatLogin/CometChatLogin.tsx
  async function fetchDefaultUsers() {
    try {
      const response = await fetch('https://assets.cometchat.io/sampleapp/v2/sampledata.json');
      const data: UserJson = await response.json();
      setDefaultUsers(data.users);
    } catch (error) {
      setDefaultUsers(sampleUsers.users as any);
      console.error('fetching default users failed, using fallback data', error);
    }
  }

  async function login(uid: string) {
    setSelectedUid(uid);
    try {
      CometChatUIKit.login(uid)?.then((loggedInUser) => {
        console.log('Login successful, loggedInUser:', loggedInUser);
      });
    } catch (error) {
      console.error('login failed', error);
    }
  }
```
- CLI emitted several deprecated dependency notices (Babel proposal plugins, `rollup-plugin-terser`, etc.) and `npm audit` lists 6 moderate vulnerabilities. No blocking runtime issues, but the warnings should be triaged upstream.

## Step 5 – Findings by area

### Dashboard
- **Expected vs actual:** Builder exports `CometChatSettings` with most chat features already `true`, yet the README still asks us to manually enable 11+ toggles inside the dashboard (`Chat > Features`). Because the generated JSON already assumes those capabilities (`mentions`, `reactions`, `polls`, etc.), the dashboard state must match or runtime buttons silently disappear even though they are enabled in the code.
- **Friction points:** There is no deep link or inline guidance in the dashboard to reach the exact feature list the README mentions. New users must search multiple menus (Chat > Settings vs Chat > Features) to match the required toggles, and the “Include Group Actions” switch that controls `showGroupActionMessages` lives under a different subsection (`Chat > Settings`) than the others.
- **Bugs / errors:** When `Include Group Actions` is disabled in the dashboard, the SDK still emits group action messages and the React sample simply hides them via the `showGroupActionMessages` prop (README section 190–205). The documentation implies the dashboard toggle completely prevents those events, so either the toggle description or SDK behavior is misleading.
- **Suggestions:** Provide a “Sync builder settings to dashboard” banner after download plus direct links for each feature that must be toggled. Also surface the `Include Group Actions` dependency in the dashboard next to the builder preview so users understand why action messages might disappear.

### UI Kit Builder (configuration + download)
- **Expected vs actual:** The exported `CometChatSettings` nests typography under `style.typography.font/size`, but the `COMETCHAT_SETTINGS.md` interface description still documents `style.font` and `style.size` as direct properties. Consumers following the interface guide will not find `typography`, causing unnecessary edits. ```74:98:src/CometChat/CometChatSettings.ts
  "style": {
    "theme": "dark",
    "color": {
      "brandColor": "#6852D6",
      "primaryTextLight": "#141414",
      "primaryTextDark": "#FFFFFF",
      "secondaryTextLight": "#727272",
      "secondaryTextDark": "#989898"
    },
    "typography": {
      "font": "roboto",
      "size": "default"
    }
  }
```
- **Friction points:** The builder always exports an exhaustive JSON blob (every feature, even defaults). When importing into an existing project, reviewing the 170+ lines to see what actually changed becomes tedious. A diff-friendly export (only deltas from defaults) would make iterative tweaks easier.
- **Bugs / errors:** `layout.tabs` defaults to `["chats","calls","users","groups"]`, but if the builder omits “calls” the sample app still renders the Calls tab because `layoutFeatures.tabs[0]` seeds the state before validation (`CometChatHome` around lines 83–120). Missing validation can leave the UI stuck on an empty tab if builders create unconventional combinations.
- **Suggestions:** Update the builder export modal to 1) highlight non-default values, 2) clearly document that `layout.tabs[0]` becomes the default active tab, and 3) regenerate the TypeScript interface snippet so `style.typography` matches reality.

### Documentation (dashboard & integration guides)
- **Expected vs actual:** README correctly shows how to bootstrap CRA/Vite, but it assumes `CometChat` path aliases (`import App from "App"; import { setupLocalization } from "CometChat/utils/utils";`). Projects without `baseUrl` or `paths` configured will fail to compile, yet the doc only reminds users about `jsx` and `resolveJsonModule`. There is no mention of configuring module resolution.
- **Friction points:** The dependency installation step hardcodes `@cometchat/chat-uikit-react@6.3.4`. The generated app’s `package.json` already contains that version and `@cometchat/calls-sdk-javascript@4.2.1`. If a newer builder release bumps versions, the README instantly becomes stale. Linking to “use the versions listed in the generated package.json” would prevent mismatch.
- **Missing / unclear steps:** The documentation references enabling dashboard features but does not explain how to create or log in with test users. The React login screen relies on sample users, but production teams must know they need to create real users in the dashboard or via REST APIs.
- **Suggestions:** Add a short “Module resolution” snippet (tsconfig `baseUrl: "."`, `paths`) plus a “Test users” section near README Step 4. Instead of pinning package versions in prose, refer readers to `package.json` or a single source of truth inside the builder UI.

### Actual UI Kit implementation (this repo)
- **Expected vs actual:** After calling `CometChatUIKit.login`, the UI does not show loading or error states—feedback only appears in the dev console ```46:51:src/CometChat/components/CometChatLogin/CometChatLogin.tsx
      CometChatUIKit.login(uid)?.then((loggedInUser) => {
        console.log('Login successful, loggedInUser:', loggedInUser);
      });
```
  Users expect inline success/failure messaging especially when entering a custom UID.
- **Friction points:** Network failures while downloading sample users silently fall back to bundled data and only log to console. An inline banner (“Unable to load latest sample users, using offline list”) would make the behavior clear.
- **Bugs / errors:** `App.tsx` listens for CometChat login events but never removes the listener created in `useEffect(() => CometChat.addLoginListener(...))`; the cleanup function only removes `runnable-sample-app` via `CometChat.removeLoginListener`, yet the SDK call is `CometChat.addLoginListener("runnable-sample-app", new CometChat.LoginListener(...))` so cleanup is correct. However, the second `useEffect` sets state with `getLoggedInUser` outside the login promise, which can briefly render `CometChatHome` without a `loggedInUser`. Adding a null guard or awaiting the login would tighten UX.
- **Suggestions:** Add local component state for `isLoggingIn` / `loginError`, surface toast notifications (the project already ships `CometChatToast`), and consider prefetching `CometChatSettings.layout.tabs` to avoid rendering a tab that later disappears after context updates.

---
**Next steps:** Decide whether to 1) align dashboard feature defaults with the builder export, 2) refresh the integration guide (“Module resolution” + “test users”), and 3) improve login feedback inside `CometChatLogin`.


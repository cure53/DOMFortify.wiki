# Installation and Usage

## Install

From a CDN, loaded first thing in `<head>`, with both the sanitizer and DOMFortify pinned by SRI:

```html
<script src="https://cdn.jsdelivr.net/npm/dompurify@3.4.15/dist/purify.min.js"
        integrity="sha384-uUMu9JDY09vBzRf9SPcK2VgUj+W/70J6Soc+Dded5P474ElQ63iv9j5N3DE7Kp3N"
        crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/domfortify@1.0.2/dist/fortify.min.js"
        integrity="sha384-wEBrj+RorDnP/YsN4VSS6ejd9quRnAgD1YbhtpIku7kNAgtpDDJ4V5pWYt70Uq49"
        crossorigin="anonymous"></script>
```

The hashes above are for the exact versions in the URLs (`openssl dgst -sha384 -binary file | openssl base64 -A`). Pin a version you have vetted and regenerate the SRI when you change it; the README always carries the hashes for the newest published pair.

From npm:

```
npm install domfortify
```

```js
import { init, status } from 'domfortify'; // a default export with { init, status } exists too
import DOMPurify from 'dompurify';

init({ SANITIZER: DOMPurify }); // run this as early as possible
status()?.protected;
```

CommonJS is the same shape (`const { init } = require('domfortify')`). If you want the self-installing behavior inside a bundle, import the side-effecting build instead; it attaches `window.DOMFortify` and calls `init()` with `window.DOMFortifyConfig` on import:

```js
import 'domfortify/fortify.js';
```

The npm package ships three builds plus types: `dist/fortify.es.mjs` (ESM), `dist/fortify.cjs.js` (CJS), and `dist/fortify.min.js` (a self-installing IIFE for a plain `<script>`; `dist/fortify.js` is the unminified twin). The module builds do not auto-install. In a bundle there is no `window.DOMPurify`, so pass `SANITIZER` explicitly, and make sure `init()` is the very first thing your entry module runs: a bundler will not place your code first, and the `default` policy is winner-takes-all. When load order is hard to guarantee, the inline CDN `<script>` is the one path that reliably wins the slot.

`init()` is one-shot. The first call installs and returns a frozen status; every later call returns that same snapshot without re-reading the config. `status()` returns `null` until `init()` has run.

## Turn enforcement on

Trusted Types only routes sinks through a policy when enforcement is on. You do not strictly have to set an external CSP yourself, but you do need enforcement from somewhere. In order of robustness:

1. A response header (sturdiest):

   ```
   Content-Security-Policy: require-trusted-types-for 'script'; trusted-types default dompurify;
   ```

2. A `<meta>` tag placed in the HTML at parse time:

   ```html
   <meta http-equiv="Content-Security-Policy"
         content="require-trusted-types-for 'script'; trusted-types default dompurify">
   ```

3. Let DOMFortify inject that `<meta>` for you, with one flag:

   ```js
   window.DOMFortifyConfig = { INJECT_META: true };
   ```

   This is best-effort: it only takes when DOMFortify runs during the initial parse (inline, first thing in `<head>`), because a `<meta>` CSP is honored only when the parser inserts it. DOMFortify uses `document.write` for that while `readyState` is `loading`; after the parse it still appends a `<meta>` node (harmless) but reports `metaInjected: false`. A header or a hand-placed `<meta>` is still preferable. Confirm it took with `status().enforcementActive`.

### Which policy names go in the directive

The directive has to name every Trusted Types policy the page will create, or the browser blocks it. Two matter:

- `default`, which DOMFortify claims.
- `dompurify`, which DOMPurify creates internally for its own parsing when no `TRUSTED_TYPES_POLICY` is passed to it.

So the default directive is `require-trusted-types-for 'script'; trusted-types default dompurify;`. With a bare-function sanitizer (for example a native Sanitizer API adapter) there is no `dompurify` policy, so drop it: `trusted-types default;`. `INJECT_META` derives exactly that automatically; `META_DIRECTIVE` overrides the whole directive when your names differ. Do not add `'allow-duplicates'`, see [Risks and Footguns](Risks-and-Footguns).

## Configure

Set `window.DOMFortifyConfig` before the script runs, or pass the same object to `init()`.

| Option | What it does |
|---|---|
| `SANITIZER` | The sanitizer: an object with `.sanitize(str, cfg)`, or a plain `function(str, cfg)`. Defaults to `window.DOMPurify`. This is how you swap in the native Sanitizer API. |
| `SANITIZER_CONFIG` | Passed to the sanitizer as its second argument. |
| `ALLOW_SCRIPT` | `function(code) => string \| null`. Return a string to allow that exact code at a script sink, else it is refused. Refuses everything by default. |
| `ALLOW_SCRIPT_URL` | `function(url) => string \| null`. Same idea for script URLs. |
| `ON_VIOLATION` | `function(code, detail)`. Fires on every notable event. Your report-only on-ramp. |
| `EXCLUDE` | URL pattern(s) (substring or RegExp) where DOMFortify stays completely inactive. No policy, no meta. |
| `INCLUDE` | Allow-list complement of `EXCLUDE`: activate ONLY on matching URLs, inactive everywhere else. `EXCLUDE` wins when a URL matches both. |
| `URL_CONFIG` | Per-URL overrides; the first matching rule's keys override the base config. |
| `INJECT_META` | Opt-in, default off. Best-effort injection of the enabling CSP `<meta>`. See above. |
| `META_DIRECTIVE` | Override the full `trusted-types` directive used when `INJECT_META` is on (advanced). |

Config is read own-key only, so a polluted prototype cannot quietly loosen anything, and script openers only count if they are own functions. `SANITIZER` is accepted if it carries an own `sanitize` method on itself or on its own class prototype (the lookup stops before `Object.prototype`), or if it is a bare function; anything else counts as "no sanitizer" and the sinks fail closed. `SANITIZER_CONFIG` is shallow-copied with `__proto__`, `constructor` and `prototype` dropped, so RegExps and functions in a DOMPurify config survive intact.

For `URL_CONFIG`, only these keys can be overridden per rule: `SANITIZER`, `SANITIZER_CONFIG`, `ALLOW_SCRIPT`, `ALLOW_SCRIPT_URL`. `EXCLUDE`, `INCLUDE`, `INJECT_META`, `META_DIRECTIVE` and `ON_VIOLATION` are page-level only.

## Read the status

`init()` returns a frozen status object, and `status()` returns it again later. It is the source of truth for whether you are actually protected.

```js
const s = DOMFortify.status();
// { version, ttSupported, enforcementActive, defaultPolicyOwned,
//   sanitizerReady, excluded, metaInjected, protected, reason }
```

`protected` is true only when enforcement is on, DOMFortify owns the `default` policy, and the sanitizer passed its smoke test. `reason` is a human-readable explanation of the current state, which is especially useful when `protected` is false.

For monitoring, wire `ON_VIOLATION` to your telemetry and run report-only for a while before you depend on enforcement:

```js
DOMFortify.init({
  SANITIZER: DOMPurify,
  ON_VIOLATION: (code, detail) => sendToTelemetry(code, detail),
});
```

The reporter is observability only: it is wrapped so a throwing reporter can neither abort `init()` nor turn a fail-closed sink into an exception. The codes (`ViolationCode` in the types):

| Code | Fires |
|---|---|
| `excluded-by-url` | at init, URL matched `EXCLUDE` |
| `outside-include-scope` | at init, `INCLUDE` set and URL did not match |
| `tt-unsupported` | at init, no `trustedTypes` in this realm |
| `meta-injection-attempted` | at init, `INJECT_META` ran; `detail.written` tells you if it went through the parser |
| `sanitizer-smoketest-failed` | at init, the sanitizer threw or returned a non-string on the probe |
| `preexisting-default-policy` | at init, another `default` policy already exists |
| `default-policy-lost` | at init, `createPolicy('default')` threw |
| `default-policy-not-active` | at init, created but not active (`'allow-duplicates'`) |
| `enforcement-inactive` | at init, policy owned but enforcement is off |
| `failing-closed` | at init, enforcement on and policy owned but no working sanitizer, or an unexpected error inside `init()` |
| `sanitizer-unavailable` | per write, sink hit while the sanitizer is not ready; refused |
| `sanitize-threw` | per write, sanitizer threw; refused |
| `script-sink-refused` | per write, script sink refused (`detail.sample` = first 80 chars) |
| `script-sink-allowed` | per write, a hook minted a script value |
| `script-hook-threw` | per write, `ALLOW_SCRIPT` / `ALLOW_SCRIPT_URL` threw; refused |

The init-time verdict codes pass the frozen status object as `detail`; `meta-injection-attempted` and `sanitizer-smoketest-failed` carry their own detail.

See [How It Works](How-It-Works) for what happens to a write once enforcement is on, and [Risks and Footguns](Risks-and-Footguns) before you ship.

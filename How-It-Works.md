# How It Works

Trusted Types lets a page register one `default` policy that the browser consults before every dangerous sink. DOMFortify is that policy. Once enforcement is on, the browser will not let a raw string reach a sink like `innerHTML` until the `default` policy has turned it into a trusted value, so DOMFortify gets to sanitize every such write in one place, without the application code changing.

## What happens to a DOM write

<img alt="How a DOM write flows through DOMFortify" src="https://github.com/user-attachments/assets/63b26f9c-8659-40cf-b721-5d4c13ae4b53" />

The HTML sinks (`innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `Range.createContextualFragment`, `iframe.srcdoc`) all funnel into the policy's `createHTML`, which runs the string through your sanitizer and returns clean, trusted HTML. The script sinks (`eval`, `new Function`, string `setTimeout`/`setInterval`, `script.text`, `script.src`, Worker URLs, and `setAttribute('onclick', ...)`, which the browser treats as a TrustedScript sink) funnel into `createScript` and `createScriptURL`, which refuse by default. Code has no safe subset, so DOMFortify does not pretend to sanitize it; if your app legitimately needs a specific value through, you opt in with `ALLOW_SCRIPT` or `ALLOW_SCRIPT_URL`.

Two things on that diagram are easy to miss and matter a lot:

- It fails closed. If the sanitizer is missing or throws, the HTML sink throws too. DOMFortify never hands the raw markup back on error. A broken sanitizer can break the page, which is the safe direction, so bundle the sanitizer and pin it with SRI.
- What Trusted Types cannot see stays open. Inline handlers and `javascript:` URLs that *arrive as markup* are stripped by the sanitizer, and handler attributes set via `setAttribute` are refused. The residue is what no policy is consulted for: assigning a function to a handler property (`el.onclick = fn`, which already presupposes script execution), assigning a `javascript:` URL straight to a property (`a.href = ...`), and `style`/CSS injection. Close those with a real CSP next to the Trusted Types one (`script-src` without `'unsafe-inline'`, `object-src 'none'`, `base-uri 'none'`). The boundary is pinned by the `sink-boundary` e2e suite.

## How DOMFortify takes over

<img alt="DOMFortify init lifecycle and the states it reports" src="https://github.com/user-attachments/assets/58e9c135-12e2-4388-9795-05661fec9246" />


`init()` runs a short, ordered sequence and then reports honestly where it landed:

1. If the URL matches `EXCLUDE`, or falls outside `INCLUDE` when that allow-list is set, DOMFortify stays completely inactive on that page (`excluded-by-url` / `outside-include-scope`). It does not install a passthrough, because a silent passthrough would be an XSS hole.
2. If there is no `trustedTypes` in the realm, it stays inert (`tt-unsupported`). On such an engine the page is no worse off than without DOMFortify, but it is no better protected either.
3. It resolves the effective config once (base config, with the first matching `URL_CONFIG` rule's own keys layered on top). If you asked for `INJECT_META`, the `<meta>` is written now, *before* the enforcement probe, so enforcement it switches on is seen in the next step.
4. It probes whether enforcement is on by writing to a scratch element's `innerHTML`: under enforcement with no `default` policy yet, that write throws. This has to happen before the policy is installed, or it would always read as off.
5. It resolves the sanitizer (your `SANITIZER`, else `window.DOMPurify`) and smoke-tests it once with `'<b>x</b>'`, so a broken sanitizer fails loudly here rather than silently on the first real write.
6. It claims the `default` policy. This is winner-takes-all: the first code to register `default` owns every sink. If something already owns it (`preexisting-default-policy`), or `createPolicy` throws (`default-policy-lost`), or the policy was created but is not the active one under `'allow-duplicates'` (`default-policy-not-active`), DOMFortify does not vouch for whatever is there.
7. With the policy owned: if enforcement is off, the slot is locked but sinks are not routed (`enforcement-inactive`); if the sanitizer is not ready, the HTML sinks will throw (`failing-closed`); otherwise `status().protected` is true.

Note the difference between steps 2 and 7: with Trusted Types present but enforcement off, DOMFortify still claims `default`. Nothing is routed, and `status().protected` is false, but the slot is now yours rather than the next script's, and the policy is ready the moment enforcement is delivered on a later load. Enforcement cannot be switched on after the parse from inside the page, so "later" means the next page load with a header or parse-time `<meta>`.

## The default policy is winner-takes-all

This is the single most important operational fact. Whoever registers the `default` policy first owns every DOM write for the rest of the page's life. So DOMFortify has to run first, inline in `<head>`, before anything an attacker could reach. If attacker-influenced code registers `default` before you, you are worse off than if DOMFortify were not there at all, and `'allow-duplicates'` in the directive quietly removes that lock, so do not use it. See [Risks and Footguns](Risks-and-Footguns).

## A note on reentrancy

When the sanitizer parses your input internally (for example DOMPurify building a throwaway document to inspect it), that inner parsing can re-enter the `default` policy. DOMFortify detects this synchronous reentry (a flag set only for the duration of one `sanitize()` call) and lets the inner string pass, because it is being parsed in an inert context, not inserted into the live page. This is the same pattern sanitizers use themselves, and it keeps DOMFortify from deadlocking against its own sanitizer. It is also why DOMPurify's own `dompurify` policy has to be named in the directive when DOMPurify is the sanitizer, see [Installation and Usage](Installation-and-Usage).

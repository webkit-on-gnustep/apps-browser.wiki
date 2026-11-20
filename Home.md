# nextbsd/apps-browser

Native GNUstep web browser for NextBSD. Uses `WKWebView` from nextbsd/WebKit.

## Status
Skeleton is in place (`BrowserWindowController` with URL bar and nav buttons). `WKWebView` is stubbed out pending nextbsd/WebKit's GNUstep port.

## Principles
- MIT licensed
- Written against the same `WKWebView` / `WKNavigationDelegate` API as macOS — no WPE, no GNOME
- Start minimal: address bar, back/forward/reload, single window; tabs and history come later

## Roadmap
See [[Roadmap]].

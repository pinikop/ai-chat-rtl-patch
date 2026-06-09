# AI Web Chat RTL Support — Browser Extension

A Chrome/Brave extension that adds automatic RTL (Hebrew/Arabic) support to the web interfaces of Claude, ChatGPT, and Gemini.

RTL detection logic by [@shraga100](https://github.com/shraga100/claude-desktop-rtl-patch), adapted and packaged as a Manifest V3 browser extension by [Pini Koplovitch](https://github.com/pinikop).

## Supported Sites

- [claude.ai](https://claude.ai)
- [chatgpt.com](https://chatgpt.com)
- [gemini.google.com](https://gemini.google.com)

## Install (unpacked)

1. Clone this repo
2. Go to `chrome://extensions` (or `brave://extensions`)
3. Enable **Developer mode**
4. Click **Load unpacked** → select the `extension/` folder
5. Open any supported site — RTL works immediately

## How It Works

A content script runs on each supported site and auto-detects Hebrew/Arabic text. It sets `dir="rtl"` on affected elements in real-time via MutationObserver and keeps code blocks LTR.

- **Detection:** first-strong character algorithm — the first Hebrew/Arabic or Latin letter in an element decides its direction. Leading noise (URLs, file paths, backtick spans) is stripped before detection.
- **Scope:** only semantic text elements (`p`, `li`, `h1`–`h6`, `blockquote`, `td`, `th`, etc.) are processed. Generic `div`/`span`/`button` elements are intentionally skipped to avoid touching UI chrome.
- **Input box:** live direction switching scoped to the chat composer only, not other inputs on the page.
- **Ownership:** the extension marks every element it modifies with `data-ai-rtl-owned` and only removes attributes/styles it set itself — page-authored `dir` attributes are never overwritten.

## Chrome Web Store

Not published yet. The extension is ready — submit via the [Chrome Developer Dashboard](https://chrome.google.com/webstore/devconsole) when desired.

## License

MIT — see [LICENSE](LICENSE).

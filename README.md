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

A content script runs on each supported site and auto-detects Hebrew/Arabic text using a first-strong character algorithm. It sets `dir="rtl"` on affected elements in real-time (via MutationObserver during streaming), and keeps code blocks LTR.

Detection is per-element for AI responses (each paragraph/list item is independent) and per-box for the chat input.

## Chrome Web Store

Not published yet. The extension is ready — submit via the [Chrome Developer Dashboard](https://chrome.google.com/webstore/devconsole) when desired.

## License

MIT — see [LICENSE](LICENSE).

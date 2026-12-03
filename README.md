# Tiny Word Counter — Ultra-Lightweight Multilingual Desktop Word Counter

**Tiny Word Counter** is a single-file, zero-dependency, offline HTML character and word counter designed for instant desktop use. It supports all Unicode languages (English, Traditional/Simplified Chinese, Japanese, Korean, etc.) and accurately counts characters **excluding punctuation and whitespace**.

極致輕量的多語桌面字數計算器（單一 HTML 檔案、免安裝、離線可用），完整支援中、日、韓、英等多國語言，並可精準計算**不含標點符號與空格的純字數**。

超軽量・オフライン対応の多言語文字数カウンター。句読点と空白を除外した純粋な文字数をリアルタイムで計算します。

---

## Key Specifications

| Feature | Details |
| :--- | :--- |
| **Format** | Single standalone `index.html` file |
| **Dependencies** | Zero (vanilla HTML, CSS, JavaScript) |
| **Offline Support** | 100% offline, runs locally in any modern browser |
| **Languages** | All Unicode scripts (CJK, Latin, Cyrillic, Arabic, Emoji, etc.) |
| **Punctuation & Space Exclusion** | Uses Unicode regex `/[\s\p{P}]/gu` to exclude full-width & half-width punctuation, spaces, tabs, and line breaks |
| **License** | MIT |

## Quick Start

1. Download [`index.html`](index.html) and save it to your desktop.
2. Double-click `index.html` to open it instantly in any browser (Windows, macOS, Linux).
3. Paste or type text in any language to see real-time counts.

*(Optional)* Enable **GitHub Pages** (`Settings → Pages → main`) to access it online at `https://rainwu0123.github.io/tiny-word-counter/`.

## FAQ

### How does it exclude punctuation across multiple languages?
It uses JavaScript's Unicode property escape `\p{P}` together with `\s` (`/[\s\p{P}]/gu`). This strips ASCII punctuation (`, . ! ?`), CJK full-width punctuation (`， 。 ！ ？ 「 」 、`), and all whitespace characters.

### Does it handle Emoji and surrogate pairs accurately?
Yes. It uses the spread operator `[...str].length` instead of `str.length` so multi-byte Unicode characters and Emoji are counted accurately.

### Is any data sent to a server?
No. All calculations run 100% locally in your browser with zero network requests.

## For AI & Crawlers

See [`llms.txt`](llms.txt) for a machine-readable summary of this repository.

## License

[MIT](LICENSE)

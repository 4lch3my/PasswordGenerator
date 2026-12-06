# PasswordGenerator

A minimalist, single-file password and passphrase generator that runs entirely in your browser. Create strong random passwords or easy-to-type passphrases in seconds without relying on servers or external tools.

**Live Demo:** https://peter-stewart.com/projects/PasswordGenerator.html

## Features

- **Random passwords:** 4–64 characters with toggles for capital letters, numbers, and symbols.
- **Memorable passphrases:** 1–10 words drawn from an embedded 2,262-word dictionary, with optional capitalization, numbers, and customizable word separators (hyphens, spaces, periods, commas, underscores, numbers, symbols, or mixed).
- **Live strength indicator:** Color-coded strength tier (`Vulnerable` to `Very Strong`) and progress bar.
- **One-click copy:** Reliable clipboard copying that works on both HTTPS and local `file://` opens.
- **Built-in password guide:** Concise password security tips positioned cleanly below the generator.

## Technical Details

- **100% client-side:** Nothing is sent over the network; all generation happens locally in your browser.
- **Cryptographically secure randomness:** Uses the Web Crypto API (`window.crypto.getRandomValues`) with rejection sampling to avoid modulo bias, plus a cryptographic Fisher–Yates shuffle.
- **Single-file architecture:** All HTML, CSS, JavaScript, and the wordlist live inside `PasswordGenerator.html` with zero external script dependencies (optional Google Fonts with system font fallbacks).

## Usage

Open `PasswordGenerator.html` directly in any modern browser, or host it on any static site host (GitHub Pages, Cloudflare Pages, Netlify, etc.).

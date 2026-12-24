# Confirmation Letter Helper (`confirmation-letter`)

[中文说明](README.md) · **English** · [Live Demo](https://lee2277-t.github.io/confirmation-letter/) · [Releases](https://github.com/Lee2277-t/confirmation-letter/releases/latest)

Offline single-page HTML tool to select counterparties from AR/AP balance tables and generate a structured **confirmation control sheet (`.xlsx`)** and printable **confirmation letters**.

Runs 100% locally in your browser with zero uploads and zero installation.

![Confirmation Letter Helper UI](docs/preview.png)

## 3-Step Demo

![Built-in sample demo](docs/demo.gif)

## What It Does

1. **Upload counterparty balance table**: Detects entity name and ending balance columns (header within the first 20 rows), carrying along account/code info when present. Built-in synthetic sample data is included for instant trials.
2. **Reproducible selection**: Supports threshold + random top-up (recommended) or pure threshold rules so sampling rationale is traceable into workpapers.
3. **Export**: Generates a downloadable Excel control sheet and printable letters.

> Helper tool for organizing confirmations only; it does not replace audit judgment or serve as audit evidence.

## Quick Start

Open **[online demo](https://lee2277-t.github.io/confirmation-letter/)**, or download the ZIP from [Releases](https://github.com/Lee2277-t/confirmation-letter/releases/latest) and double-click `index.html`.

## License

[MIT](LICENSE) © 2026 LeeConstantine

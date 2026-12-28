# ☀️ ARA 5883 · Guide · Sundials & Shadows

[![CI](https://github.com/allyxzs/ara5883/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5883/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5883/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5883/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5883/)

## About
A local-first, trilingual night sky agent for **Sundials & Shadows** in the **Guide** role. **Function:** Guide to gnomons and analemmas. Educational guidance, myths and facts, and FAQs.

- ☀️ Guide to gnomons and analemmas
- ☀️ Sundials & Shadows: start with the naked eye before any gear
- ☀️ Let your eyes adapt to the dark for 20 minutes
- ☀️ Check date, place, Moon phase and sky conditions first

## Screenshot
![ARA 5883 screenshot](docs/screenshot.png)

## Demo
![ARA 5883 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy, safety & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Sky safety: never look directly at the Sun; solar viewing only with a certified solar filter. Educational tool, not a substitute for official forecasts or observatory guidance.

## Development
Crystal is the primary language: the tested core lives in `src/ara5883.cr` with specs in `spec/ara5883_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```

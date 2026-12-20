# LinkShortenerRemastered

> A modular Discord bot for shortening links, built with Node.js.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Discord Bot](https://img.shields.io/badge/Discord-Bot-5865F2?logo=discord&logoColor=white)

## Overview

**LinkShortenerRemastered** is a Discord bot rewrite of a link shortener, organized around separate handlers for commands, events, and input validations.

<!-- TODO: Add 1–2 specifics on what changed in the "Remastered" version (e.g., slash commands, API provider, storage). -->

## Features

- **Discord-native link shortening** — shorten URLs directly inside Discord servers
- **Modular layout** — split across `commands/`, `events/`, and `validations/`
- **Validation guards** — checks URLs, arguments, or permissions before executing handlers
<!-- TODO: List specific features such as custom slugs, expiry, click stats, or ephemeral replies. -->

## Project Structure

```text
LinkShortenerRemastered/
├── commands/        # Discord slash/prefix command handlers
├── events/          # Discord client & lifecycle event listeners (e.g., ready, interactionCreate)
├── validations/     # URL, payload, and permission checks
├── main.js          # Bot entry point and Discord client setup
├── package.json     # Dependencies and npm scripts
├── .gitignore
└── LICENSE          # MIT License

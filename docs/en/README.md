<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# messages

**User-facing messages in many languages**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A catalog holds one text per message and language, and gives each reader the text in their own language. It follows each language's plural rules, including the six forms of Arabic.

## Features

- Named arguments inside messages
- Plural forms chosen by count
- Fallback from a regional language to its base, then to the default
- Text of the opposite direction is isolated, so Latin names do not disturb an Arabic sentence
- Accepts the system's language, a web request's language list, or a single language tag

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add messages
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `messages` | `رسائل` | The catalog and message lookup |

## Notes

- Build the catalog once when the program starts; reading it needs no changes to it.

## License

[MIT](../../LICENSE)

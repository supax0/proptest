<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# proptest

**Property-based testing**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Instead of listing cases by hand, state a property that must always hold. The package tries it on many generated inputs and, when it fails, reduces the failing input to a small one that is easy to understand.

## Features

- Generators for integers, booleans, floating-point numbers, bytes, ASCII text and vectors of integers
- Automatic reduction of failing inputs, with no code to write
- Every run can be repeated from its seed
- Either a result to inspect, or an assertion that stops the test

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add proptest
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `proptest.property` | `اختبار_الخصائص.خصائص` | Generators, the runner and results |

## Notes

- A property must depend only on the values it draws; one that reads files or the clock cannot be repeated.

## Dependencies

Installed automatically: [prng](https://github.com/supax0/prng)

## License

[MIT](../../LICENSE)

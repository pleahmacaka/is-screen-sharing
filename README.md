<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="is-screen-sharing" width="480">
  </picture>
</p>

Detect whether the screen is being shared or captured right now, so an app can hide private content before anyone else sees it.

## Installation

```sh
cargo add is-screen-sharing
```

## Usage

```rust
if is_screen_sharing::is_screen_sharing() {
    hide_private_content();
}
```

## How it works

On Windows, the screen counts as shared when any of these is true:

- An app holds an open Windows Graphics Capture session. Windows records each capture in the registry, and a capture without a stop time is still live. Stale entries from a crashed app are ignored, because only the process that started the capture counts.
- A share bar window is open, such as the "is sharing your screen" strip in Chrome, Edge, Zoom or Teams. Titles in English, Korean, Japanese and Chinese are recognized.
- `cpthost.exe`, the Zoom capture host, is running.

On other platforms, `is_screen_sharing` always returns `false`.

## License

[MIT](LICENSE)

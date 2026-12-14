<picture>
  <source media="(prefers-color-scheme: dark)" srcset="contour/dark.svg">
  <img alt="Knex — Tap controls for macOS" src="contour/light.svg" width="100%">
</picture>

# Knex

A knock on the Mac becomes an input. Knex detects physical taps and maps them to actions you choose in macOS.

## From tap to action

| Stage | What happens |
| --- | --- |
| Input | IOKit monitors low-level events. |
| Recognition | Knex detects a tap or knock in real time. |
| Action | The Mac runs the configured system action. |

## Interface

Knex uses Swift, SwiftUI and AppKit for its Mac interface.

This repository describes the project. It contains no installer or application source.

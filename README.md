# clipclean

A tiny background utility for Windows that automatically cleans up your clipboard whenever you hit `Ctrl+C`.

Built this because I got tired of broken line breaks when copying text from PDFs and messy tracking parameters when sharing links.

## What it does
- Strips common tracking queries (`utm_*`, `fbclid`, `gclid`, `igsh`, `si`) from copied URLs while keeping functional parameters intact.
- Joins broken lines and collapses extra spaces from copied PDF paragraphs.
- Runs silently in the background (~3 MB RAM) and registers itself to Windows startup.

## Usage
1. Download `clipclean.exe` from the [Releases](../../releases) page.
2. Move it to a permanent folder (e.g., `C:\Tools` or `Documents`) so startup doesn't break.
3. Double-click to run. If Windows SmartScreen pops up, click **More info** -> **Run anyway**.

To stop it, open Task Manager (`Ctrl+Shift+Esc`) and end the `clipclean.exe` process.

## Build from source

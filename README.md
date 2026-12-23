# Jendela docs: a Tulis demo

This repo shows [Tulis](https://github.com/tulis-app/tulis) checking new docs pages against a team's house style.

Jendela (Malay for "window") is a file sharing service for teams. Jendela and its docs are made up. The docs use these Malay names:

- **Ruang:** a team's space
- **Laci:** a shared folder
- **Arkib:** where deleted files wait

## How it works

1. The pages in the `docs` folder on the `main` branch set the house style.
2. Someone opens a pull request that adds or changes a docs page.
3. Tulis reads the docs on `main`, then checks the pages in the pull request against them.
4. Where a page does something differently, Tulis leaves a note beside the line.

## Where to see the notes

Open the pull request and select the **Files changed** tab. Each note says what the house style is.

Notes are suggestions. They never block a pull request.

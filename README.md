# Selfboard

Selfboard is an independent, open-source strength-training app. It aims to make powerlifting analytics, training management and competition prep available to athletes and coaches.

It sits between spreadsheet programming and expensive commercial coaching platforms. It's built around problems that come up in real training, especially for lifters who train on their own or compete without a coach or handler.

The project is at an early stage. The long-term goal is a community-driven tool that athletes, coaches and developers can use, customise and improve without subscription fees or a closed ecosystem.

## What it does today

- **Today view.** Shows the day's session from your program, with sets, RPE targets, warm-ups and a rest timer.
- **RPE-based loads.** Works out working weights from RPE and recent performance.
- **Check-in and log.** Records sets, notes and supplements per session.
- **Board.** Gives a block-by-block view of progress and PRs.
- **Meet day.** Covers warm-up timing and attempt selection, with next-attempt suggestions based on the last attempt's RPE.
- **Device-local logging.** Logged sets are saved in the browser (`localStorage`) and need no account or server.

## How it reads your program

Program blocks are spreadsheets (`.xlsx` or Google Sheets) in Google Drive whose titles contain `Block` and a number, for example `Block 7 Peaking`. The page finds them in Drive, downloads them and parses them in the browser. Nothing is written back.

Drive access currently goes through the Claude artifact runtime, so **Drive sync only works when the page runs as a Claude artifact** with Google Drive connected. Opened anywhere else, the app still loads and logs locally, but it can't read your blocks.

## Running it

It's a single self-contained `index.html` with no build step and no dependencies.

- **Full:** publish `index.html` as a Claude artifact with Google Drive connected.
- **Local:** open `index.html` in a browser. The UI and local logging work, but Drive sync stays off.

## Roadmap

- Import blocks from a local `.xlsx`/`.csv` file, so the app works fully outside Claude.
- A documented block-sheet format that other coaches can use.
- Offline install as a PWA.
- Export and backup of logged sessions.

## Contributing

Issues and pull requests are welcome, especially from lifters and coaches with workflows the app doesn't cover yet.

## License

MIT. See [LICENSE](LICENSE).

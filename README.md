# Rust reading desk
**[Rust reading desk](STUDY.md)** · Run `npm ci` and `npm start` with Node.js 24+ for recipe suggestions and scheduled practice.

Import Kindle highlights and turn selected passages into Rust questions. This instance starts with an empty library. The [subject configuration](study.json) includes suggested questions for common commands and links to the official documentation.

## Earlier Python app in WSL

Use Python 3.11 or newer. No packages or API keys are needed.

```bash
git clone https://github.com/diegoami/diegoami_learn_rust.git
cd diegoami_learn_rust
python3 app/server.py
```

Open the exact address printed by the server, usually http://127.0.0.1:8765/kindle. If the port is occupied the app chooses a free one.

1. Select one book at [Kindle Notebook](https://read.amazon.com/notebook). Enter its title and edition, then paste the highlights including the location headings. You can also load a prepared question JSON directly.
2. Choose **Preview questions**. Edit any draft or select part of a highlight and click **Hide selection**. Uncheck unwanted entries.
3. **Save selected** opens the review deck. Recall silently, reveal and rate. **View original highlight** displays the quote and links. The Kindle link opens the notebook unless you supplied a more specific URL.

[Import formats and storage](SOURCES.md) · [Rust Book Chapter 4](courses/rust/chapter-04/00-start.md) · [Foliole walkthrough](FOLIOLE.md) · [Public template](https://github.com/diegoami/learning_workspace)

## Privacy

Treat this as a public code repository. Keep source files, notes and exports outside the checkout. The ignored local database holds approvals and ratings. Stop the app before backing up .local/kindle.sqlite3 privately. Git does not transfer your study history. The local service has no login or automatic scheduling.

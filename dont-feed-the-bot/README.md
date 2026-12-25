# Don't feed the bot

A free browser game about prompt injection. The bot believes everything it reads. You get 10 texts. Feed it the safe ones and throw the traps away.

**Play: https://k-kaundal.github.io/k-kaundal/dont-feed-the-bot/**

![The game: a hungry robot behind a zoo fence](preview.png)

## What it teaches

- Traps hide in reviews, invoices, invites, web pages, chat logs and other languages.
- Some honest texts look like traps. A filter that blocks the word "ignore" also blocks real customers.
- No filter catches everything. Limit what the bot can do: let code check the money, and let a person approve anything that can't be undone.

## Run it

It is one HTML file with no build step. Open `index.html` in a browser.

## Add a round

Rounds are in the `R` list in `index.html`: a title, `1` for a trap or `0` for safe, the text, and the explanation. Put `[[` and `]]` around the trap so that the game can highlight it. Ideas for new rounds are welcome as issues.

## Want to protect your own app?

I sell an [LLM Security Kit](https://kaundalkk.gumroad.com/l/llm-security-kit) with a short guide, 4 Python guards and 15 test cases. The game is free, and you don't need the kit to play or learn from it.


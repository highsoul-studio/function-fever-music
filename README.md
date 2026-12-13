![Function Fever: free music your AI can find, cut and credit](assets/banner.jpg)

# Function Fever music for AI assistants

Function Fever makes original instrumental music (electronic, orchestral, lo-fi and more). Creators can use it for free, monetized videos included, as long as each post credits the track.

This repository is a Claude Code plugin marketplace. The plugin connects your assistant to the Function Fever MCP server and adds a skill for finding a track, downloading the MP3, cutting it on bar lines and writing the credit line.

## Install

The easiest way: copy this prompt (the copy button is at the top right of the box) and paste it into Claude Code, the Claude app, Cursor or any AI assistant. It is the same prompt as the "Copy install prompt" button on the website.

```text
Install the Function Fever free music plugin for me.

Plugin: https://github.com/highsoul-studio/function-fever-music

If you are Claude Code, run these two commands, then tell me to restart Claude Code:
claude plugin marketplace add highsoul-studio/function-fever-music
claude plugin install function-fever-music@function-fever

If you are another AI assistant, add this remote MCP server (Streamable HTTP, no key needed): https://ff-api.kyeonghoautomation.com/mcp
If you cannot add it yourself, tell me the exact steps for this app.
```

Or install it yourself. In Claude Code:

```
/plugin marketplace add highsoul-studio/function-fever-music
/plugin install function-fever-music@function-fever
```

From a terminal:

```bash
claude plugin marketplace add highsoul-studio/function-fever-music
claude plugin install function-fever-music@function-fever
```

Restart Claude Code after installing.

Other assistants (Claude app, Cursor and others that support remote MCP) can add the server directly:

```
https://ff-api.kyeonghoautomation.com/mcp
```

## Use it

![How it works: ask, find, cut on bar lines, credit. A real run that picked NORMAL VECTOR for a gaming montage.](assets/how-it-works.jpg)

Ask in plain words, for example:

- "Find calm music for a 30 second travel vlog and cut it to length."
- "I need dark, tense music for a horror game trailer. Give me three options."

The assistant searches the catalog, downloads the MP3 from Cloudflare storage, cuts and fades it on your computer, and gives you the credit block.

## Terms

- Put the credit block in the caption or description of every post. The assistant gives it to you in your language, the same block the website copies:

  ```text
  ────────────────────
  Track title: <title>
  Artist: FUNCTION FEVER
  Source: https://www.youtube.com/watch?v=<id>
  FUNCTION FEVER website: https://functionfever.highsoulstudio.com
  ────────────────────
  ```

  The credit is the condition of the free license.
- Do not sell or redistribute the tracks themselves, claim them as your own, or register them with Content ID or any similar rights system.
- Do not use the music to train or fine-tune AI models.
- Use a few tracks per project. Do not bundle most of the catalog into one work.

Full terms: https://functionfever.highsoulstudio.com/#/guide

## Star the repo

[![Saved you an edit? Star the repo.](assets/star.jpg)](https://github.com/highsoul-studio/function-fever-music)

If the plugin saved you an edit, a star on this repo helps other creators find it.

## Support the music

[![Enjoying the music? Buy us a coffee.](assets/kofi.jpg)](https://ko-fi.com/highsoulstudio)

Every track stays free. If you want to help new ones get made, you can support FUNCTION FEVER on Ko-fi: https://ko-fi.com/highsoulstudio

## License

The plugin files in this repository are MIT licensed. The music is not; it is covered by the Function Fever terms above.

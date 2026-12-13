# Function Fever music for AI assistants

Function Fever makes original instrumental music (electronic, orchestral, lo-fi and more). Creators can use it for free, monetized videos included, as long as each post credits the track.

This repository is a Claude Code plugin marketplace. The plugin connects your assistant to the Function Fever MCP server and adds a skill for finding a track, downloading the MP3, cutting it on bar lines and writing the credit line.

## Install

In Claude Code:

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

## License

The plugin files in this repository are MIT licensed. The music is not; it is covered by the Function Fever terms above.

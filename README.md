# DEKO360 for Claude

Build 360° virtual tours by asking. Claude uploads your 360° photos, names the rooms, links them together, and publishes the tour on [DEKO360](https://deko360.com) when you say so.

You need a DEKO360 account. A free one works.

## Install

**Claude Code**

```
claude plugin marketplace add deko360official/deko360-claude-plugin
claude plugin install deko360@deko360
```

Start Claude, type `/mcp`, choose **deko360** and sign in. DEKO360 asks which workspace Claude may use.

**Claude on the web, desktop or phone:** add a custom connector with this address, then sign in:

```
https://deko360.com/api/mcp
```

**Other AI tools** that support remote MCP servers with sign-in can use the same address. In tools set up with a JSON file, that is usually:

```json
{ "mcpServers": { "deko360": { "url": "https://deko360.com/api/mcp" } } }
```

A connector on its own has all the DEKO360 tools. The plugin adds four skills that tell Claude how to use them well.

## Try

- "Make a virtual tour from the 360° photos in this folder. It's a two-bedroom apartment."
- "Upload this 360° photo and give me a link I can send to a client."
- "Make my living room VR image life-size in the headset."
- "Which of my tours are public? Put a password on the beach house one."
- "Link the kitchen and the dining room in my apartment tour."

## What each plan can do

| | Free, Individual | Creator, Agency |
|---|---|---|
| See your tours, VR images and albums | Yes | Yes |
| Create tours, upload 360° photos, rename, publish | Yes | Yes |
| Make VR images life-size in a headset | Yes | Yes |
| Floors, rooms and links between scenes | In the DEKO360 editor | Yes |
| Floor plan, viewer settings, branding | In the DEKO360 editor | Yes |
| Albums, passwords, private links, export, delete | On the DEKO360 website | Yes |

Your plan's limits apply as usual, and some features on the website need a paid plan.

## What Claude can see and change

Only the workspace you choose when signing in (or all of yours, if you pick that), with your own role in it. New items start as drafts. Claude asks before publishing, and deleting needs a second confirmation. To disconnect, go to DEKO360 → Settings → AI Assistants.

The plugin itself is only instructions and the address above. It runs no code on your computer.

[Privacy policy](https://deko360.com/privacy) · [Terms](https://deko360.com/terms) · support@deko360.com

Licensed under [Apache 2.0](LICENSE). The DEKO360 name, logo and icon are not part of the licence.

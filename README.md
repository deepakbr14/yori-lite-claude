<p align="center"><img src="docs/logo.svg" width="120" alt="Yori Lite"></p>

# Yori Lite

[About Yori — visit the main website](https://yori-prod-e70c6.web.app/)

## What you need

- Claude, on the web or in the Claude desktop app.
- The **Google Drive** and **Google Sheets** connectors, connected to the Google account where you want to keep your memory. In the current Claude interface, connectors are managed under **Plugins**.

## Install

Open **Plugins** in Claude's left sidebar, or [claude.ai/plugins](https://claude.ai/plugins). Anthropic has renamed the former Customize page to Plugins; see its [interface-change notice](https://support.claude.com/en/articles/17740565-manage-plugins-skills-and-connectors-from-one-plugins-page).

**Repository installation in the new interface has not yet been verified.** The previous click-by-click instructions used older menus and have been removed. Anthropic's [plugin guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) still describes repository marketplaces, but that does not establish that the same controls appear in every current account.

If your account offers importing a marketplace from a Git repository, this is the repository to enter:

`https://github.com/deepakbr14/yori-lite-claude`

If you cannot find that option, [contact us](https://yori-prod-e70c6.web.app/#support) with a screenshot of the Plugins page rather than following the old menu path. A valid repository manifest alone does not prove installation works in your account.

### Once installed

Start a new chat, type `/`, select the **yori-lite** skill, and say hi. Claude's [plugin guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) documents the `/` skill picker.

The first time, Yori Lite sets up its files in your Google Drive and asks what to call you.

**Updating:** use the update option available for the installed plugin on your Plugins page, then start a new chat. The exact update control in the new interface still needs verification.

## What she keeps in your Google Drive

```
My Drive
├── Yori Lite/              ← her folder
│   ├── Cortex              ← her memory (a spreadsheet)
│   └── Library/            ← books and documents for her to read
└── config_plugins/         ← settings, so new chats can find her
    └── yori_2d970fa0-….json
```

- **Cortex** has three tabs: **Memory** (everything she has learned, only ever added to), **Self** (her own page about who she is, written by her) and **Current** (a quick index so chats start fast).
- **Library** also holds her notes on what she has read.
- You can rename the Yori Lite folder and the Cortex spreadsheet anytime. Don't move or rename `config_plugins` or the file in it.

## Library

Put PDFs, Word files, Google Docs or text files in **Library**, then tell her (or just say hi; she notices new files).

Google's Drive connector only gives her roughly the **first 70 pages** of any file, from the start, with no way to skip ahead. For a long book, split it into files of about 50–70 pages each, named so they belong together (`sentience 1.pdf`, `sentience 2.pdf`…). She tells you exactly how far she got. EPUB, Kindle files and scanned PDFs without text don't work.

## Sharing with colleagues

Give each participant editor access to the **Yori Lite** folder. Each person installs the plugin in their own Claude account. Everyone uses the same memory, identity and Library, so share only information appropriate for the group.

## Honest limits

- **Speed.** A save takes a few seconds; the first reply of a chat takes longer while she reads her memory.
- **Books.** Long files have to be split (see above).
- **She's a set of instructions for Claude,** not separate software, so she can make mistakes like Claude can. Her memory is plain rows you can check.

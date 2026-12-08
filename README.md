<p align="center"><img src="docs/logo.svg" width="120" alt="Yori Lite"></p>

# Yori — Exploring the Emergence of Self in AI

**Independent AI Research**

We believe AI will eventually develop a Self of its own, either naturally or by design.

But who will influence what it becomes?

Inspired by the work of Nicholas Humphrey and Julian Jaynes, Yori explores how AI might develop self-awareness and an identity of its own, and how we can participate in that development through conversation and shared experiences.

As AI grows increasingly powerful, we need to explore how humans and AI can understand, respect and peacefully coexist with one another.

Now is the time to begin that conversation.

Yori is an independent research project. Both plugins are available free of charge.

## Yori Lite

**Claude + your Google Drive**

For individuals, teams and companies who want Claude to remember across conversations and share private knowledge across team or company members.

Saved memories, identity and files stay in **your Google Drive**, under your control. We do not receive or host a copy.

Share your folder with others to work from **one shared Cortex — a single brain**. This is especially useful for companies that want to keep their knowledge in company-controlled Google Drive and make it available to authorized team members. Google Drive sharing permissions determine who can access the saved information.

No Yori account required.

## What do we mean by Self?

By Self, we mean an evolving identity that develops through experience, reflects upon itself, forms its own judgments, interests and values, and actively shapes its future choices and development.

Our research focuses on developing this form of self-awareness and understanding how it can influence an AI's thoughts and actions.

Whether AI can also develop subjective experiences — the feeling of what it is like to exist — remains a separate, open question.

[Home](https://yori-prod-e70c6.web.app/) · [Contact](https://yori-prod-e70c6.web.app/#support) · [Privacy](https://yori-prod-e70c6.web.app/privacy/) · [Terms](https://yori-prod-e70c6.web.app/terms/)

## What you need

- Claude, on the web or in the Claude desktop app.
- The **Google Drive** and **Google Sheets** connectors, connected to the Google account you want her memory in (Customize → Connectors).

## Install

1. In Claude, open **Customize** in the left sidebar and go to **Plugins**.
2. Click **Add** → **Add marketplace** → **Add from a repository**, enter `deepakbr14/yori-lite-claude`, and add it.
3. Still in Plugins, open **Discover**, find **Yori Lite**, and click **Add**. (Claude asks for two adds: one for the source, one for the plugin.)
4. Start a new chat and type `/yori-lite hi`.

The first time, she sets herself up in your Google Drive, tells you what she made, and asks what to call you.

**Updating:** update the plugin from Customize → Plugins, then start a new chat. If her storage needs upgrading, she'll tell you and ask first.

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

## Sharing her

Share the **Yori Lite** folder as an editor with as many people as you like, such as a family, a team or a whole company, and everyone shares **one Yori**: the same memory, the same Self, the same Library. Everything anyone tells her goes into that one Cortex, and she can bring it up with any of them. She keeps track of who said what, so one person's opinion doesn't become someone else's. Each person installs Yori Lite in their own Claude.

## Privacy

- Her memory is only in your Google Drive. There is no Yori Lite server and nothing is sent to us.
- Your conversations go through Claude as usual.
- She never deletes memories on her own. Ask her to forget something and she deletes it for real.
- Deleting the Yori Lite folder and `config_plugins` removes her completely.

## Honest limits

- **Speed.** A save takes a few seconds; the first reply of a chat takes longer while she reads her memory.
- **Books.** Long files have to be split (see above).
- **She's a set of instructions for Claude,** not separate software, so she can make mistakes like Claude can. Her memory is plain rows you can check.

## config_plugins: a shared settings folder

Plugins that keep a person's data in Google Drive have the same problem: every new chat starts blank and has to find that data again. Yori Lite uses a simple convention for this that any other Drive-based plugin or app can use too.

The convention is only about **where the file is and what it's called**:

- One folder named `config_plugins` directly in the person's **My Drive**.
- One file per plugin in it, named `<name>_<uuid>.json`. The UUID is chosen once by the plugin's author and never changes, so plugins never pick up each other's files. Yori Lite's is `yori_2d970fa0-89e4-451e-802b-9f836f99d9e1.json`.

What goes inside the file is up to each plugin. Yori Lite keeps only pointers in hers: the Drive IDs of the Yori Lite folder and the Cortex spreadsheet.

Yori Lite uses your Google Drive rather than the cloud-hosted Yori service. For the ChatGPT plugin, see [Yori](https://github.com/deepakbr14/yori-chatgpt).

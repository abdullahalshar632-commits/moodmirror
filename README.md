# MoodMirror — v1.0

**Owner:** Abdullah Mohammed Abdullah Alshar (ID 26030309) — Innovation University, Faculty of Computers and Information Technology, 2026.

© 2026 Abdullah Mohammed Abdullah Alshar. All rights reserved. See `LICENSE`.

MoodMirror is an AI self-reflection assistant that runs in Telegram. The user writes how they
feel. The workflow reads the emotion, reflects it back in the same language, and gives one or two
small next steps. It speaks English and Egyptian Arabic.

It runs locally: n8n and Ollama on your machine. Only Telegram uses the internet.

> MoodMirror is a self-reflection tool. It is **not** a therapist, a diagnosis tool, or an
> emergency service. The crisis reply gives these numbers: 123 (ambulance) and 16328 (hotline).

## What is in this package

| File | Use |
| --- | --- |
| `My workflow.json` | The n8n workflow. Import this file. |
| `.env.example` | Values for the Docker command below. Copy it to `.env`. |
| `.gitignore` | Keeps `.env` and local data out of git. |
| `README.md` | This file. |
| `LICENSE` | All rights reserved (view only). |

## What it does

- Reads the main emotion, a second emotion, and intensity from 1 to 10.
- Writes a reflection, an insight, advice, 1–3 action steps, and an optional question.
- Checks every model reply before it sends or stores it.
- Screens crisis messages first. These get a fixed reply and are not analysed or stored.
- Asks for consent once, and lets the user take it back.

## Commands

```
/start      welcome and command list
/help       same as /start
/history    last 10 mood entries
/stats      totals, top emotions, average intensity
/report     last 7 days
/patterns   repeated emotions and days (needs 5 or more entries)
/consent    show or change storage consent
/privacy    what is stored and why
/export     send your records as JSON
/undo       remove your newest entry
/delete     delete your records (asks first)
```

Arabic aliases also work: `سجل`, `إحصائيات`, `تقرير`, `أنماط`, `موافقة`, `حذف`, `تصدير`,
`خصوصية`, `مساعدة`.

## Start it

You need Docker Desktop, [Ollama](https://ollama.com), and a Telegram bot token from
[@BotFather](https://t.me/BotFather).

```bash
ollama pull gemma4:e4b

docker run -d --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e GENERIC_TIMEZONE=Africa/Cairo \
  -e N8N_ENCRYPTION_KEY=<your-key> \
  docker.n8n.io/n8nio/n8n
```

Then:

1. Open http://localhost:5678 and import `My workflow.json`.
2. Make a Telegram credential. Select it on **Telegram Trigger** and on every **Send …** and
   **Ask …** node.
3. Make an Ollama credential. Use `http://host.docker.internal:11434` for Docker, or
   `http://localhost:11434` for a local n8n. Select it on **Ollama Chat Model**.
4. Create the two tables from `database/schema.sql` in n8n (Data tables → Create). Use the same
   column names. Then select the tables again in the Data Table nodes.
5. Activate the workflow and send `/start` to your bot.

The file is imported **inactive**. Select the credentials and tables before you activate it.
If you import it into an n8n that already has an old copy, delete the old workflow first. Do not
merge the two.

## Data

- Each row is tied to the Telegram `chat_id`. No query reads another user's rows.
- The original message text is not stored.
- Successful runs are not saved as n8n execution data. Failed runs are kept for debugging.

## Limits

- The crisis screen is a keyword list, not a classifier. It can miss indirect wording and can
  fire on general talk. When it is not sure, it sends the crisis reply.
- The local model gives the quality. Small models vary in Arabic.
- The crisis numbers must be checked again before other people use the bot.

## License

MIT — see `LICENSE`.

# Email forwarding setup

Exact click-paths for keeping transcripts out of your main inbox. Optional — emailing
yourself and reading straight from your inbox works fine too.

## Gmail

1. Click the search bar's filter icon (small sliders icon on the right).
2. Under **Subject**, enter the pattern your voice memo app uses (or a word you'll
   consistently include, like `transcript` or `call notes`).
3. Click **Create filter**.
4. Check **Apply the label** and create a new label, e.g. `Call Transcripts`.
5. Optionally check **Skip the Inbox (Archive it)** if you don't want these cluttering your
   main view — the assistant can still be pointed at the label.

## Outlook / Microsoft 365

1. Go to **Settings → Mail → Rules**.
2. Click **Add new rule**.
3. Condition: **Subject includes** — enter your pattern.
4. Action: **Move to** a folder you create, e.g. `Call Transcripts`.
5. Save.

## Apple Mail

1. Go to **Mail → Settings → Rules → Add Rule**.
2. Condition: **Subject contains** — enter your pattern.
3. Action: **Move Message** to a mailbox you create.
4. Save.

## A note on consistency

Whatever subject pattern you pick, use it every time — the matching in `rules.md` checks the
subject line first specifically because it's the fastest signal. A consistent pattern (even
something as simple as always starting the subject with the app's default naming) makes that
first match step actually work.

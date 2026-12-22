# IceQ content

The question sets and case games that the IceQ app downloads. The app reads
`catalog.json` from this repository when it starts, and downloads any set whose
`rev` has changed. New sets reach users without an app update.

**One upload here reaches both apps**: the Android app and the iPhone/iPad app read
the same `catalog.json`, so each week's set is published once, here, and appears on
both the next time users open the app.

```
catalog.json        the list of sets, in the order the app shows them
sets/<id>.json      one set: its MCQs (with explanations) and its modules
games/<name>.html   the case games
```

Each entry in `catalog.json`:

| Field    | Meaning |
|----------|---------|
| `id`     | The set's id, matching `sets/<id>.json` |
| `status` | `live` (everyone sees it) or `draft` (only reviewers see it) |
| `rev`    | Changes whenever the set or its game changes, so the app downloads it again |
| `file`   | Path of the set file |
| `needs`  | The content format version the app must understand (currently 1) |

## How a new set is published

1. The set is added here with `"status": "draft"`. Only reviewers see it: in the
   app, tap the version number on the Profile tab 7 times to turn on reviewer mode.
   Draft scores never go to the leaderboard.
2. A question-review PDF is made from it. Nothing goes live until it has been
   reviewed and approved.
3. Once approved, its status is changed to `"live"`, and every user gets it the next
   time they open the app.

The files are generated from the app's source with `tools/export-content.js` and can
be brought back into the app with `tools/import-content.js`, so the app's built-in
copy and this repository stay the same. Edit the source, export, then commit here.

The app keeps working offline with the last downloaded copy, or with its built-in
sets if it has never downloaded anything.

The questions are for education only. They are not a substitute for clinical
judgement or local protocols.

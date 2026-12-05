# Study cards on auq.io

`cards.json` holds the card each study gets in the "Research studies" block on
auq.io (a WordPress block, `research-studies`). The block shows the newest
studies first, by `published`. A study without an entry here gets no card.

When you publish a study, add an entry:

| Field | What it is |
| --- | --- |
| `page` | The study's file in this repo, e.g. `my-study-dec-26.html` |
| `published` | Date it went live, `YYYY-MM-DD` |
| `tag` | Category shown in orange above the title, e.g. `AI search` ("· AUQ study" is added) |
| `title` | Short card headline, about 6 words |
| `stat` | The headline number, e.g. `35/100`, `2%`, `5/7` |
| `statLabel` | What the number means, under 60 characters |
| `chart` | The graphic, one of the types below |
| `legend` | Two labels: `[highlighted, the rest]` |

Chart types (all draw from the numbers, so keep them true to the study):

- `squares` – 4×5 squares, some outlined: `{ "type": "squares", "value": 35, "of": 100 }`
- `dots` – 9×8 small squares, a share filled: `{ "type": "dots", "value": 2, "of": 100 }`
- `donut` – a ring filled to a share: `{ "type": "donut", "value": 54, "of": 100 }`
- `bars` – up to 5 labelled bars, values in %: `{ "type": "bars", "items": [{ "label": "…", "value": 53, "on": true }, …] }`
- `icons` – up to 8 icon circles, `on` ones highlighted: `{ "type": "icons", "items": [{ "label": "Sign up", "icon": "user", "on": true }, …] }`.
  Icons: `user`, `key`, `email`, `database`, `cloud`, `card`, `vitals`.
- `grids` – two labelled grids of 27 marks: `{ "type": "grids", "marker": "youtube", "groups": [{ "label": "…", "value": 70, "of": 99 }, …] }`

auq.io reads this file from `https://auq.io/research/cards.json` and picks up
changes within an hour, or on the next site rebuild.

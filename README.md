# NewsShake

Weekly AI news editions shown at https://www.aiyourorg.com/newsshake

`editions.json` is a JSON array, newest edition first. The page reads it straight from the main branch, so a new edition is live as soon as it is pushed.

Each edition has `date` (YYYY-MM-DD), `title`, `items` (`t` headline, `s` summary, `why` one-line takeaway, `src` publisher, `url` https link) and `question`.

The page shows the newest edition in full and the last six months under "Earlier editions". Older ones drop off the page by themselves. Keep them in this file.

## Publishing

A new edition goes live every Friday morning (UK time) without a sign-off step.

## Editorial rules

- Only stories from the past seven days, each opened and checked at the linked page. Leave out anything that can't be confirmed.
- Five stories. As few as three if only that many hold up.
- Written for a mixed group: consultants, marketers, teachers, coders. Plain British English, no jargon, no hype.
- At least one UK or work-related story, and no more than two about AI company product launches.
- Say who ran a survey and how many people it asked. Never state more than the source does.
- Never use anything from the WhatsApp group.
- End with one question for the group.

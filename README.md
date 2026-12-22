# NewsShake

Weekly AI news editions shown at https://www.aiyourorg.com/newsshake

`editions.json` is a JSON array, newest edition first. The page reads it straight from the main branch, so a new edition is live as soon as it is pushed.

Each edition has `date` (YYYY-MM-DD), `title`, `items` (`t` headline, `s` the story in full, with a blank line (`\n\n`) between paragraphs, `why` one-line takeaway, `src` publisher, `url` https link) and `question`.

The page shows the newest edition in full and the last six months under "Earlier editions". Older ones drop off the page by themselves. Keep them in this file.

## Publishing

A new edition goes live every Friday morning (UK time) without a sign-off step.

## Editorial rules

- Only stories from the past seven days, each opened and checked at the linked page. Leave out anything that can't be confirmed.
- Five stories. As few as three if only that many hold up.
- Each story is 110 to 160 words in two or three short paragraphs, and makes sense without clicking the link: what happened, the detail that makes it interesting, and what is still uncertain. Written in our own words, never copied from the source.
- Link to a page people can read without paying, where there is one.
- Written for a mixed group: consultants, marketers, teachers, coders. Plain British English, no jargon, no hype.
- At least one UK or work-related story, and no more than two about AI company product launches.
- Say who ran a survey and how many people it asked. Never state more than the source does.
- Never use anything from the WhatsApp group.
- End with one question for the group.

## The website

`docs/` is the whole AIYourOrg website, served by GitHub Pages. It is generated, so don't edit it by hand. `embed/` holds the same pages as pasted into Google Sites.

`sponsors.json` is the sponsor list shown in the footer of every page, read live. Each has a `name`, and optionally a `url`, a `logo` (a data URI) and a height `h` in pixels. Keep it in step with `sponsors.json` in the website source.

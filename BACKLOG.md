# blog.warrimoo.net backlog

Working list for the blog. Excluded from the built site via `_config.yml`.

## Content

- [ ] Decide what happens to the three posts that argue a privacy position, now that warrimoo.net no longer makes privacy call-outs or promises: "Why We Build Offline-First Apps" (18 Jun 2026), "Sharing an offline app without selling out" (9 Jul 2026) and "Why my apps don't want your email address" (12 Jul 2026). The last one says there is no marketing list, which stopped being true when the TreatMyPet2 newsletter shipped. Options are to leave them as dated pieces, reword them or take them down.
- [ ] Decide whether the blog contact stays appdev@warrimoo.net or unifies on support@warrimoo.net (the site uses support@).
- [ ] The June post "Android first, iPhone when the Mac arrives" may now be out of date (there is a Mac on the desk). Worth a follow-up post when the first iOS build ships.
- [ ] Post idea: the eleven-app tour, one paragraph per app, linking the app pages on warrimoo.net.
- [ ] Post header images: `post.image` front matter is already supported by the post cards but unused. og/social images would also improve how shared posts look (jekyll-seo-tag picks them up).
- [ ] Post ideas parking lot: the Firebase project setup when sharing shipped; a launch retro when TreatMyPet2 reaches Google Play; a Babs beta-tester diary (with permission).
- [ ] Older posts (18 June batch) predate the house voice rules and read a bit AI-flavoured, for example the welcome post's subtitle. Revise them or leave them as period pieces.
- [ ] Reading time rounds down, so every current post shows "1 min". Round to the nearest minute if that matters.

## Mechanics

- [ ] Look over pagination pages 2 and 3 on the live site (17 posts at 8 per page, never visually checked past page 1).
- [ ] Local builds: no Ruby on the dev machine, so the blog cannot be previewed locally. Install Ruby and Bundler (or a docker jekyll image) if post layout iteration gets slow.
- [ ] Categories and tags pages: fine today. Re-check if a post ever uses a category outside AI, Engineering, Veterinary and General.

## Done

- [x] Refreshed `about.md` for the app-studio positioning and the eagle logo (24 Dec 2026).
- [x] Eagle-only logo in the header, and the CC BY-NC-ND 4.0 line for it in the footer (24 Dec 2026).
- [x] Plain blog chrome: no eyebrow on the home page, category moved from a badge above the title into the meta line, sentence-case labels, plain description, About page and 404 (24 Dec 2026).

## Decided, for the record

- No comments system. Questions go to the contact address on the About page.
- Blog posts deep-link warrimoo.net pages only once those pages are live. Otherwise they link the homepage apps section.
- The blog chrome follows the site copy rules from 24 Dec 2026: no eyebrow labels, no privacy call-outs or promises, plain full sentences, no em dashes. Post bodies follow the blog voice rules.

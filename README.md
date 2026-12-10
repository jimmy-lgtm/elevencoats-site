# Eleven Coats Painting

Elevencoatspainting.com - deployed via GitHub + Netlify.

## Google reviews badge
The homepage Google rating/count/date live in one place: the `GOOGLE-REVIEWS CONFIG` block in `index.html` (search for that marker). Update the comment and the badge text/title/aria-label together. Do not add aggregateRating/Review schema.

## Short referral links
`_redirects` holds short links that 302 to the GHL booking widget (all `noindex` via `_headers`):
- `/r/<agent>` realtor referral, `/refer/<client>` named client referral.
- `/f/<code>` neutral client referral. The URL carries only a random code (sent to GHL as `ref_client=f-<code>`), never a name. Any code works, so issuing a new one needs no deploy. The code-to-client registry is kept outside this public repo.
- Bare `/r`, `/refer` and `/f` go to the plain booking link.

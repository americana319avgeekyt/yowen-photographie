# YOwen fait de la photographie

A photography website for Owen Cyr (A319 Photography), Madawaska, Maine,
in the style of Janet Marie Bold Photography's Pixieset site: clean white
page, big title, short about blurb, then a gallery grid — one card per
TikTok post, linking out to TikTok.

## Files

- `index.html` — single-file site, self-contained CSS in `<style>`.
  Gallery cards show the downloaded photos hosted in `images/`.
  No JavaScript.
- `images/` — 39 downloaded photos/posters (see "Photos" below).

## Source

- TikTok profile: https://www.tiktok.com/@yowen.photographie
  (renamed Dec 7, 2026 from @a319.photography)
- Bio: "This is @YOwen🛫's Photography account. If you want my ways of
  making my photos, dm me"
- Profile counts checked Dec 7, 2026: 18 followers, 42 following,
  68 likes, 37 videos.
- Post list: browser check of the TikTok profile, Dec 7, 2026, most
  recent first, Oct 19, 2025 to Nov 27, 2026.
- 37 posts total: 34 photo posts (slideshows/carousels) and 3 videos.

## Photos

Downloaded Dec 7, 2026 from Owen's own TikTok posts (@yowen.photographie),
at his request — the site now hosts the actual photos, not just links.

- 39 image files downloaded, 33 MB total, in `images/<post-id>-<n>.jpg`
  (video posts use `images/<post-id>-poster.jpg`, the video's cover image).
- 37/37 posts have at least 1 local image; 0 failures, 0 stock photos used.
- 2 posts had 2 slideshow images each (Nov 27, 2026 Howland; Nov 2, 2025
  "2021 vs 2025 — 170 Main St, Madawaska") — both images show side by side
  in their card.
- 3 video posts (#10 Edmundston, #12 "Let's take pics !!", #14 ME-11 winter
  drive) show their cover/poster image; the videos themselves were not
  downloaded. Clicking a video card still opens the video on TikTok.
- Method: each TikTok post page was fetched with curl (mobile User-Agent —
  the desktop page returns a shell with no photo data), the
  `imagePost.images[].imageURL.urlList[0]` URLs were parsed from the page's
  `__UNIVERSAL_DATA_FOR_REHYDRATION__` JSON, and each image was downloaded
  and verified as a real JPEG. The signed TikTok CDN URLs expire, but the
  downloaded files are local now, so the site no longer depends on them.
- One photo was visually spot-checked (Presque Isle aircraft spotting,
  Ameriflight Beech 99 N196WA with FedEx tails) and matches its caption.

## How the site works

- Each card shows the post's photo(s) hosted in `images/` and links to the
  exact TikTok post URL, so visitors can see the full slideshow or video
  on TikTok.
- Cards show: title (post caption/location), date, view count, type
  (Photo / Video), and a short category tag (Streets & Signs, Sunsets &
  Skies, Winter in the Valley, Aviation, Shops & Places, Beyond Maine,
  Landscapes, Autumn, Fan Graphic).
- The grid is a single chronological list, most recent first, so no
  post is hidden by grouping. Category tags give the grouping without
  splitting the grid.

## Notes / caveats

- Dates for posts 1–12 were month-day only on TikTok (11-27, 9-28,
  6-7, 5-15, 5-9, 4-17, 1-17, 1-15). They are listed as 2026 dates,
  as in the browser check, because TikTok showed a year only for the
  2025 posts and the check date was Dec 7, 2026.
- For many older posts the photo did not load in the browser check
  (notably nos. 18, 19, 22, 25, 26, 28–37, and partly 4, 7, 11).
  Those cards say "subject from the caption" and describe only what
  the caption states — nothing was guessed about the image.
- Post #10 (Apr 17, 2026 video) is titled neutrally on the site as
  "Edmundston, New Brunswick". Its original TikTok caption is profane
  and is not reproduced on the site.
- Post #14's title is shortened to "ME-11 Winter Drive — Eagle Lake
  to Soldier Pond Road / ME-161" (the original caption spells it
  "Solider Pond Road").
- Post #26's title uses the correct spelling "Cadillac Mountain"
  (the original caption spells it "Cadilac").
- Post #8 had no caption; it is titled "Canada Fan — FIFA World Cup"
  from its content. Post #12 had no caption; it is titled from its
  on-screen text, "Let's take pics !! — Autumn".
- No posts were omitted. All 37 TikTok URLs from the Dec 7, 2026
  browser list are on the page, once each.
- Janet Marie Bold Photography's tagline and about text were not
  copied — only the layout style (title, about blurb, gallery grid)
  was followed.

## Publishing

Ready for GitHub Pages re-publishing with the new `images/` folder included.
The live site (published Dec 7, 2026) still shows the old link-only version
until the updated files are pushed — no repo changes were made as part of
this download work.

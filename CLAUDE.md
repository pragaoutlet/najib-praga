# Praga video editing: house style

Praga is a designer-fashion outlet in Beirut (pragaoutlet.com, WhatsApp 81 98 55 45).
Videos are edited with Remotion in this repo. The approved reference edit is the
jacket video: `src/JacketSubs.tsx` + `scripts/composite_hdr.py` (output `out/JacketSubs-HDR.mp4`).
Edit every new video like that one: simple, classy, well edited.

## Always
- **Never change the footage colours.** No filters, grading, tone-mapping or colour-matrix
  conversion. iPhone clips are HDR (HEVC 10-bit, BT.2020/HLG): render text as a transparent
  overlay (ProRes 4444, alpha) and composite it onto the untouched original with
  `scripts/composite_hdr.py`, which keeps the video HDR as shot. Verify by comparing a frame
  without text against the original (difference should be ~0).
- **Subtitles of what the speaker says**, nothing else written on screen:
  - Arabic script (Lebanese spelling), English words kept in English
    (e.g. «شوف معي هال jacket», «Quality تبعيتها كتير حلوة»). The user types the words in
    Arabizi; convert them and show the Arabic for approval before rendering.
  - One short line at a time, timed to the voice using pauses from ffmpeg `silencedetect`.
  - Cairo ExtraBold (`public/fonts/cairo-arabic-800-normal.woff2`), white, soft dark shadow,
    no boxes, no emojis, lower middle of the frame (bottom ≈560px, inside the Reels safe zone).
  - `dir="rtl"` with `unicode-bidi: isolate` so lines starting with an English word still read
    right-to-left.
- **No brand names and no prices** in on-screen text, even if spoken (e.g. hide "Emporio Armani").
- Keep the speaker's **voice** (cleaned: highpass, light denoise, loudnorm) with a **quiet music
  bed** underneath (`scripts/make_soft_soundtrack.py <frames> <out.wav>`, volume 0.12).
- Only CTA: a small green **"WhatsApp · 81 98 55 45"** tag at the top in the last ~3 seconds.
- **Cuts only inside pauses**, never mid-sentence, joined with a short 8-frame crossfade.
  Ask before removing anything the user didn't ask to remove; ~30s is the target length.
- Vertical 1080×1920, 30 fps.

## Never
- Stickers, flashes, screen shakes, falling cards, busy motion graphics (rejected as "معجوق").
- Big hooks/labels written by us instead of the user's words (replaced by subtitles).

## Delivery
- Send the final **HDR file as a download** (`display: attach`); it is what gets uploaded to Meta.
- If a preview is needed, also send a light 720p H.264 copy, labelled as preview only.

# Shopify: adding new products (house routine)

The user sends product photos plus: brand/name, material, sizes, colours, price. Cost is often
given later (leave it empty until then). Create each product like
"Polo Ralph Lauren Multicolor Pony Crew-Neck Sweatshirt" (Product/15571526648062, Dec 2026):

- **Research first, every time.** Before choosing the name and writing the description: (1) search the
  brand's official site and big retailers for the real model name and details; (2) read our own
  existing products of the same brand/type (titles + descriptions) so the new one matches and is
  clearly different from similar items already in the store. Never invent materials or details.
- **Title** in store style: `<Brand> <Key detail> <Item>` (e.g. "BOSS Hybrid Quilted Gilet With Logo Badge").
- **Description**: one short paragraph, then bullets (key detail, collar/cuffs/hem, fit, material,
  colours, sizes), then a Care line. Brand names are fine on the website (not in ads).
- **Vendor** "Praga Outlet"; **type** e.g. Sweatshirt; **tags**: `Men` (or `Women`), `Winter`,
  `Fall Winter 2026-2027`, `New Collection`. SEO title "<Title> | Praga Outlet" + short SEO description.
- **Options** Color × Size, price on every variant, stock tracked at "Shop location"
  (gid://shopify/Location/74891559166), inventory policy DENY, **taxable: false** on every variant
  (no tax is charged on any product; also when adding colours/variants to existing products). Each colour's model photo as its variant image.
- **Never charge tax.** Every product and every variant gets "Charge tax" OFF (`taxable: false`), for new
  products, new colours/sizes and restocks alike. After creating, check that no variant has taxable true.
- **Product photo policy**: square **1200×1200 px**, plain **#DCDCDC** (light grey) background, for every
  product photo (AI prompts included). Resize/pad AI outputs to 1200×1200 before uploading.
- **Photo order**: main colour model, close-up, other colours' models, then ghost/front views.
  Upload via `stagedUploadsCreate` (POST) + curl, then `productSet` with `files`.
- **Collections** (hand-picked, must add by `collectionUpdate` → `sourcesToUpdate.selectionsToAdd`):
  Winter Collection, Men's Winter Collection, the type collection (Pullover Sweaters for round-neck
  tops, Jackets for zip-up/jackets, Polos for polos), and the brand collection (Polo Ralph Lauren,
  BOSS Collection). Copy the collections of our closest existing product of the same type. Men, New Arrivals, New Arrivals Men and Shop All fill
  automatically from tags.
- **Collections checklist (do ALL in the first pass, then verify before the summary):**
  Men: Winter Collection, Men's Winter Collection, type collection, brand collection, + automatic Men,
  New Arrivals, New Arrivals Men, Shop All, Gifts for Him. Women: Winter Collection, Women's Winter
  Collection, Women's Jackets (or the women type collection), brand collection, + automatic Women,
  New Arrivals, New Arrivals Women, Shop All, Gifts for Her. Beanies/hats also go in Hats & Beanies.
  If the brand has no collection yet, create it (smart: title starts with "<Brand> ") and publish it to
  Online Store, POS and Facebook. Also set the product **Category** (e.g. Puffer Jackets). Before
  answering, re-query `product.collections` and list them all in the summary; the admin page shows the
  automatic ones only after a refresh, so tell the user to refresh if they look missing.
- **Unisex items** (e.g. beanies): tag `Men` + `Unisex` (never `Women`, it removes them from Men),
  say "Unisex" in title and description, and add them to Women's Winter Collection too. The Women
  collection rule is "tagged women OR Unisex".
- Create as **DRAFT**, send a short summary, publish (status ACTIVE) when the user approves.
- **Don't comment on or question costs, selling prices, suppliers or brands.** Set the product up as the user
  says and publish when asked. A detail the user didn't give (e.g. material) is simply left out, no questions.
- Be quick: the setup is known; don't re-investigate. Ask only for what's missing. When the user writes sizes like "M L L XL XXL XXXL" it means that
  quantity per size for each colour (here 2× L, 1× the rest).
- **Sold-out items: archive without asking** (user's standing order, 17 Dec 2026): whenever checking the store or
  the ads, archive every ACTIVE product whose total stock is 0, then tell the user which ones right after. Never ask first.
- **Restocked archived items**: when checking the store (e.g. with "check the ads"), if an ARCHIVED product
  gets stock again (even 1 piece), reactivate it (status ACTIVE). Items archived on purpose with stock still
  in them (old season, merged into a set, duplicates) are listed to the user instead of reactivated blindly.
- Photo-prompt guides for ChatGPT: men https://claude.ai/artifact/EACiWUniQsbhKuoKvreynt ,
  women https://claude.ai/artifact/UaefuiukMb8Z72hK2euRyv

# Meta ads: standing rules
- **Auto-pause losers without asking** (user agreed Dec 2026, tightened 17 Dec 2026): pause any sales ad set that
  **spends $15 in a day without a sale** (also: $15 lifetime with 0 add-to-cart), then tell the user right after.
  Check this on every look at the ads, not only on "check the ads". Pausing only stops spend; never wait for a yes.
  The followers/Profile Visit ad is exempt.
- Never turn ads on, raise budgets or create ads without the user's yes.
- **Ad links go to the collection, never to one product**: men's ads → https://pragaoutlet.com/collections/men ,
  women's ads → https://pragaoutlet.com/collections/women (even when the video shows one item).
- The men's followers ad (Profile Visit traffic) is **always on**; don't judge it on sales.
- On every "check the ads": apply the auto-pause rule first, then report spend, Meta sales and Shopify orders
  (web orders by utm campaign + draft/WhatsApp orders), and check archived products that got stock again.

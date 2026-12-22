# Making a blipptag app look like it belongs

A guest has just tapped a tag in a real place, holds the phone in one hand and will stay for a minute or two. The page should feel made for that place.

## Before the first file

Decide three things and keep to them on every page:

1. **The one thing the guest came to do.** It gets the only prominent button, within reach of the thumb.
2. **What the place is like,** in a word or two, and an object from it that the page can borrow its shape from: a menu card, a ticket, a key tag, a wall label.
3. **One typeface with character, a small palette and one detail people remember.**

## On the page

- Say where the guest is (`context.tag.label`, `context.place`) and what they can do before they scroll.
- Make a few things large and the rest small. Separate with space and lines before boxes.
- Put colours and type in `src/theme.css` as custom properties, and use only those.
- Body text at least 16px, contrast at least 4.5:1, tap targets at least 44px with space between them.
- Design the empty, unavailable, failed and finished states too. A collection may have no items, and a call may answer `ok: false`.
- Write like someone who works there. Buttons say what happens: “Order to seat 14”, not “Submit”. One language at a time, by `context.locale`.
- Draw icons as inline SVG with one stroke width. No emoji as icons.
- A short entrance and feedback on taps are enough motion, and `prefers-reduced-motion` turns them off.
- Leave the end of the page free: blipptag adds a line there that has to stay visible.

What makes a page look generic: gradients everywhere, everything centred, identical rounded cards, several buttons of the same weight, placeholder text and invented products.

## Fonts

At most two, by id in `fonts` in `blipp.json`, then by family name in CSS with a fallback. All of them are variable, without italics.

- Serif: `fraunces` Fraunces, `newsreader` Newsreader, `source-serif-4` Source Serif 4, `literata` Literata, `playfair-display` Playfair Display, `bodoni-moda` Bodoni Moda
- Sans: `inter` Inter, `figtree` Figtree, `nunito-sans` Nunito Sans, `hanken-grotesk` Hanken Grotesk, `archivo` Archivo, `outfit` Outfit, `jost` Jost
- Rounded: `nunito` Nunito, `fredoka` Fredoka
- Condensed: `oswald` Oswald, `roboto-condensed` Roboto Condensed, `big-shoulders-display` Big Shoulders Display
- Display: `bricolage-grotesque` Bricolage Grotesque, `unbounded` Unbounded
- Mono: `jetbrains-mono` JetBrains Mono

## Before you say it is done

Open every page with `check_app`, look at the picture as a guest would, and put right what it reports.

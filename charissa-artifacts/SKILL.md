---
name: charissa-artifacts
description: "Charissa Gibson's house style for HTML artifacts and shareable pages: a home page of topic cards with a Home button on every other page, a very large heading for the current page, dark teal with orange key-word underlines, hover tips, copy buttons and plain, warm writing.  Use whenever building or restyling an artifact, page, guide, cheat sheet, explainer, kit or dashboard for the user, even if they don't name the theme.  Takes precedence over generic artifact design defaults."
---

# Charissa's artifacts

The house style Charissa Gibson set on 2 Dec 2026 while building "Claude Cheat Sheets" for her friends and family, shared so you can use it too.  The user's words override this skill, and this skill overrides generic design defaults.  Where it says "she" or "her", that's the original design choice; where it says "the user", ask yours.

## Format

- For anything people will read or use, build an HTML artifact, not a Claude Doc or markdown.  Her verdict on a Doc: it "just looks like md files".
- One artifact with several pages inside it, not separate artifacts.  A related tool (a set-up kit, a form) is a page inside the main artifact, not its own artifact.

## Layout rules (hers)

1. **A home page of cards**: a grid of clickable cards, one per page, each with the page name and one line on what's in it.  The cards are the navigation, so there's **no tab bar**.  (She tried tab buttons across the top first and dropped them once the cards were in.)
2. **A Home button at the top right** of the sticky top bar, on every page except home.
3. **No numbering** on pages, cards or headings ("Sheet 1", "1", "Step 1" labels are out), and **no reading order**.  Cards sit in no particular order.  Cross-references use the page's name ("see Skills").
4. **A VERY large heading** naming what you're looking at on every page (display face, `clamp(2.6rem, 8vw, 5.2rem)`).
5. **Top bar line**: the artifact's name, the user's first name and the last reviewed date, separated by dots: `Claude cheat sheets · Charissa · Last reviewed 2 Dec 2026`.  Update the date whenever the content changes.
6. **Aqua/teal** is the main colour.
7. **Key words are underlined in a contrasting orange.**  A few per page, only the words that matter.
8. **Tooltips, always, for tips and side notes.**  Never "see below", a callout pointing elsewhere or a footnote: put the note in a tooltip on the word it explains, with an orange ⓘ after the word.  Tooltips must also open on tap and keyboard focus (`tabindex="0"`, show on `:hover` and `:focus`).  Use a fixed-position bubble placed by script (copy it from the reference build), so tooltips inside tables aren't clipped by the table's scroll box.
9. **Footer sign-off** in the user's voice.  Hers, for friends and family, is "With love from Charissa, happy prompting".  Ask the user for theirs.

## Defaults from the first build (keep unless the user says otherwise)

- Copy buttons on every prompt or template people should paste.
- A "What's new" page, newest first (Date, Topic, What changed), with its own card, on any artifact that keeps changing (rules under "Updating a living artifact later").
- No previous and next buttons: they imply an order.
- Steps that really are a sequence (an install) may use numbered circles.  Never use them for the order of pages.

## Updating a living artifact later

When the user asks to change an artifact that's already been shared:

- **What's new holds only changes made after the creation date.**  Everything done on the day it was created is the first version: one row, "First version".  From the next day on, every change the user approves gets a row, newest first: the date, the topic (the page name) and one plain line on what changed and what the reader should do.
- Change the "Last reviewed" date in the top bar to the day of the change.
- People's scheduled tasks read What's new, so each row must make sense on its own, without the rest of the page.
- Edit the source file and republish to the same artifact, never as a new one.  If the publish is refused because of a newer version, compare the two first, then publish.
- Shared artifacts update live for everyone they're shared with, so show the user the change before publishing anything beyond what they asked for.

## Words

- Write in the user's voice.  If they have a writing-style skill, load it first.  Her defaults: Australian spelling, two spaces after a full stop, spaced hyphens, never em dashes.
- Claude is "it", never he or him.  No gendered language anywhere.
- Plain, direct and warm.  No bold for emphasis in body text (the orange underline does that job).
- Don't make claims about Claude's menus or features from memory: check the help pages, and add a line saying menu names move.  The fallback is always "just ask Claude", with a screenshot of what they're looking at; never send people searching the settings themselves.

## Tokens

**Dark is the default, always** (her choice, 2 Dec 2026, after a shared link opened in light).  Put the dark values on `:root, :root[data-theme="light"]` with no `prefers-color-scheme` media query, so neither the viewer's system nor the host can switch it to light.  The light values are kept in a comment, only for print or if asked.

```css
/* Charissa theme v2: dark always */
:root, :root[data-theme="light"] {
  --bg: #111a1c; --surface: #18272a; --fg: #e3ecee; --muted: #9bb1b6; --line: #2a3b3f;
  --accent: #5fc3cc; --accent-strong: #8ad7de; --accent-soft: #19363a; --on-accent: #0d1a1c;
  --key: #f39a55; --key-soft: #3a2616; color-scheme: dark;
  --display: "Manrope", "Segoe UI", system-ui, sans-serif;
  --body: "Atkinson Hyperlegible", "Segoe UI", system-ui, sans-serif;
  --mono: "JetBrains Mono", ui-monospace, Consolas, monospace;
}
/* Light values, only for print or if asked:
  --bg: #f4f8f8; --surface: #ffffff; --fg: #17262a; --muted: #586c71; --line: #d3dfe1;
  --accent: #1f6f78; --accent-strong: #15535a; --accent-soft: #dff0f1; --on-accent: #ffffff;
  --key: #d4601a; --key-soft: #fdeee3; */
```

Fonts: `https://fonts.googleapis.com/css2?family=Manrope:wght@600;800&family=Atkinson+Hyperlegible:wght@400;700&family=JetBrains+Mono:wght@400&display=swap`.

## Components

```css
body { background: var(--bg); color: var(--fg); font-family: var(--body); font-size: 17px; line-height: 1.62; }
.topbar { position: sticky; top: env(safe-area-inset-top, 0px); z-index: 5; background: var(--surface); border-bottom: 1px solid var(--line); }
.brand { font-family: var(--display); font-weight: 800; font-size: .8rem; letter-spacing: .14em; text-transform: uppercase; color: var(--accent); }
.topbar-inner { display: flex; justify-content: space-between; align-items: center; gap: 1rem; }
.home { font-family: var(--display); font-weight: 700; background: var(--accent); color: var(--on-accent); border: 0; border-radius: 999px; padding: .45rem 1.1rem; }
.toc { display: grid; grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr)); gap: .75rem; }
.toc a { display: grid; gap: .2rem; background: var(--surface); border: 1.5px solid var(--line); border-radius: 12px; padding: .9rem 1.1rem; text-decoration: none; color: var(--fg); }
.toc a:hover { border-color: var(--accent); transform: translateY(-2px); }
.toc b { font-family: var(--display); font-weight: 800; color: var(--accent); }  /* card title; a <span> under it in --muted */
:focus-visible { outline: 3px solid var(--key); outline-offset: 2px; }
h1 { font-family: var(--display); font-weight: 800; font-size: clamp(2.6rem, 8vw, 5.2rem); line-height: 1.02; letter-spacing: -.02em; text-wrap: balance; max-width: 18ch; }
.key { text-decoration: underline; text-decoration-color: var(--key); text-decoration-thickness: 3px; text-underline-offset: 4px; font-weight: 700; }
.tip::after { content: "ⓘ"; font-size: .8em; margin-left: .2em; color: var(--key); }
.tip::before { content: attr(data-tip); position: fixed; left: var(--tx); top: var(--ty); transform: translateY(calc(-100% - .6rem)); /* bubble in --fg on --bg, shown on .tip:hover and .tip:focus; a script sets --tx/--ty from the word's position and adds .below near the top of the screen */ }
.callout { border-left: 5px solid var(--key); background: var(--key-soft); border-radius: 0 10px 10px 0; padding: 1rem 1.2rem; }
.codebox { background: var(--surface); border: 1px solid var(--line); border-radius: 10px; } /* header strip in --accent-soft with a pill Copy button */
th { background: var(--accent-soft); color: var(--accent-strong); font-family: var(--display); }
```

Pages are `<section class="sheet" id="...">` blocks, one shown at a time.  Home cards and in-text links (`href="#id"`) switch pages, the Home button returns to the home page and hides itself there, and the page routes on `#id` in the URL (`hashchange`).

## Script

Copy these rather than rewriting them.  They assume `var sheets = Array.prototype.slice.call(document.querySelectorAll('.sheet'))` and `var home = document.getElementById('home')`, with the home page's section id `start`.

```js
  home.addEventListener('click', function () { show('start', true); });
  // cards on the home page open their page without changing the browser history order
  Array.prototype.forEach.call(document.querySelectorAll('.toc a'), function (a) {
    a.addEventListener('click', function (e) { e.preventDefault(); show(a.getAttribute('href').slice(1), true); });
  });
  // links inside the text that point at another page
  Array.prototype.forEach.call(document.querySelectorAll('main a[href^="#"]:not(.toc a)'), function (a) {
    a.addEventListener('click', function (e) { e.preventDefault(); show(a.getAttribute('href').slice(1), true); });
  });
  function show(id, scroll) {
    var found = sheets.some(function (s) { return s.id === id; });
    if (!found) id = 'start';
    sheets.forEach(function (s) { s.hidden = s.id !== id; });
    home.hidden = id === 'start';
    if (location.hash.slice(1) !== id) { try { history.replaceState(null, '', '#' + id); } catch (e) {} }
    if (scroll) window.scrollTo(0, 0);
  }
  window.addEventListener('hashchange', function () { show(location.hash.slice(1), true); });
  show(location.hash.slice(1), false);

  // hover tips: place the bubble next to the word, flipping below when there's no room above
  var activeTip = null;
  function placeTip(t) {
    var r = t.getBoundingClientRect(), w = Math.min(288, window.innerWidth * 0.75);
    t.style.setProperty('--tx', Math.max(8, Math.min(r.left, window.innerWidth - w - 8)) + 'px');
    var below = r.top < 160;
    t.classList.toggle('below', below);
    t.style.setProperty('--ty', (below ? r.bottom : r.top) + 'px');
  }
  Array.prototype.forEach.call(document.querySelectorAll('.tip'), function (t) {
    ['mouseenter', 'focus'].forEach(function (ev) { t.addEventListener(ev, function () { activeTip = t; placeTip(t); }); });
    ['mouseleave', 'blur'].forEach(function (ev) { t.addEventListener(ev, function () { if (activeTip === t) activeTip = null; }); });
  });
  window.addEventListener('scroll', function () { if (activeTip) placeTip(activeTip); }, true);
```

## Before publishing

- Check every rule above against the page, then sweep the text for em dashes, "Sheet N" labels, he or him for Claude, and -ize spellings.
- Artifacts start private.  Remind the user that the people it's for can't open it until they share it.

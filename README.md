# Day 1 — HTML + CSS: "What a webpage is, and how to make it not ugly"

## What You'll Have by the End of Today

Two real webpages for **EventReg** — a Home page and a Register page — that look like an actual (simple) website. They're centered, spaced properly, and don't break when you resize your browser to phone width. No JavaScript yet — that's tomorrow.

## Why This Matters

Every website you've ever used is built on three layers:
1. **HTML** = structure (what's on the page)
2. **CSS** = style (how it looks)
3. **JavaScript** = behavior (what it does when you interact)

Today we cover the first two. You won't master either — that takes years. But by the end of today you'll be able to **read** a webpage's code and understand what each part does, and **modify** it to make your own pages.

## New Concepts (3 today)

1. **HTML tags, attributes, and the DOM tree** — HTML is just a tree of nested tags (`<div>`, `<h1>`, `<p>`, `<input>`, etc.). Attributes give tags extra info (`class`, `id`, `type`, `placeholder`).
2. **The Box Model** — every element on a page is a rectangular box with `margin` (space outside), `border` (the edge), and `padding` (space inside).
3. **Flexbox** — the CSS layout tool that handles alignment and spacing. `display: flex` + `justify-content` + `align-items` + `gap` covers 90% of what you'll need.

## Walkthrough

Open `index.html` in your code editor AND in your browser. You'll see the EventReg Home page skeleton — it has the structure but no style and some missing content.

### Step 1: Fill in the Home page content

In `index.html`, replace the TODO comments with real HTML:
- An `<h1>` with the event name
- A `<p>` describing the event
- A `<button>` that says "Register Now"

### Step 2: Style the Home page

In `style.css`, use Flexbox to center `.page-container` on the page both horizontally and vertically. Add padding, max-width, and a gap between children.

### Step 3: Build the Register page

Open `register.html`. It's the same pattern but with a form instead of a button. Fill in the form inputs and style them using the same CSS patterns you just learned.

## Your Turn

Follow the TODO comments in each file. The hints tell you exactly what to do — type the code, don't copy-paste.

## Stretch Goal

Add a simple navigation bar at the top of both pages with links between them. Use Flexbox to space the links horizontally.

## Checkpoint

- [ ] Both `index.html` and `register.html` open directly in a browser (double-click the file)
- [ ] Both pages are visually centered and spaced
- [ ] Resizing the browser to phone width doesn't break the layout
- [ ] `git add . && git commit -m "Day 1 complete" && git push` runs without errors

# Lesson 2: Links and Images

**Objective:** Learn how to add images, links, and lists to your HTML page.

## Key Concepts

- `<img src="..." alt="...">` — Displays an image. The `src` is the image address and `alt` is a text description (shown if the image can't load, and read by screen readers).
- `<a href="...">link text</a>` — Creates a clickable link. The `href` is the web address it goes to.
- `<ul>` — An unordered (bulleted) list
- `<li>` — A list item inside `<ul>`

## Important Notes

- The `<img>` tag does NOT have a closing tag — it's self-closing.
- Links open in the same tab by default. (We'll learn how to change this later.)
- The `alt` text on images is important for accessibility — it helps people who use screen readers.

## Steps

1. Open `starter.html` in your text editor
2. Find the image TODO. Add an `<img>` tag with:
   - `src="https://placehold.co/150x150"`
   - `alt="A placeholder for my profile picture"`
3. Find the hobbies TODO. Create an unordered list:
   - Type `<ul>` to start the list
   - Add at least 3 `<li>items</li>` inside
   - Close with `</ul>`
4. Find the links TODO. Add an `<a>` tag:
   - Set `href` to your favorite website's URL
   - Put the website name between the opening and closing tags
5. Save the file

## Try It

Open the file in your browser. You should see:

- A gray square image placeholder below your introduction
- A bulleted list of your hobbies
- A clickable blue link at the bottom (click it to make sure it works!)

## Stretch Goal

Add an ordered list (`<ol>` instead of `<ul>`) ranking your top 3 favorite movies. Notice how the browser shows numbers instead of bullets.

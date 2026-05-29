# Lesson 4: The Box Model

**Objective:** Understand padding, margin, borders, and border-radius to create card-style sections with proper spacing.

## What is the Box Model?

Every HTML element is a rectangular box. The box model describes the space around and inside that box:

```
+-----------------------------+
|         MARGIN              |  (space outside the border)
|  +----------------------+   |
|  |      BORDER          |   |  (the visible edge)
|  |  +--------------+    |   |
|  |  |   PADDING    |    |   |  (space inside the border)
|  |  |  +--------+  |    |   |
|  |  |  | CONTENT|  |    |   |  (your text, images, etc.)
|  |  |  +--------+  |    |   |
|  |  +--------------+    |   |
|  +----------------------+   |
+-----------------------------+
```

## Key Properties

- `padding` — Space between the content and the border (inside the box)
- `margin` — Space between this box and other elements (outside the box)
- `border` — A visible line around the element
- `border-radius` — Rounds the corners of the border

## Classes in CSS

Until now, we styled elements by tag name (`h1`, `p`). But what if you want to style only certain `<div>` elements? You use a **class**.

- In HTML: `<div class="card">`
- In CSS: `.card { ... }` (note the dot before the name)

## Steps

1. Open `starter.html` in your text editor
2. Find the CSS TODO. Add a `.card` rule:
   ```css
   .card {
     background-color: #ffffff;
     padding: 20px;
     margin-bottom: 20px;
     border-radius: 8px;
     border: 1px solid #dddddd;
   }
   ```
3. Now find the HTML sections. Wrap the "About Me" section in a div:
   ```html
   <div class="card">
     <h2>About Me</h2>
     <p>Hi! I'm Alex...</p>
     <img src="https://placehold.co/150x150" alt="...">
   </div>
   ```
4. Do the same for the "My Hobbies" section and the "Links" section
5. Save the file

## Try It

Open the file in your browser. You should see:

- Each section is now inside a white card with rounded corners
- There is space between the text and the card edges (that's padding)
- There is space between each card (that's margin)
- A thin gray border outlines each card

## How to See the Box Model

In Chrome or Firefox, right-click any element and choose "Inspect". In the panel that opens, look for a colorful box diagram — that's the box model! It shows the exact margin, border, padding, and content size.

## Stretch Goal

Try changing the `border-radius` to `50px` on the image to make it circular. Add `padding: 30px` to the body to give the whole page some breathing room.

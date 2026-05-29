# Lesson 5: Layout with Flexbox

**Objective:** Use Flexbox to arrange items side by side, center elements, and create a tag-style layout for hobbies.

## What is Flexbox?

Normally, HTML elements stack on top of each other (one per line). Flexbox lets you arrange items in a row, add space between them, center them, and control wrapping — all without complicated math.

## Key Properties

- `display: flex` — Turns a container into a flex container; its children become flex items
- `align-items: center` — Vertically centers items within the container
- `justify-content: center` — Horizontally centers items
- `gap: 10px` — Adds space between flex items
- `flex-wrap: wrap` — Allows items to wrap to the next line if they don't fit

## How It Works

```
Without Flexbox:          With Flexbox (display: flex):
+--------+               +--------+ +--------+ +--------+
| Item 1 |               | Item 1 | | Item 2 | | Item 3 |
+--------+               +--------+ +--------+ +--------+
+--------+
| Item 2 |
+--------+
+--------+
| Item 3 |
+--------+
```

## Steps

1. Open `starter.html` in your text editor

2. **Create the header layout.** Add the `.header` CSS rule:
   ```css
   .header {
     display: flex;
     align-items: center;
     gap: 20px;
     margin-bottom: 20px;
   }
   ```

3. In the HTML, wrap the `<img>` and `<h1>` inside a `<div class="header">`:
   ```html
   <div class="header">
     <img src="https://placehold.co/80x80" alt="Profile picture">
     <h1>Alex Johnson</h1>
   </div>
   ```

4. **Create the hobby tags layout.** Add the `.hobby-tags` CSS rule:
   ```css
   .hobby-tags {
     display: flex;
     flex-wrap: wrap;
     gap: 10px;
   }
   ```

5. Add the `.tag` rule to style each tag:
   ```css
   .tag {
     background-color: #2c3e50;
     color: #ffffff;
     padding: 8px 16px;
     border-radius: 20px;
     font-size: 14px;
   }
   ```

6. In the HTML, replace the `<ul>` with hobby tag spans:
   ```html
   <div class="hobby-tags">
     <span class="tag">Basketball</span>
     <span class="tag">Science Fiction</span>
     <span class="tag">Web Design</span>
     <span class="tag">Cooking</span>
     <span class="tag">Music</span>
   </div>
   ```

7. Save the file

## Try It

Open the file in your browser. You should see:

- Your profile image and name side by side (centered vertically)
- Hobby tags displayed as colored pills in a horizontal row
- If the window is narrow, the tags wrap to the next line

## Stretch Goal

Try adding `justify-content: center` to the `.header` rule to center your name and photo on the page. Or try `justify-content: space-between` to push them to opposite sides.

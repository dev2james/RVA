# Lesson 3: Intro to CSS

**Objective:** Learn how to style your HTML page using CSS — changing colors, fonts, and backgrounds.

## What is CSS?

CSS (Cascading Style Sheets) controls how your HTML looks. While HTML defines the structure and content, CSS defines the appearance — colors, sizes, spacing, and fonts.

## Key Concepts

- `<style>` — A tag you place inside `<head>` to write CSS rules
- **Selector** — The HTML element you want to style (like `body`, `h1`, `p`)
- **Property** — What you want to change (like `color`, `font-size`)
- **Value** — What you want to change it to (like `red`, `20px`)

## CSS Rule Syntax

```css
selector {
  property: value;
}
```

Example:
```css
h1 {
  color: blue;
}
```

## Steps

1. Open `starter.html` in your text editor
2. Find the TODO comment inside `<head>`
3. Add a `<style>` tag below the comment:
   ```html
   <style>

   </style>
   ```
4. Inside the style tag, add a rule for `body`:
   ```css
   body {
     background-color: #f5f5f5;
     font-family: Arial, sans-serif;
   }
   ```
5. Add a rule for `h1`:
   ```css
   h1 {
     color: #2c3e50;
   }
   ```
6. Add a rule for `h2`:
   ```css
   h2 {
     color: #e74c3c;
   }
   ```
7. Add a rule for `p`:
   ```css
   p {
     color: #333333;
     font-size: 18px;
   }
   ```
8. Save the file

## Try It

Open the file in your browser. You should see:

- A light gray background on the whole page
- Your name in dark blue
- Section headings in red/coral
- Paragraph text in dark gray and slightly larger than before

## Color Values

Colors can be written in different ways:
- **Named colors:** `red`, `blue`, `coral`, `darkblue`
- **Hex codes:** `#ff0000` (red), `#2c3e50` (dark blue)
- Hex codes give you more precise control over exact shades

## Stretch Goal

Try adding a `font-size` to your `h1` (e.g., `font-size: 48px;`) and change the background color to something you like. Experiment with different hex codes — you can search "hex color picker" online to find colors.

# TitleShot

**TitleShot – Pixelperfect Featured Image for Blogs**

Pixel perfect, TailwindUI inspired blog featured image generator.  
Focuses on clean typography, strong hierarchy, and safe sharing on social platforms.

> Note: The full project name is **“TitleShot – Pixelperfect Featured Image for Blogs.”**  
> In this README it is shortened to **TitleShot**.

---
## Demo

https://github.com/user-attachments/assets/e9872189-a266-43be-8121-266aa49d672a


## 1. Overview

TitleShot generates consistent, on brand blog featured images from a blog title.

The generator:

- Creates **16:9** ratio images.
- Uses **clean, modern typography**.
- Makes the **blog title the main focus** of the image.
- Keeps text **inside a safe area** so Facebook and other social previews do not crop it.
- Uses **TailwindUI color palette** with **accessible contrast**.
- Adds consistent **Saifiction** branding and **current date** on every image.

Example blog title:  
`My First Blog`

---

## 2. Layout Rules

Every generated featured image follows the same layout rules.

### 2.1 Aspect ratio and canvas

- Aspect ratio: **16:9**
- Recommended export size:  
  - 1920 x 1080  
  - or 1280 x 720 (for lighter images)
- All elements are positioned relative to this ratio, not a fixed pixel size.

### 2.2 Safe area for Facebook share

To avoid cropping of the title text on Facebook and other social cards:

- A **safe area** is defined inside the canvas.
- Top and bottom margins are larger than the sides.

**Suggested safe area**:

- Left and right: 10 percent padding.
- Top: 12 to 15 percent padding.
- Bottom: 20 to 25 percent padding (to allow space for date and branding).

The blog title must always stay inside this safe rectangle.

### 2.3 Title placement

- Title is the **primary element**.
- Title is centered visually, slightly above the vertical center to keep room for footer elements.
- Alignment:
  - Left aligned or center aligned text.
  - Chosen alignment should be consistent across all generated images.
- Title can wrap to multiple lines:
  - Max line width restricted by safe area.
  - Auto reduces font size if the text is too long.

---

## 3. Branding and Footer Elements

### 3.1 Date imprint (bottom left)

Bottom left of every image shows the **current date**.

Format example:

- `21 Nov, 2025`

Rules:

- Date is always pulled from the current day at generation time.
- Small size, secondary importance.
- Placed inside padding, aligned with left edge of safe area.
- Color has enough contrast with background, but is more subtle than title.

---

## 4. Typography

### 4.1 Font choices

Use clean, modern, sans serif fonts.  
Examples:

- Inter  Display
- Font Weight: 900

**Footer text (date and Saifiction!):**

- Smaller size.
- Regular or medium weight.
- Same family as title for consistency.

### 4.2 Title sizing behavior

The title must be responsive to text length.

Basic rules:

- Define a **maximum font size** for short titles.
- Define a **minimum font size** to keep readability.
- If the title overflows:
  - Reduce font size until the full title fits within safe area.
  - Or, limit to 3 to 4 lines and then shrink accordingly.

---

## 5. Color System and Accessibility

The project uses **TailwindUI / Tailwind CSS color palette**.

### 5.1 Background colors

Use solid or subtle gradient backgrounds from Tailwind palettes, for example:

- `bg-slate-900`
- `bg-slate-800`
- `bg-sky-900`
- `bg-emerald-900`
- `bg-indigo-900`

### 5.2 Text colors

Use high contrast text colors:

- Title:
  - `text-slate-50`
  - or `text-white`
- Date and Saifiction:
  - `text-slate-100`
  - or `text-slate-200`

### 5.3 Accessibility

Contrast should meet **WCAG AA** where possible.

Basic rules:

- Background is dark, text is light.
- Avoid low contrast combinations like `slate-500` on `slate-700`.
- When using gradients, make sure the title sits on the higher contrast section or add a subtle overlay.

Optional:

- Add a semi transparent dark overlay behind the title if the background is complex.

---

## 6. Behavior and Flow

This section describes how the generator behaves from a user point of view.  
You can map it to your actual implementation (web UI, CLI, API, etc).

### 6.1 Basic flow

1. User enters a **blog title**.  
   Example: `My First Blog`.

2. TitleShot picks or receives:
   - Background color or gradient.
   - Typography settings.
   - Output size.

3. TitleShot:
   - Creates a 16:9 canvas.
   - Fills background with chosen color or gradient.
   - Places the title inside safe area, sizes it.
   - Renders:
     - Date on bottom left.

4. TitleShot exports:
   - A PNG or JPEG image.
   - Ready to upload as featured image or used in Open Graph tags.

### 6.2 Facebook share safety

To work well with Facebook and other social media:

- Always preserve **16:9** ratio.
- Keep all text inside safe area.
- Avoid placing important content near edges.
- Use Open Graph tags with this image as `og:image` in the blog.

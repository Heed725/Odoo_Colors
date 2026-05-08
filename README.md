# Odoo Color Palette

A reference sheet for the Odoo brand color variables.

---

## Color Preview

| Color | Hex | Name |
|-------|-----|------|
| ![#1AD3BB](https://readme-swatches.vercel.app/1AD3BB) | `#1AD3BB` | Teal |
| ![#1A6F66](https://readme-swatches.vercel.app/1A6F66) | `#1A6F66` | Dark Teal |
| ![#F86126](https://readme-swatches.vercel.app/F86126) | `#F86126` | Orange |
| ![#FBB945](https://readme-swatches.vercel.app/FBB945) | `#FBB945` | Amber |
| ![#088BF5](https://readme-swatches.vercel.app/088BF5) | `#088BF5` | Blue |
| ![#962B48](https://readme-swatches.vercel.app/962B48) | `#962B48` | Crimson |
| ![#FC868B](https://readme-swatches.vercel.app/FC868B) | `#FC868B` | Rose |
| ![#2EBCFA](https://readme-swatches.vercel.app/2EBCFA) | `#2EBCFA` | Sky Blue |
| ![#51CE5E](https://readme-swatches.vercel.app/51CE5E) | `#51CE5E` | Green |
| ![#985184](https://readme-swatches.vercel.app/985184) | `#985184` | Purple |

---

## Hex Codes

```
#1AD3BB  #1A6F66  #F86126  #FBB945  #088BF5
#962B48  #FC868B  #2EBCFA  #51CE5E  #985184
```

---

## CSS Custom Properties

```css
:root {
  --color-1:  #1AD3BB; /* Teal       */
  --color-2:  #1A6F66; /* Dark Teal  */
  --color-3:  #F86126; /* Orange     */
  --color-4:  #FBB945; /* Amber      */
  --color-5:  #088BF5; /* Blue       */
  --color-6:  #962B48; /* Crimson    */
  --color-7:  #FC868B; /* Rose       */
  --color-8:  #2EBCFA; /* Sky Blue   */
  --color-9:  #51CE5E; /* Green      */
  --color-10: #985184; /* Purple     */
}
```

---

## Usage

Reference any color in your stylesheets using the `var()` function:

```css
.button-primary {
  background-color: var(--color-5); /* Blue */
  color: #fff;
}

.badge-success {
  background-color: var(--color-9); /* Green */
}

.alert-warning {
  background-color: var(--color-4); /* Amber */
}

.tag-teal {
  background-color: var(--color-1); /* Teal */
}
```

---

*Part of the Odoo design system.*

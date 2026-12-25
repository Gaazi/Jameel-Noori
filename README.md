# Jameel Noori Nastaliq (Web Font & CSS)

![npm](https://img.shields.io/badge/npm-jameel--noori-cb3837) ![Format](https://img.shields.io/badge/format-WOFF2-blue) ![Size](https://img.shields.io/badge/size-9.4%20MB-slate) ![RTL](https://img.shields.io/badge/script-Urdu%20%7C%20RTL-10b981)

> **Live Interactive Preview:** Test all 14 Urdu, Arabic & Persian fonts live at **[https://gaazi.github.io/Urdu-Fonts/](https://gaazi.github.io/Urdu-Fonts/)**


Web font package and CDN-ready CSS stylesheet for Jameel Noori Nastaliq (v4) Urdu typography.

> **Note:** Fixed stylesheet bug where `src` previously pointed to Kasheeda instead of `jameel-noori-nastaleeq4.woff2`, and added `font-display: swap`.

## Quick Start (CDN — No Download Needed)

Add this `<link>` inside your HTML `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Gaazi/Jameel-Noori@main/jameel-noori.css">
```

Or import it inside your CSS file:

```css
@import url("https://cdn.jsdelivr.net/gh/Gaazi/Jameel-Noori@main/jameel-noori.css");
```

```bash
npm install jameel-noori
```

## Direct WOFF2 URL

```text
https://cdn.jsdelivr.net/gh/Gaazi/Jameel-Noori@main/fonts/jameel-noori-nastaleeq4.woff2
```

## HTML & CSS Usage Example (RTL)

```html
<p class="urdu-text" lang="ur" dir="rtl">
  خوش آمدید! یہ Jameel Noori Nastaliq ویب فونٹ کا نمونہ ہے۔
</p>
```

```css
.urdu-text {
  font-family: "JameelNooriNastaliq", "Mehr", "Noto Nastaliq Urdu", serif;
  direction: rtl;
  line-height: 2.2;
}
```

## Font Details

| Field | Value |
| :--- | :--- |
| **Font Family** | `JameelNooriNastaliq` |
| **WOFF2 File** | `fonts/jameel-noori-nastaleeq4.woff2` (`9.4 MB`) |
| **CSS File** | `jameel-noori.css` |
| **Loading Strategy** | `font-display: swap` (fast initial render) |
| **Full Font Collection** | [Gaazi/Urdu-Fonts](https://github.com/Gaazi/Urdu-Fonts) |

---

## Need Custom Urdu / Arabic / Persian RTL Help?

Need help adding Nastaliq web fonts, fixing broken RTL layouts, or building a fast bilingual Urdu/Arabic/English website?

- **Fiverr:** [https://www.fiverr.com/gaazi_in](https://www.fiverr.com/gaazi_in) (`@gaazi_in`)
- **LinkedIn:** [Md Ubaidullah](https://www.linkedin.com/in/md-ubaidullah-689109458/)
- **More Urdu Fonts & Projects:** [https://github.com/Gaazi/Urdu-Fonts](https://github.com/Gaazi/Urdu-Fonts) · [@Gaazi](https://github.com/Gaazi)

## Font Credits & Licensing

Original font copyrights belong to their respective creators and foundries. This repository provides web-ready CSS stylesheets and packaging helpers for easier web typography setup. Please verify the original font's license for your intended commercial or redistribution use.

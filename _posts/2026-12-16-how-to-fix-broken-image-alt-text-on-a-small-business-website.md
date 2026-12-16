---
layout: post
title: "How to Fix Broken Image Alt Text on a Small\u2011Business Website (Step\u2011by\u2011Step Guide)"
date: 2026-12-16
---

*Your website’s pictures are not just decoration – they’re part of the content people rely on. If your alt text is missing or inaccurate, you’re leaving visitors who use screen readers or have slow connections out of the loop. This post walks you through the most common problems with image alt text and shows you exactly how to fix them.*

---

## Why Alt Text Matters

Alt text (alternative text) is the short description that a screen reader announces when it encounters an image. It also shows up in search results and is used when an image can’t load. For small‑business sites that rely on local SEO, brand trust, or accessibility compliance, accurate alt text is essential.

If you’re a small‑business owner who manages your own site or works with a freelancer, you may think alt text is a technical detail you can ignore. In reality, it can:

* Improve accessibility for users with visual impairments  
* Reduce the risk of a penalty from search engines if you’re not meeting basic accessibility standards  
* Provide context for images when they can’t be displayed (e.g., on a slow mobile connection)

---

## Common Alt Text Mistakes

1. **Missing Alt Text** – An image tag without an `alt` attribute, or with an empty string (`alt=""`), tells the screen reader that there’s nothing important there, even if the image is critical to understanding the page.
2. **Too Long or Vague** – Describing every detail (“A woman in a red dress standing in front of a sunset”) overwhelms the reader. A concise description of the image’s function or content is best.
3. **Using “Image of…” or “Picture of…”** – These are redundant; the screen reader already knows it’s an image.
4. **Copying Captions from the Image Itself** – If the text on the image is already on the page, you don’t need to repeat it in alt text; you can leave it empty instead.

---

## Step‑by‑Step Fix: From Detection to Correction

### 1. Run a Quick Accessibility Scan  
- Use a free tool such as **WAVE** or **Axe** (available as browser extensions).  
- Look for the icon that indicates “missing alt text.”  
- Save a screenshot of the list; this will be your reference as you edit.

### 2. Open Your CMS or HTML Editor  
- If you’re using WordPress, go to the media library; if it’s a custom site, open the relevant page files.  
- Make a backup before making bulk changes – you don’t want to break the layout.

### 3. Add Descriptive Alt Text  
- For each missing image, decide its purpose on the page:  
  * *Informational:* “Map of local office location.”  
  * *Decorative:* If the image is purely decorative, use an empty alt (`alt=""`) and add `role="presentation"` if your CMS allows it.  
- Keep it under 125 characters; it should read naturally when read aloud.

### 4. Check Image Context  
- If the image appears inside a link, the alt text should reflect the link’s target (e.g., “View our services page”).  
- If the image is a product photo, include the product name and any distinguishing feature (“Red leather jacket – size medium”).

### 5. Update the HTML or Media Settings  
- In WordPress, edit the image in the media library and fill the “Alt Text” field.  
- In static HTML, add the alt attribute directly:  
  ```html
  <img src="hero.jpg" alt="City skyline at sunset">
  ```

### 6. Validate the Fix  
- Re‑run your chosen accessibility tool to confirm all previously flagged images now have alt text.  
- If the tool still flags some images, double‑check that the alt attribute is present and not mistakenly omitted in a nested context (e.g., inside an `<a>` tag).

### 7. Test with a Screen Reader  
- If you have access to a screen reader (NVDA, VoiceOver), open a page with the updated images.  
- Verify that the description spoken matches what you intended.  
- If you can’t test personally, ask a friend or colleague who uses assistive technology to review.

---

## Quick Reference Table

| Image Type | Alt Text Example | When to Leave It Empty |
|------------|------------------|------------------------|
| Product Photo | “Blue cotton t‑shirt – size L” | If the product name is already listed elsewhere on the page and the image is only decorative. |
| Logo | “Company name – homepage logo” | When the logo appears as part of a heading; the heading already conveys the name. |
| Decorative Pattern | `alt=""` | Pure background or design element that conveys no information. |
| Map | “Map of Downtown Office” | When the map is interactive and has its own accessible interface. |

---

## Common Pitfalls to Avoid

| Pitfall | Why It’s Problematic | Quick Fix |
|---------|---------------------|-----------|
| **Repeating “image of”** | Makes the description longer than needed. | Remove the phrase. |
| **Using generic text** | “Picture” or “Photo” gives no context. | Describe the content or purpose. |
| **Not updating alt text when content changes** | The image might still be relevant, but the alt text doesn’t reflect updates. | Review alt text whenever you edit the page. |

---

## How Often Should You Audit?

- **Every major redesign** – A new layout often brings new images.  
- **Quarterly or bi‑annually** – Even small updates (adding a new product) can create new alt text requirements.  
- **After a content refresh** – If you add new text near an image, double‑check that the alt still matches the context.

---

## Final Thoughts

Fixing broken alt text is a low‑effort, high‑impact task for small‑business owners. It ensures your site is welcoming to users with disabilities, improves the overall quality of your content, and reduces the risk of accessibility issues that could lead to legal or reputational problems. By following the steps above, you can audit, correct, and maintain accurate alt text on your website—keeping visitors of all abilities informed and engaged.  

Take a few minutes today to scan your site; the difference it makes will be clear both to your visitors and to your future‑proofing plans.

---

**Get new posts by email**

<form method="post" action="https://kaizenai.duckdns.org/newsletter/join"><input type="email" name="email" placeholder="you@example.com" required> <input type="text" name="website" style="display:none" tabindex="-1" autocomplete="off"> <button type="submit">Subscribe</button></form>


---

**More from us:**

- [# Quick-Start Website Accessibility Checklist for Small Business Owners](https://rohanalakhana.gumroad.com/l/prhdvg)
- [Lead List Builder: Clean, Dedupe, Score and Split Your Business List (Offline Python)](https://rohanalakhana.gumroad.com/l/qimkh)

# What does this do?
This submission fixes the poor text visibility of the demo footer in Light Mode by removing the hardcoded semi-transparent inline white color style (`rgba(255,255,255,0.3)`) and letting it inherit the theme-appropriate color defined in CSS.

# How is it used?
Remove the hardcoded inline `color` style from the paragraph inside the footer, allowing the parent `.demo-footer` class to control the text color responsively:
```html
<footer class="demo-footer">
  <div class="ease-container">
    <p style="margin:0;">
      Built with ❤️ using <strong style="color:var(--ease-color-primary-light);">EaseMotion CSS</strong>
    </p>
  </div>
</footer>
```

# Why is it useful?
It ensures all text elements, including secondary copy in footers, remain accessible and fully visible on both light and dark backgrounds.

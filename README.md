# Shopify Liquid Speed Snippets

Short, copy-ready snippets I use to make Shopify themes load faster. Always test on a duplicate of your theme first, and check the result with PageSpeed Insights before and after.

## 1. Hero image: load it first
The first big image should never be lazy loaded.

```liquid
{{ section.settings.image | image_url: width: 1600 | image_tag:
  loading: 'eager',
  fetchpriority: 'high',
  widths: '800, 1200, 1600',
  sizes: '100vw' }}
```

Use `fetchpriority: 'high'` only on the main image at the top of the page, and only on one image per page. Never use it together with lazy loading.

## 2. Images below the fold: lazy load them
```liquid
{{ product.featured_image | image_url: width: 800 | image_tag:
  loading: 'lazy',
  widths: '400, 600, 800',
  sizes: '(min-width: 750px) 50vw, 100vw' }}
```
`image_tag` adds width and height for you, which helps stop layout jumping. Four to six widths are usually enough.

## 3. Defer a theme script
```html
<script src="{{ 'custom.js' | asset_url }}" defer></script>
```
Test the page after this change. Some scripts need to run early, and deferring them can break features.

## 4. Fonts: show text right away
`font_face` outputs CSS, so place it inside `<style>` tags.

```liquid
<style>
  {{ settings.type_body_font | font_face: font_display: 'swap' }}
</style>
```
Check your theme first. Many themes already load fonts this way, so you may only need to add `font_display: 'swap'` to the existing line.

## 5. Load a third-party widget late
Chat and popup widgets can wait until the page has finished loading.

```html
<script>
  window.addEventListener('load', function () {
    setTimeout(function () {
      var s = document.createElement('script');
      s.src = 'https://example.com/widget.js'; // replace with the widget's real URL
      document.body.appendChild(s);
    }, 3000);
  });
</script>
```

Be careful with this one:
- Do not delay cookie consent banners, payment scripts or anything checkout needs.
- Check tracking and analytics rules before delaying them.
- Apps added through the theme editor's app embeds load by themselves. This snippet does not control them.
- Test that the widget still works after the delay.

## Notes
- Adjust names and settings to match your theme
- Make changes on a theme copy and test before publishing
- Measure with PageSpeed Insights and Lighthouse
- Shopify can change how filters and themes work. Check the current Shopify developer docs before you use a snippet.

## Need help?
Want these applied to your store? [Message me on Upwork](https://www.upwork.com/freelancers/~0146d6116bf5ce755f) and send your store link.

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

## 2. Images below the fold: lazy load them
```liquid
{{ product.featured_image | image_url: width: 800 | image_tag:
  loading: 'lazy',
  widths: '400, 600, 800',
  sizes: '(min-width: 750px) 50vw, 100vw' }}
```
`image_tag` adds width and height for you, which helps stop layout jumping.

## 3. Defer a theme script
```html
<script src="{{ 'custom.js' | asset_url }}" defer></script>
```

## 4. Fonts: show text right away
```liquid
{{ settings.type_body_font | font_face: font_display: 'swap' }}
```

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

## Notes
- Adjust names and settings to match your theme
- Make changes on a theme copy and test before publishing
- Measure with PageSpeed Insights and Lighthouse

## Need help?
Want these applied to your store? [Message me on Upwork](https://www.upwork.com/freelancers/~0146d6116bf5ce755f) and send your store link.

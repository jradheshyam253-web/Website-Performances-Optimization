# Website-Performances-Optimization
# Website Performance Optimization

## 1. Measure before changing anything
Use:
- **Chrome DevTools → Lighthouse** for a baseline
- **Network** panel for download size and blocking requests
- **Performance** panel for long tasks and layout shifts
- **WebPageTest** or **PageSpeed Insights** for real network conditions

Track Core Web Vitals:
- **LCP**: when the main content appears — aim for under 2.5 seconds
- **INP**: how quickly interactions respond — aim for under 200 ms
- **CLS**: visual layout stability — aim for under 0.1

Test mobile and desktop from representative locations and network speeds.

## 2. Optimize initial loading
Reduce and prioritize critical resources.

- Minify HTML, CSS, and JavaScript
- Remove unused CSS and dependencies
- Split JavaScript into route or feature bundles
- Defer nonessential scripts
- Preload important fonts and hero assets
- Inline only truly critical CSS
- Avoid render-blocking styles and scripts
- Set explicit width and height attributes on images and embeds

Example script loading:

```html
<script src="/app.js" defer></script>
```

Prefer `defer` over `async` unless execution order is unimportant.

## 3. Optimize images
Images often dominate page weight.

- Use modern formats such as **AVIF** or **WebP**
- Generate multiple sizes and use `srcset`
- Reserve layout space with width and height
- Lazy-load below-the-fold images
- Compress images without visible quality loss
- Serve images through a CDN

```html
<img
  src="/hero-800.avif"
  srcset="/hero-400.avif 400w,
          /hero-800.avif 800w,
          /hero-1200.avif 1200w"
  sizes="(max-width: 600px) 100vw, 800px"
  width="1200"
  height="675"
  alt="Team collaboration"
  fetchpriority="high"
>
```

## 4. Improve rendering
Reduce layout, style, and JavaScript work.

- Avoid forced synchronous layout measurements
- Batch DOM updates
- Debounce or throttle expensive input handlers
- Use `content-visibility: auto` for long offscreen sections
- Promote frequently animated elements with `transform` and `opacity`
- Avoid animating `width`, `height`, `top`, or `left`

```css
.long-section {
  content-visibility: auto;
  contain-intrinsic-size: 800px;
}
```

## 5. Optimize JavaScript
JavaScript can delay loading and interaction responsiveness.

- Remove unused libraries
- Prefer native browser APIs
- Use dynamic imports for noncritical features
- Move expensive work into a Web Worker
- Avoid large hydration on static pages
- Profile CPU and memory usage

```js
const loadChart = async () => {
  const { Chart } = await import("./chart.js");
  new Chart(document.querySelector("#chart"));
};
```

## 6. Optimize the server
- Enable HTTP compression using Brotli or gzip
- Use HTTP/2 or HTTP/3
- Add caching and ETag headers
- Cache database queries and API responses
- Eliminate unnecessary redirects
- Use connection pooling
- Optimize database indexes and N+1 queries
- Add streaming or server-side caching where useful

Example cache policy for immutable assets:

```text
Cache-Control: public, max-age=31536000, immutable
```

Do not cache personalized or sensitive responses this aggressively.

## 7. Use caching and CDNs
A CDN distributes assets and reduces network latency.

Recommended:
- Cache immutable versioned assets long-term
- Use short TTLs for HTML or frequently changing content
- Use stale-while-revalidate for tolerable freshness delays
- Cache API responses when data permits
- Use service workers only when offline support is valuable

## 8. Optimize fonts
- Use WOFF2
- Include only required character sets and weights
- Preload the main font
- Use `font-display: swap`
- Prefer system fonts when appropriate
- Subset fonts

```css
@font-face {
  font-family: "MyFont";
  src: url("/myfont.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

## 9. Avoid common performance mistakes
- Loading entire icon libraries for a few icons
- Keeping large dependencies on every route
- Unoptimized hero videos or backgrounds
- Excessive third-party analytics and trackers
- Layout shifts caused by unknown image, font, or embed sizes
- Infinite or expensive scroll handlers
- Missing browser and server caching
- Premature optimization without measurement

## Suggested workflow
1. Run Lighthouse and establish a baseline.
2. Identify the largest or slowest resource.
3. Fix one bottleneck.
4. Rebuild and retest.
5. Repeat under mobile and throttled network conditions.
6. Set performance budgets in CI.

Example budgets:
- JavaScript: 200 KB compressed
- Images: 500 KB per page
- LCP: under 2.5 seconds
- INP: under 200 ms
- CLS: under 0.1
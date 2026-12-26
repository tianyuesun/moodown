# MoodOwn

An interactive vision statement by Angela Sun.

It presents three proposed AI-native products (Family, Relationships, Providers) and two modules (Mind 101, Bridge), with simulated concept screens, a shared agent architecture, a map of current skills and gaps, and a two-year engineering roadmap. The site switches between English and Chinese.

## Structure

```
index.html      the page
css/style.css   all styles
js/main.js      scenes, concept screens, architecture, roadmap, language switch
images/og.jpg   preview image shown when the link is shared
favicon.svg     tab icon
404.html        shown for unknown addresses
robots.txt      lets search engines read the page, including its noindex tag
vercel.json     Vercel settings (clean URLs, caching)
```

Plain HTML, CSS and JavaScript. There is no build step and nothing to install. The only outside request is to Google Fonts.

## Update the site

Replace the changed files in this repository, keeping each one in its folder. Vercel redeploys the site automatically.

## Preview locally

Run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Notes

The product concepts are proposed and simulated. No AI model is connected, every person and scenario is synthetic, and nothing on the site offers therapy, diagnosis or medical advice.

The page carries a `noindex` tag, so search engines are asked not to list it. Anyone with the link can still open it.

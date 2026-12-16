# Nova Farms: website framework preview, V5

**This is V5 (2026-12-16): V4 (https://sgen-sites.github.io/novafarms-preview-v4/) plus the points from the client call that V4 did not cover yet.** They are listed in [REFORGE.md](REFORGE.md). V4, V2 (https://sgen-sites.github.io/novafarms-preview/) and V1 (https://sgen-sites.github.io/novafarms-preview-v1/) are unchanged.

A working framework for the next novafarms.com. It keeps the Nova Farms brand exactly as it is (logos, type, colours, photography and messaging) and builds on the existing build at https://sgen-sites.github.io/novafarms-com/, which is untouched. What is new is the content architecture, the navigation, the local and SEO structure, and the motion. The structure follows The Farmacy Westwood (structure only: none of its text, images or branding).

**Preview:** https://sgen-sites.github.io/novafarms-preview-v5/ (120 pages, every page is `noindex`)

| Start here | Link |
|---|---|
| Home (open **Shop** in the header for the menu, and press **Shop now** for the shop panel) | https://sgen-sites.github.io/novafarms-preview-v5/ |
| Careers, with the Framingham hiring event | https://sgen-sites.github.io/novafarms-preview-v5/careers/ |
| Shop by category | https://sgen-sites.github.io/novafarms-preview-v5/shop/ |
| Learn, with its two streams | https://sgen-sites.github.io/novafarms-preview-v5/learn/ |
| A Cannabis Education article | https://sgen-sites.github.io/novafarms-preview-v5/blog/what-consumption-method-is-best-for-me/ |
| A Nova Farms Editorial article | https://sgen-sites.github.io/novafarms-preview-v5/blog/nova-farms-holiday-guide-thanksgiving-deals-hours/ |
| All six stores, with the map | https://sgen-sites.github.io/novafarms-preview-v5/locations/ |
| A store page, with PARK·N·GO explained | https://sgen-sites.github.io/novafarms-preview-v5/locations/attleboro-ma/ |
| A store page with news on its notice board | https://sgen-sites.github.io/novafarms-preview-v5/locations/framingham-ma/ |
| A nearby-community page | https://sgen-sites.github.io/novafarms-preview-v5/visit-us/recreational-cannabis-dispensary-near-lawrence-ma/ |
| First visit guide | https://sgen-sites.github.io/novafarms-preview-v5/visit-us/first-visit/ |
| Our Story | https://sgen-sites.github.io/novafarms-preview-v5/about/ |
| Our Brands | https://sgen-sites.github.io/novafarms-preview-v5/brands/ |

## What is live and what is a demo

- **Shopping:** every Shop button and category link opens that store's live menu on novafarms.com. The preview itself takes no orders and shows no prices or stock.
- **Store choice:** pick a store once, in the header, the Shop menu or the bar at the bottom of a phone screen. The preview remembers it in your browser, and the menus, deals, directions and call button follow it.
- **Deals:** the store deals were read from the live store pages on 2026-12-16. They do not update by themselves in the preview, so a deal can still show after its last day.
- **Top brands:** a placeholder list, until Nova Farms' retail team names the brands that sell best in each store.
- **Links to the live menu:** they open a new tab here, so the preview stays open. On novafarms.com the same links stay in the same tab.
- **Job applications:** the form on /careers/ checks the answers but sends nothing.
- **Maps:** store maps are Google Maps embeds. The Canva flyers are gone; their wording is now live text on the page.
- **Labels:** content still waiting for Nova Farms is marked "Pending client approval" or "Pending confirmation". New general education (the category guides, the glossary, the first visit guide and the state rules summary) is marked "Draft · pending review" until it has had a factual, medical and regulatory review.

## Content

- Every page of the live site's sitemap (98) and of the existing build (99) keeps its address, so no redirects are needed. 21 pages are new. `URL-MAP.csv` lists all 120.
- Text comes from the live site, the existing build and the official brand package. Nothing about the company, its farms, staff, products, prices or deals was invented.
- Photos are Nova Farms' own. The depth layers (the farmer in the home hero, the gulls) are cut from official photos, and one official wall-art photo was cut from its background with fal's BiRefNet. The product-category objects, sky video and wall graphics come from the existing build. No new scenes were generated.

## Technology

Static pages with no framework and no third-party scripts. The only outside content is the Google Maps embeds and the links to the live store menus. All text and links are in the HTML, so every page reads and can be crawled without script (checked with script turned off). The script opens the header menus and adds the store memory, filters and motion; motion stays off for visitors who ask for reduced motion. Fonts are the brand's Helvetica Neue LT Std Extended and Gill Sans, served from this repository as in the existing build.

`REFORGE.md` records what changed, what was kept, the checks that were run and the items to confirm with Nova Farms.

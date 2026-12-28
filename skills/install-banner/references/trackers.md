---
title: Tags and pixels with Cookie Compliance
description: How Cookie Compliance holds GA4, Google Ads, Meta Pixel, Hotjar, Microsoft Clarity, LinkedIn Insight Tag, TikTok Pixel and Matomo until the visitor chooses, and how to add each tag below the banner snippet.
kind: guide
last_verified: 2026-12-01
---

# Tags and pixels with Cookie Compliance

**In short:** add each tag below the Cookie Compliance snippet in the same `<head>`, exactly as its vendor gives it to you. Tags the banner recognises wait for the visitor's choice, in regions whose rule requires consent first. For a tag it does not recognise, add your own pattern in Autoblocking, or mark the script.

## You need

- A Cookie Compliance AppID and the live snippet from MCP `install.getSnippet` or dashboard **Integrations → Manual Integration** (a new app uses `/v2/hu-banner.min.js`; an existing app keeps the URL in that snippet). A domain added in the dashboard is published automatically; if the status check still says the app is not published yet, or after later edits, click **Save** on Configuration, then **Publish** in the review window, then copy the snippet. A snippet copied before publishing must be copied again. No account yet? [Sign up](https://app.hu-manity.co/#/register?enable-free=true&discount=JOIN-40D&utm_source=agent-manual&utm_medium=docs&utm_content=cookbook-trackers) (free plan, no card); with MCP, call `help.startSignup`.
- The Cookie Compliance snippet already installed as the first script in the page `<head>` (see [plain-html](plain-html.md) or the guide for your platform).
- Edit access to the place your tags are added: the same template, theme or head field as the snippet.

## How each tag is held

Both banner engines recognise the tags below by the address of the script file. In regions whose rule requires consent first, a recognised tag waits until the visitor allows its category: 1 Basic Operations, 2 Content Personalisation, 3 Site Optimisation, 4 Ad Personalisation. The category shown is the built-in default. You can file any tag under a different category with your own Autoblocking pattern or a `data-hu-category` mark.

| Tracker | Recognised by the built-in list | Default category | How to add it |
|---|---|---|---|
| [GA4 (gtag)](ga4.md) | Yes: the `googletagmanager.com` loader, `gtag/js` or `gtm.js` | 2 | Paste Google's snippet below the banner snippet, unchanged. |
| [Google Ads](google-ads.md) | Yes: the same `googletagmanager.com` loader, and the `googleadservices.com/pagead/conversion` files (`conversion.js`, `conversion_async`) and `googlesyndication.com/pagead/managed` | 2 for the loader, 4 for the conversion and managed files | Paste the Ads tag below the banner snippet, unchanged. |
| [Meta Pixel](meta-pixel.md) | Yes: `connect.facebook.net` (`fbevents.js`) | 4 | Paste the Pixel code below the banner snippet. The whole inline block is held, because it names that address. |
| [Hotjar](hotjar.md) | Yes: `static.hotjar.com` and `script.hotjar.com` | 3 | Paste the Hotjar snippet below the banner snippet. The whole inline block is held, because it names that address. |
| [Microsoft Clarity](microsoft-clarity.md) | Yes: `clarity.ms/tag/` and `/clarity.js` | 4 | Paste the Clarity snippet below the banner snippet. The whole inline block is held, because it names that address. |
| [LinkedIn Insight Tag](linkedin-insight.md) | Yes: the `insight.min.js` loader (`lms-analytics/insight.min.js`) | 3 | Paste the Insight Tag below the banner snippet, in `<head>` or where LinkedIn places it. The whole inline block is held, because it names that address. |
| TikTok Pixel | Yes: `analytics.tiktok.com` | 4 | Paste the Pixel code below the banner snippet. The whole inline block is held, because it names that address. |
| [Matomo](matomo.md) | Yes, for a script file named `matomo.js` (self-hosted or Matomo Cloud) | 3 | Load `matomo.js` with a normal `<script src>` below the banner snippet. Matomo's standard inline snippet builds the file name in pieces, so mark it: `class="hu-block" data-hu-category="3"`. |

A tracker file with a different name (for example `piwik.js`, or a Matomo Tag Manager container) is yours to name: add its address as your own pattern in Autoblocking, or mark the script, as in the next section.

### Marking a script yourself

To choose the category of any script, inline or external, add `class="hu-block"` and `data-hu-category` with the category number (1 to 4) or its name:

```html
<script class="hu-block" data-hu-category="3">
  /* the tag's own inline code */
</script>
```

`data-hu-category` on its own is enough to mark a script; `hu-block` on its own marks it as category 2. A script marked `data-hu-category="1"` is essential and runs straight away. `data-hu-category` takes a number or a name, on both banner engines: `1` or `essential` (Basic Operations), `2` or `functional` (Content Personalisation), `3` or `analytics` (Site Optimisation), `4` or `marketing` (Ad Personalisation). Names are not case-sensitive. Use only these numbers and names; any other value is treated as category 2. On the New banner, a script the page adds in code and marks this way is held even when no built-in pattern names its address, in a region whose rule requires consent first. Not yet browser-verified: the name form on a live page, and that added-in-code hold.

### Statistics purpose (New engine)

On the New engine, a Professional site with **A different rule for each place** on and **Who sets the rules** set to **Manual** can tick the United Kingdom under **Stats** (Configuration → Laws → Countries). For a visitor there, a script marked `data-hu-purpose="stats"` together with the analytics category may run before they choose, until they object. The notice is on screen. The banner shows **Statistics only** (standard and compact) and a Statistics row in Customize only when the purpose applies: the place is ticked, the visitor is there, and Opt-in (Ask first) does not win. If the United Kingdom is also Opt-in (Ask first), Opt-in (Ask first) wins, the scripts wait, and that button is not offered. Managed, Classic, region rules off, and Free do not offer this. The WordPress plugin does not show the list. The owner chooses what to mark, and marks only tools that count how the site is used. Session-replay and recording tools stay in Analytics without the mark. If the install uses a prefix other than `hu`, use that prefix in both attributes. Not yet browser-verified. This is what the banner can do.

## Where it goes

1. Keep the Cookie Compliance snippet as the first script in `<head>`.
2. Put each tag **below** it, in the same `<head>` (or wherever the vendor places it, as long as it is below the banner snippet), as the vendor gives it to you:

   ```html
   <head>
     <!-- Cookie Compliance: first script on the page -->
     <script>var huOptions = { "appID": "YOUR_APP_ID", "currentLanguage": "en", "blocking": true, "globalCookie": false };</script>
     <script src="https://cdn.hu-manity.co/v2/hu-banner.min.js" type="text/javascript" charset="utf-8"></script>

     <!-- your tags stay below it -->
     <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXX"></script>
   </head>
   ```

3. Or fire the tags through Google Tag Manager and gate them with consent triggers (both engines). On the New engine, recognised tags that GTM fires are also held where the region requires consent first. See [gtm](gtm.md) for placing the banner above the container.

## What the order controls

The banner holds recognised trackers that load after it until the visitor chooses, in regions whose rule requires consent first. A script placed above the snippet runs straight away, and a script you mark `data-hu-category="1"` is treated as essential. What runs before consent is your decision, so keep analytics and pixels below the snippet.

## Confirm the result

Use a private window. In the page source the banner snippet comes first in `<head>` and your tags come after it. Then open the browser's Application → Cookies panel before choosing anything: no tracking cookies (for example `_ga`, `_gcl_au`, `_fbp`) appear in a region whose rule requires consent first. After Allow, the tags start and their cookies appear. A held tag shows `type="javascript/blocked"` in the Elements panel until the visitor chooses.

Test from a region your strictest rule covers (for example the EU), or confirm region rules are off. The browser checks are in [plain-html](plain-html.md#confirm-the-result), and the full procedure is [verify-install](https://manual.hu-manity.co/skills/verify-install/SKILL.md).

## Gotchas

- **A tracker that is not on the list.** Add your own pattern in Autoblocking, or mark the script with `data-hu-category` as above. In Autoblocking, **Add Provider** creates your own provider with its own URL patterns and a category, on Free and Professional plans. Some built-in providers have a fixed category. A provider in category 2, 3 or 4 is then held like the tags in the table, in regions whose rule requires consent first; category 1 runs straight away (see below). Not yet browser-verified: Add Provider and the category choice on a Free plan.
- **Tags added by a tag manager.** Gate them with consent triggers in the tag manager (both engines). On the New engine, recognised tags that Google Tag Manager fires are also held where the region requires consent first.
- **Google, Meta or Microsoft Consent Mode on.** With Google Consent Mode on, Tag Manager (`gtm.js`) and the Google tag (`gtag/js`) load before the visitor's choice on both engines, with Consent Mode defaults denying `ad_storage`, `analytics_storage`, `ad_user_data` and `ad_personalization` where the region requires consent first. On the New engine this applies when Cookie Compliance's snippet comes first in the page head, the standard GTM snippet or `gtag/js` file and the default dataLayer are used, and **Block trackers added by other scripts** is on; otherwise the loaders stay held until their category is accepted, where the region requires consent first. With Meta or Microsoft Consent Mode on, Classic loads `connect.facebook.net` and the UET loader (and Clarity, when its option is on) straight away with a denied signal; the New engine keeps them held until their category is accepted, where the region requires consent first. Judge the result by the cookies, as in [verify-install](https://manual.hu-manity.co/skills/verify-install/SKILL.md).
- **Essential is your choice.** Marking a tag `data-hu-category="1"` (or `"essential"`) lets it run before consent. The same holds in Autoblocking: a provider set to 1 Basic Operations is not held, and the dashboard shows a warning when you choose that category. Mark only tags your site needs to work, and decide each one on purpose.
- **Held scripts may still download.** The file can download while it is held; it does not run until the visitor chooses.

## More help

- [Where to put the Cookie Compliance snippet](https://cookie-compliance.co/documentation/where-to-put-the-consent-snippet/): the placement rule, for the site owner.
- [Google Consent Mode](https://cookie-compliance.co/documentation/google-consent-mode/): how the banner signals consent to Google tags.

# Peakador – Homepage Demo

A design prototype of the new homepage for **Peakador** (peakador.com.bd), a Bangladeshi online store for everyday essentials.

- One self-contained `index.html` (HTML + CSS + JS, no build step). It is responsive for desktop, tablet and mobile.
- **Demo controls** (bottom-left of the page):
  - **Marketplace mode** previews the future multi-vendor UI: seller names on cards, a Top Stores section and seller sign-up. Every multi-vendor element has the `mp-only` class and stays hidden unless `<body class="mp">` is set.
  - **বাংলা** switches the key labels to Bangla.
- Product names, prices, ratings and the "recently ordered" feed are **sample data**. Photos come from Unsplash (free licence) and are for the demo only.
- Next step: convert the page into Blade partials for the store's Laravel theme.

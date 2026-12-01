CONSUMER ALERT SITE

Hosting
  GitHub:  https://github.com/gabrieljosesc/mehman  (branch main)
  Vercel:  deploys automatically on every push to main.
  Primary domain:  https://www.mehmanshamiyev.com
  Redirects to it: mehmanshamiyev.com, mehmanshamiyev.ca, www.mehmanshamiyev.ca

Files
  index.html                 The alert page (home page)
  vetting-contractors.html   Guide: checking a contractor before hiring
  protecting-your-home.html  Guide: securing valuables during a visit
  reporting-misconduct.html  Guide: reporting theft to the authorities
  style.css                  Shared stylesheet
  photo.png                  Photo shown on the alert page
  sitemap.xml                List of pages for Google
  robots.txt                 Tells search engines they may index the site

Changing the primary domain
  The canonical links, social tags, sitemap, and robots file all use
  https://www.mehmanshamiyev.com. If the primary domain ever changes,
  run this from the project folder in PowerShell with the new domain,
  then commit and push:

    Get-ChildItem *.html,sitemap.xml,robots.txt | ForEach-Object { (Get-Content $_ -Raw) -replace 'https://www.mehmanshamiyev.com', 'https://NEW-DOMAIN' | Set-Content $_ -Encoding utf8 -NoNewline }

Previewing locally
  Double-click index.html, or run from the project folder:
    python -m http.server 8765
  then open http://localhost:8765

After uploading (getting it into Google)
  1. Open https://search.google.com/search-console and add the domain.
  2. Verify ownership using the DNS record or HTML file method it offers.
  3. Under "Sitemaps", submit  https://<your domain>/sitemap.xml
  4. Under "URL inspection", paste the home page URL and click
     "Request indexing". Repeat for the three guide pages.
  5. Check back after a few days. Typical time to first appearance is
     2 to 14 days; a stable position takes several weeks.

Helping the page rank for the business name
  - Links from other sites to the alert page are the strongest signal.
    Posts on local community groups, neighbourhood forums, or consumer
    review sites that link to the page will help. Keep every post
    truthful and first-hand.
  - Mentioning the business's own website address on the alert page as
    plain text (not a link) lets searches for that address match the
    page. Add it to the "Associated business name" block if you have it.
  - Do not add a clickable link to the business's own site. That passes
    ranking credit to them.

Changing the photo
  Replace photo.png with a new image of the same name.

Keep on file
  Police reports, receipts, messages, or statements that support the
  concerns on the alert page. Hosting providers and Google accept
  complaints, and evidence is what answers them.

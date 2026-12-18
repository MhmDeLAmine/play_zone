NEON DRIFT - your own website with Google ads
1. Host this folder as a static site (Cloudflare Pages, Netlify, GitHub Pages...). index.html must be at the root.
2. Apply for AdSense / Google H5 Games Ads and wait for approval. Your site needs real content and a privacy policy (privacy.html is a template: fill it in).
3. In index.html replace ca-pub-XXXXXXXXXXXXXXXX (two places) with your publisher ID.
4. Keep data-adbreak-test="on" while testing. Remove it only when Google approves your site for live ads.
5. Add the ads.txt file Google gives you at the site root.
Game: 12 campaign stages (finish line, 3 stars, 6 visual worlds, trucks, barriers, crosswind), endless mode,
coins on the road, a garage with 8 buyable cars (in-game coins only, no real-money purchases), pause, English and Arabic.
Ads: midgame ad when starting the next stage or retrying (about every second time), rewarded video for CONTINUE after a crash
and for +150 coins in the garage. Rewarded ads are always optional.
Add ?adtest=1 to the URL on a build without any ad SDK to preview the ad flow with a fake 2 second ad.

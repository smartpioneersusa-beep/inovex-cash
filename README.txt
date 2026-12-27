INOVEX Cash Control — portal for https://cash.inovex-group.com

This small static site is the front door of Cash Control. It sends staff to the secured system
(Google Apps Script web app owned by info@inovex-group.com, sign-in with the INOVEX Hub or a company Google account).
The Hub opens this page with ?hubticket=…, which is passed on to the system.
No data is stored here.

Files: index.html (portal page, English/Arabic), config.js (system address), manifest + icons (install as app),
CNAME (cash.inovex-group.com), 404.html, _headers.

To point the portal at a new deployment later, edit config.js only.
Hosting: GitHub Pages (repo inovex-cash) with custom domain cash.inovex-group.com (file CNAME).
DNS (Squarespace → Domains → inovex-group.com → DNS → Custom records):  CNAME · Host: cash · Data: smartpioneersusa-beep.github.io

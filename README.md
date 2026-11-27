# PCC BES – RIS receiver page

The page receivers open from their Requisition and Issue Slip link. The Issued by and Noted by people also register their signature on it, from the link BES emails them.

- `index.html` – the page (version bes-5). Its one setting is the `API` line (the RIS web app URL ending in /exec).
- `heic-to.js` – converts iPhone HEIC photos on the phone (heic-to 1.6.5, see LICENSE-heic-to). Kept here so nothing is loaded from another website.

No slips, names, signatures or keys are stored here; the page only talks to the RIS web app.

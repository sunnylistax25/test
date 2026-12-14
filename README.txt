BONNY & SERIN — INVITATION WEBSITE

To update an existing copy from the supplied BnS project, replace index.html,
styles.css and app.js. The supplied countdown files, invitation settings,
and assets are also included so this folder can be served as a complete site.
Keep the existing Git repository when copying files into a Git checkout.

Envelope startup
The HTML includes small copies of the flap and seal images. They appear together
while the original artwork loads. The full-size images replace them all at once
when ready. A full-size image failure leaves the embedded cover in place.
The right flap fades out as it approaches its hinge edge.

If you replace any flap or seal artwork in future, the embedded preview copies
in index.html should be refreshed to match.

Editing
- invitation.js controls names, date, time zone, and venue text.
- index.html controls the family wording and venue link.
- styles.css controls cover text, card positioning, arch layout, and artwork.
  Adjust --names-width and --name-gap in .card .embossed-art for page two.
- app.js contains the opening, page hold, and scrolling timings.
- wedding-countdown.css and wedding-countdown.js control the live countdown.

Test the published invitation in a private browser tab to load fresh assets.

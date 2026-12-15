# badgekassen-badges

Badgebildene til Badges-vitrinen på https://steam-badges.vercel.app/badges, publisert av `scripts/publish-badges.js` i steam-badges. Ikke rediger her: repoet erstattes ved hver publisering.

- `badges/<appid>.webp` – spillets seks badger side om side (nivå 1–5 og folie; tom rute når et nivå mangler), 256 × 256 px per rute for spillene i lista og 192 for resten. Kilde: Steams badgebilder via SteamCardExchange, forstørret med Lanczos (pikselkunst: nærmeste nabo).
- `badges/m/<appid>.avif` – de samme seks badgene i 96 × 96 px per rute (AVIF), til rutenettet og ønskelista. Laget av `scripts/badge-mini.js` fra stripen over; `badges/m/_src.json` sier hvilken utgave hvert bilde er laget fra.
- `badges/_index.json` – manifestet: nivåene, snittfarge og fargegrupper per badge, rutestørrelse og dato.

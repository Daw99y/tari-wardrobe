# tari-wardrobe

Item art for [tari](https://github.com/Daw99y/tari), served over GitHub Pages.

Nothing here is written by hand. `node scripts/doll-items.mjs` in the tari
repo converts it out of a local 1.12 client, and `node scripts/doll-publish.mjs`
pushes it here. Edit either of those, not this.

The art lives in a repo of its own because tari deploys on Vercel, and Vercel
fails a build above 15,000 source files. Together the two are 16,712.

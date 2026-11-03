# tiktokbio — WhatsApp landing page

A single-file landing page that sits between the TikTok bio and the two WhatsApp
destinations. Plain HTML/CSS/JS + three.js (CDN, no build step).

## Run it locally

The 3D butterfly is a `.glb`, so the page must be served over HTTP:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Markup, styles and the three.js scene in one file |
| `Assets/Background.jpeg` | Full-bleed paper-cut backdrop |
| `Assets/top.png` | Floral/lantern arch across the top |
| `Assets/Left.png` | Angled foliage, back depth layer |
| `Assets/right.png` | Right edge foliage |
| `Assets/bottom.png` | Flowers along the bottom |
| `Assets/animated_flying_fluttering_butterfly_loop_v2.0.glb` | Rigged butterfly (clips: `hover`, `idle`, `take_off_and_land`) |

The `3dwebsite/` folder is the imported reference project — not used by this page.

## The two links

Both live in `index.html`, in the two `<a class="door__link" href="...">` tags:

- Group chat — `https://chat.whatsapp.com/...`
- Channel — `https://whatsapp.com/channel/...`

## Butterfly route

`GROUP CHAT button → up to a leaf → CHANNEL button → out of frame → back to a leaf → repeat`

The sequence is the `SEQ` array in the module script. Each entry is either
`{ kind: 'hold', at: 'doorA' | 'doorB' | 'leafA' | 'leafC' | 'out', dur }` or
`{ kind: 'fly', to: ..., dur }`. Landing points are `doorA` / `doorB`
(button tops) and `leafA` / `leafC` (points inside the top arch).

## Deploy

Static site — GitHub Pages, Netlify, Vercel or Cloudflare Pages. Upload
`index.html` and `Assets/` together and keep the folder names.

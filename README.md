# Raquel Teruel: Spanish lessons

The website of Raquel Teruel, a Spanish teacher (ELE) and official DELE examiner.

- Test address: https://rachel.geiser.cloud
- Plain static HTML and CSS, served by GitHub Pages from `main`. There is no build step. Self-hosted Umami counts visits without cookies.
- English lives at `index.html`, Spanish at `es/index.html`. The legal page is `legal.html` / `es/legal.html`.

## Test phase

Three designs are online so Raquel can pick one:

| Option | Look | Address |
|---|---|---|
| 1 | Cuaderno cálido: cream, terracotta, handwritten name, polaroid | https://rachel.geiser.cloud/ |
| 2 | Elegancia sobria: near black and white, classic serif | https://rachel.geiser.cloud/opcion-2/ |
| 3 | Mediterráneo luminoso: sand, sea blue, coral | https://rachel.geiser.cloud/opcion-3/ |

Once she picks, the chosen design moves to the root and the other two are deleted. Every page carries `noindex` and `robots.txt` blocks crawlers until launch.

## Before launch

- Her logo, photo, prices, booking link (Cal.com), payment links (Stripe) and contact channel.
- The legal notice: full name, NIF, address and email (LSSI art. 10).
- Absolute `hreflang` URLs on her own domain, remove `noindex` and the `robots.txt` block, and update `CNAME`.

## Editing

To change a text or a price, edit the HTML and push to `main`. The site updates in about a minute. Prices appear once per language page: change both `index.html` and `es/index.html`.

## Apoya este proyecto

**Publicidad.** Los enlaces de alojamiento de abajo son enlaces de afiliado: si te registras con ellos, el autor recibe una comisión sin coste extra para ti.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): 20 % de descuento en tu primer plan.
- [Railway](https://railway.com?referralCode=QfZlHJ): 20 $ de crédito inicial.

Todas las ofertas de afiliado y las formas de apoyar a GeiserX están en [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) es un panel autoalojado que ejecuta aplicaciones de ingresos pasivos en el hardware que ya tienes. Lo que gana depende de tu país, tu proveedor de internet y tu hardware. Sus enlaces de registro son enlaces de referido que también apoyan estos proyectos.

Una estrella en GitHub ayuda a que otras personas encuentren el proyecto. También puedes apoyar el trabajo en [GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) o [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

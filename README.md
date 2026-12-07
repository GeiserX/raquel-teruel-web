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

## Herramientas y descuentos útiles

Si quieres alojar una web pequeña como esta en tu propio servidor, esto te puede servir:

- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — un servidor privado para alojar tu web con tu propio dominio; hasta un 20 % de descuento en tu primer plan de 12 meses o más (código `ZETQINFOOMAB`).
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — otro proyecto del mismo autor: un panel autoalojado que pone a trabajar el hardware que tienes parado en casa.
- Más herramientas y descuentos de los proyectos de GeiserX: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Algunos enlaces anteriores pueden ser enlaces de afiliado: si los usas, el autor puede recibir una pequeña comisión sin coste extra para ti, lo que ayuda a mantener este proyecto. Apoyo directo: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

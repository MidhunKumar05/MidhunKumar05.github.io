# midhunkumar05.github.io

GitHub Pages site. The root `index.html` is Midhun Kumar's personal site, laid out as order dockets: one static HTML file with inline CSS and an embedded font (Archivo, SIL OFL 1.1), no JavaScript and no build step.

`eunomia/install.sh` is the old Eunomia installer, kept so existing `curl -fsSL https://midhunkumar05.github.io/eunomia/install.sh | bash` commands keep working. Eunomia is now [Cupel](https://github.com/Cashara-io/cupel); its page lives at https://paperlesslabs.ai/cupel.

`homelab/` is a launcher page for the self-hosted apps on the home k3s cluster (links to https://*.midhun.qzz.io, all behind Google SSO), served at https://midhunkumar05.github.io/homelab/.

`index.yaml` and `charts/` are a Helm chart repository (discordbot) served from the site root.

<div align="center">

# Prominence II · Estado del servidor

Panel web en vivo del servidor de Minecraft **Prominence II: Hasturian Era** y del servidor de minijuegos: estado de cada instancia, jugadores conectados, rankings semanales y actividad reciente del mundo.

[![Demo en vivo](https://img.shields.io/badge/Demo_en_vivo-danix29.github.io%2Fprominence2--dashboard-10B981?style=for-the-badge)](https://danix29.github.io/prominence2-dashboard/)
[![HTML/JS](https://img.shields.io/badge/Stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](index.html)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)](https://danix29.github.io/prominence2-dashboard/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## Captura

![Panel de estado de Prominence II](docs/screenshot.png)

## Cómo funciona

- Sitio estático sin dependencias ni paso de compilación (`index.html`, `data.json`, `icon.png`, `.nojekyll`).
- Un script automatizado en el propio servidor de Minecraft regenera y publica **`data.json`** periódicamente con el estado en vivo, la lista de jugadores y las estadísticas semanales.
- GitHub Pages sirve la página actualizada al instante sin necesidad de backend propio expuesto a internet.

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).

<div align="center">

<img src="docs/hero-banner.png" alt="Prominence II · Server Dashboard" width="100%" />

<br /><br />

[![Demo en vivo](https://img.shields.io/badge/Demo_en_vivo-danix29.github.io%2Fprominence2--dashboard-F59E0B?style=for-the-badge&labelColor=090712)](https://danix29.github.io/prominence2-dashboard/)
[![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-10B981?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=090712)](https://danix29.github.io/prominence2-dashboard/)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge&labelColor=090712)](LICENSE)

<p>
  <img src="https://img.shields.io/badge/Stack-HTML_%C2%B7_CSS_%C2%B7_Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="HTML CSS JS" />
  <img src="https://img.shields.io/badge/Build_Step-None-10B981?style=flat-square" alt="No build step" />
  <img src="https://img.shields.io/badge/Data-data.json_auto--sync-8B5CF6?style=flat-square" alt="data.json" />
</p>

</div>

---

## 📸 Captura del panel real

<div align="center">
  <img src="docs/screenshot.png" alt="Panel de estado en vivo de Prominence II: Hasturian Era" width="100%" />
  <br />
  <sub>Estado de servidores, dirección con botón de copia rápida y rankings semanales en vivo</sub>
</div>

---

## 🔄 Cómo se actualiza

```mermaid
flowchart LR
    MC["Servidor Minecraft<br/>Prominence II + Minijuegos"] --> S["Script de sincronización"]
    S --> JSON["data.json<br/>(estado, jugadores, rankings)"]
    JSON --> GH["GitHub Pages<br/>(index.html estático)"]
```

- Sitio estático sin dependencias ni compilación (`index.html`, `data.json`, `icon.png`, `.nojekyll`).
- El propio servidor publica periódicamente `data.json` con los datos actualizados, evitando exponer un backend web adicional a internet.

## 📄 Licencia

Distribuido bajo la licencia **[MIT](LICENSE)**.

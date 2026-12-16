<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-light.png">
  <img alt="Tantu — one open-source loom, weaving many products" src="assets/banner-light.png" width="100%">
</picture>

<p align="center">
  <a href="https://tantu.dev"><b>Website</b></a> ·
  <a href="https://docs.tantu.dev"><b>Docs</b></a> ·
  <a href="https://github.com/orgs/tantu-dev/discussions"><b>Discussions</b></a> ·
  <a href="#-contribute"><b>Contribute</b></a>
</p>

<br>

**Tantu** (तन्तु, *“thread”*) is the home of a growing family of open-source products. Each product has its own name, home and community. Tantu is the loom that holds them together.

> *A loom doesn’t become the cloth. It makes many cloths possible.*

<br>

## 🧵 Products

<table>
  <tr>
    <td width="88" align="center"><a href="https://sutra.dev"><img src="assets/sutra.svg" width="56" alt="Sutra logo"></a></td>
    <td>
      <b><a href="https://sutra.dev">Sutra</a></b> &nbsp;<code>सूत्र</code> &nbsp;<sub><i>sūtra — thread · aphorism</i></sub><br>
      High-performance, minimalist HTTP framework for <b>Go</b>. Concise like an aphorism, strong like a thread.<br>
      <sub>🟠 In development · Go · MIT · <a href="https://github.com/tantu-dev/sutra">Source</a> · <a href="https://docs.tantu.dev/sutra">Docs</a></sub>
    </td>
  </tr>
  <tr>
    <td width="88" align="center"><a href="https://vastra.dev"><img src="assets/vastra.svg" width="56" alt="Vastra logo"></a></td>
    <td>
      <b><a href="https://vastra.dev">Vastra</a></b> &nbsp;<code>वस्त्र</code> &nbsp;<sub><i>vastra — cloth · woven fabric</i></sub><br>
      Full-stack framework: <b>React</b> on the front, <b>Go</b> on the back, woven on Sutra. Typed end to end.<br>
      <sub>🟠 In development · Go + React · MIT · <a href="https://github.com/tantu-dev/vastra">Source</a> · <a href="https://docs.tantu.dev/vastra">Docs</a></sub>
    </td>
  </tr>
  <tr>
    <td width="88" align="center"><sub>＋</sub></td>
    <td>
      <b>The next thread is on the loom.</b><br>
      New products join the family as they’re ready, in new categories too. <a href="https://github.com/orgs/tantu-dev/discussions">Propose one →</a>
    </td>
  </tr>
</table>

<br>

## ⚡ A taste

```go
// Sutra: a web server in one sūtra
package main

import (
    "net/http"
    "github.com/tantu-dev/sutra"
)

func main() {
    s := sutra.New()

    s.GET("/users/:id", func(c sutra.Context) error {
        return c.JSON(http.StatusOK, map[string]any{"id": c.Param("id")})
    })

    s.Start(":8080")
}
```

<br>

## 🪔 What we share

Every Tantu product follows the same four principles.

| | Principle | |
|:-:|---|---|
| **मु** | **Open by default.** Code, roadmaps and decisions happen in public. | <sub>*mukta* · free</sub> |
| **स** | **Simple first.** Small, focused products you can hold in your head. | <sub>*sarala* · simple</sub> |
| **दृ** | **Built to last.** Careful versioning and stable releases, long term. | <sub>*dṛḍha* · steadfast</sub> |
| **सं** | **Community-woven.** Contributors are co-authors of what we build next. | <sub>*saṅgha* · community</sub> |

<br>

## 🛕 How we build

Like a temple raised from a plan drawn on the ground, every product goes up layer by layer:

**Vāstu** plan in the open → **Sūtra** set the axis → **Jagatī** lay the foundation (tests, CI, versioning) → **Stambha** raise composable pillars → **Śikhara** build upward, reviewed tier by tier → **Kalaśa** crown & release on its own domain.

<br>

## 🤝 Contribute

Contributors from anywhere are welcome. Pick the thread you like:

- 🐛 **Report or fix** an issue in any product repository
- 💡 **Propose** a feature or a whole new product in [Discussions](https://github.com/orgs/tantu-dev/discussions)
- 📖 **Improve the docs** at [docs.tantu.dev](https://docs.tantu.dev)
- ⭐ **Star** the repositories you find useful. It helps others find them

Every product is MIT licensed.

<br>

<p align="center">
  <img src="assets/tantu.svg" width="36" alt="Tantu"><br>
  <sub><b>तन्तुना वस्त्रम्</b> · <i>thread by thread, cloth is made</i></sub><br>
  <sub><a href="https://tantu.dev">tantu.dev</a></sub>
</p>

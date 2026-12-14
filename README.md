# Manual tècnic de CI/CD amb GitHub (nivell 1r GS Informàtica)

Pensat perquè l’alumnat **entengui i posi en marxa** un flux bàsic de **CI/CD** amb **GitHub** i **GitHub Actions**, sobre un projecte web senzill. Inclou un exemple **pas a pas** i bones pràctiques mínimes.

---

## 0) Què és CI/CD (en 2 minuts)

* **CI (Integració Contínua):** comprovo automàticament que el codi compila, passa *linters* i tests cada vegada que faig *push* o obro un *pull request*.
* **CD (Desplegament Contínu):** si tot va bé, el codi es desplega automàticament a un entorn (p. ex. **GitHub Pages**) sense passos manuals.

```
Dev → Push/PR → (CI) Lint+Tests+Build → (CD) Deploy → Web en línia
```
![CI](https://github.com/angelmontsia/greet/actions/workflows/ci-cd.yml/badge.svg)
---

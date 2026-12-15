# DevTree-CI

Workflows GitHub Actions **réutilisables** (`workflow_call`) des apps Windows du Dev Central Tree.
Ils **vérifient** seulement : aucun build d'installeur, aucune release, aucun secret.
Les releases restent construites en local par Shipyard.

Ce dépôt doit rester **public** : un dépôt public ne peut pas appeler un workflow d'un dépôt privé.

## Workflows

| Fichier | Pour | Étapes |
|---|---|---|
| `.github/workflows/python.yml` | Apps PyInstaller + Inno (Hubs, AchievoX, Dashboard…) | gitleaks · ruff · spec PyInstaller (syntaxe + chemins en dur) ou script de build `.ps1` (syntaxe) · pytest si `tests/test_*.py` |
| `.github/workflows/rust.yml` | Apps Tauri v2 et Rust (PixClean, LocalDock, VoidBlob…) | gitleaks · `cargo fmt --check` · `clippy -D warnings` · `cargo test --locked` · `npm test` si présent · pytest annexe en option |

Sur Windows, pytest tourne sous un compte **standard** créé pour le run (`standard-user: true`, par défaut),
avec son propre profil (TEMP, APPDATA) : le runner GitHub est l'Administrator intégré, ce qui fausse
les tests d'ACL et de propriétaire des Hubs.

Rust est figé sur la version de la machine de build (`rust-toolchain`, 1.96.1) : la monter ici
après un `rustup update`, sinon un nouveau lint clippy peut casser toutes les apps d'un coup.

Le job gitleaks tourne sur Ubuntu (binaire officiel, SHA-256 vérifié) et scanne tout l'historique.
Les autres jobs tournent sur `windows-latest` (gratuit et illimité pour un dépôt public ;
compte double sur un dépôt privé).

## Brancher une app

`.github/workflows/ci.yml` dans l'app :

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
permissions:
  contents: read
jobs:
  ci:
    uses: Mr-Aurevo-X/DevTree-CI/.github/workflows/python.yml@main
    with:
      spec: MonApp.spec            # ou build-script: scripts/build.ps1
```

Entrées : voir le bloc `workflow_call.inputs` en tête de chaque workflow.

Dépôt privé : ne garder que `workflow_dispatch` (lancement à la main) pour ménager le quota gratuit.

## Mettre à jour

Les apps suivent `@main` : un commit ici change la CI de toutes les apps au prochain run.
Les actions tierces sont épinglées par SHA ; gitleaks par version + SHA-256.

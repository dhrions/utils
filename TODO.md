# TODO

Backlog technique du dépôt `utils`, issu de la revue `/review-full` du 2026-08-07.

## 🚫 Écarté en revue (ne pas re-signaler)

- Ligne « Version X.Y.Z, DD/MM/YYYY » absente du README — la norme (review-readme.md, point 5)
  dérive cette version de `pyproject.toml`/`package.json`/tag git le plus récent ; ce dépôt n'a
  aucun des trois, donc rien à afficher. Pas un écart, application correcte de la norme à un
  dépôt sans schéma de versionnage (2026-08-07)

## Documentation

- [ ] README : le paragraphe d'introduction qui suit le TL;DR annonce un dossier `asciidoc/`
      absent de la racine (seuls `python/`, `drawio/`, `antora/`… existent), et
      `python/pdf/` ne contient qu'un `env/`, sans exemple. Repéré le 2026-10-30
      (migration du TL;DR).

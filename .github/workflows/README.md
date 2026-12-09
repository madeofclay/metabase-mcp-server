# Workflows de GitHub Actions

## Regla: los `uses` van fijados por SHA

Al crear o editar un workflow, todo `uses:` de una acción o workflow reutilizable externo debe apuntar al **SHA completo del commit (40 caracteres)**, con la versión en un comentario:

```yaml
- uses: actions/checkout@<sha-de-40-caracteres> # v6.1.0
```

Un tag o una rama (`@v4`, `@main`, `@master`) es mutable: si la cuenta del autor se compromete, el código cambia sin que este repo cambie. El incidente de cadena de suministro de HashiCorp (2026-12) fue de este tipo.

Cómo hacerlo:

- Tomar la última versión estable del mismo major y resolver su SHA: `gh api repos/<owner>/<repo>/commits/<tag> --jq .sha`.
- Dejar el tag como comentario al final de la línea. Dependabot (`github-actions`) actualiza el SHA y ese comentario juntos.
- Las acciones locales (`./...`) y las imágenes `docker://` no aplican.

Esto se cumple por convención y revisión; la organización no lo exige automáticamente. Excepción conocida: `dtolnay/rust-toolchain@stable`, donde el ref elige el toolchain de Rust.

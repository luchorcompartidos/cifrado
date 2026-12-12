# DESARROLLO — Cifrado PRO

> Se carga solo en cada chat (lo importa `CLAUDE.md`). Corto: solo lo vigente. Historial en `CHANGELOG.md`.

## 1. Ficha rápida
| Campo | Valor |
|---|---|
| App | Cifrado PRO (plantilla de cifrado musical, versión PRO) |
| Repo | luchorcompartidos/cifrado |
| URL publicada | https://luchorcompartidos.github.io/cifrado/ |
| Tipo | Web HTML (un solo `index.html`, sin `.js`/`.css` aparte ni service worker) |
| Estado | En uso |
| Última versión (Release) | v0.38.0 — 2026-12-12 |
| Se conecta con | Google Sheets (menú de Bienvenida y repertorio vía Apps Script) |
| Dispositivos viejos (Android 5/6) | No aplica (sin APK) |
| Guías del repo home que aplican | ESTANDAR-VERSIONES.md |

## 2. Etapa actual
**Actualización por plataforma (ESTANDAR-VERSIONES.md, etapa 5)** — hecha en v0.38.0: bloque nuevo `plantilla/version-bloque.html`.
- En curso: prueba del usuario (con la app abierta, al salir una Release aparece el aviso; al abrirla después carga sola la última).

## 3. Pendientes (en orden: el primero es la próxima tarea)
1. Prueba del usuario de v0.38.0 — listo cuando: el aviso aparece con la app abierta y al abrirla después carga sola la última.

## 4. Decisiones vigentes
- 2026-12-12 Versión: bloque estándar tal cual, con `LOG_FN = "abrirChangelog"` (el botón Changelog del diálogo abre el Changelog propio de la app, `VERSION_LOG`, que se sigue actualizando en cada versión arriba de todo).
- Las versiones también publicadas en audiosbandas.github.io/cifrado/ (otra cuenta) no se tocan desde este repo.

## 5. Datos técnicos de esta app
- Archivos principales: `index.html` (todo adentro). Registro de cambios propio: `VERSION_LOG` (entradas `PRO 0.xx.y`).
- Cómo se publica: push a main → GitHub Pages; `release.yml` crea tag y Release según el commit.
- Cómo se prueba: navegador (en el entorno de Claude, Playwright con las Releases simuladas).
- Releases: según `ESTANDAR-VERSIONES.md` del repo home (`[major]` / `[minor]` / `[patch]` / `[skip release]` en el commit).

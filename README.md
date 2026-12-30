# Administracion-Lociones · Perfumes Granja

PWA **100 % frontend** (HTML + CSS + JavaScript, sin backend ni build) para
administrar una perfumería: inventario de esencias, fijadores y frascos,
preparación de fragancias, ventas, combos, recargas, historial, cartera, lotes,
lociones 1.1, consumo y usuarios. Los datos del modo demo viven en el
`localStorage` del navegador.

## Cómo probar

- Sirve la carpeta por HTTP (el Service Worker y las rutas absolutas no
  funcionan con `file://`): `npx serve .` o cualquier servidor estático local.
- Entra con el botón **Entrar rápido como Demo (Admin)** o con `admin` / `admin123`.
- Revisa la consola y prueba las vistas afectadas antes de terminar.

## Estructura

| Archivo | Propósito |
| --- | --- |
| `index.html` | Toda la app: shell (sidebar + topbar), vistas y lógica JavaScript embebida. |
| `styles.css` | Sistema de diseño completo (tokens CSS, componentes, responsive). |
| `sw.js` | Service Worker (caché offline). **Subir `CACHE_NAME` al cambiar el shell.** |
| `manifest.json` | Manifiesto PWA (nombre, colores, iconos). |
| `assests/` | Iconos e imágenes (el nombre de la carpeta se conserva tal cual). |
| `opencode.json` | Configuración de OpenCode para el proyecto: agente por defecto y política de permisos. |
| `.opencode/agents/perfumes-granja.md` | Agente del proyecto (rol, política de seguridad y guía de diseño). |
| `AGENTS.md` | Instrucciones persistentes para cualquier agente que trabaje en el repo. |
| `propuesta_economica_perfumes_granja.html` / `Propuesta_Economica_Perfumes_Granja.doc` | Documentos comerciales para el cliente. No son parte de la app. |

## Agente y política de seguridad

El proyecto incluye el agente **`perfumes-granja`** (modo `all`, queda como
`default_agent` en `opencode.json`). Al abrirlo en OpenCode puedes invocarlo con
`@perfumes-granja` o cambiar a él desde el selector de agentes.

Reglas de permisos (se evalúan en orden y gana la última coincidencia):

- **Lectura/edición**: se bloquean `.env*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`,
  `*secret*`, `*credential*`, `id_rsa*`, `id_ed25519*`, `.git/config`,
  `node_modules/**` y cualquier ruta fuera del proyecto (`external_directory`).
- **Shell**: por defecto pide confirmación. Solo se permiten sin preguntar
  `git status`, `git diff`, `git log`, `git show`, `git branch`, `git remote -v`
  y `node --check`. Se bloquean `git push`, `git reset --hard`, `git clean`,
  borrados recursivos, `npm publish` y descargas por shell (`curl`, `iwr`,
  `Invoke-WebRequest`). `git commit` pide confirmación.
- **Seguridad de la app**: la CSP del `<head>`, el SRI del script de SheetJS y
  las reglas de `AGENTS.md` (escapar con `esc()`, sin `eval`, sin dependencias
  ni orígenes nuevos) son obligatorias. Las credenciales `admin/admin123` son
  solo de demostración: este demo no es apto para datos sensibles reales.

## Convenciones de código

- JavaScript vanilla dentro de `index.html`; funciones globales invocadas desde
  atributos `onclick`/`oninput`. No introducir frameworks ni dependencias nuevas
  sin aprobación explícita.
- **Todo dato dinámico que se interpole en `innerHTML` debe pasar por `esc()`**.
  Nunca insertar texto del usuario, nombres de cliente, notas o valores leídos de
  `localStorage` sin escapar. Preferir `textContent` cuando no haga falta HTML.
- Las claves de `localStorage` (`pg_local_*`, `pg_token`, `pg_user`, `pg_demo_*`)
  y el formato de los registros son datos de usuarios reales del demo: no
  renombrarlos ni cambiar su estructura sin una migración en `seedDemoIfEmpty()`.
- Los IDs usados por el JS (`#appContainer`, `#loginScreen`, `#page-*`, `#statsCards`,
  `#invTabla`, `#topbarTitle`, `#sidebar`, etc.) y los selectores de clase que
  alternan estado (`.tab[data-page]`, `.page`, `.filter-btn`, `.inv-cat-btn`,
  `.size-pill`, `.genero-btn`, `.tipo-btn`, etc.) son contratos con la lógica:
  si se cambia el HTML, conservarlos.
- Al tocar `styles.css`, `index.html`, `manifest.json` o los iconos, subir la
  versión de `CACHE_NAME` en `sw.js`.
- Los textos de la interfaz y los mensajes al usuario están en español
  (Colombia, moneda `$`, `es-CO`).

## Guía de interfaz

- Diseño **moderno, luminoso y con aire**: se conserva la paleta original de la
  app (azul `#2563eb`, navy `#1a1a2e`/`#16213e`/`#0f3460`, gris claro `#f0f2f5`
  y acentos verde/rojo/ámbar/púrpura), tipografía `Outfit`, tarjetas blancas
  redondeadas con sombras suaves, sidebar oscura en escritorio y menú lateral
  deslizante en móvil.
- Los tokens de color, radios, sombras y espaciados están al inicio de
  `styles.css` (variables `--*`). Reutilizarlos en lugar de colores en línea.
- El shell de la app es `.app-shell` > `aside.sidebar#sidebar` + `.main` >
  `header.header` (título dinámico `#topbarTitle` / `#topbarSub`) +
  `main.page-wrap`. El botón hamburguesa (`#menuBtn`) llama a `toggleSidebar()`;
  `showPage()` actualiza el título, hace scroll arriba y cierra el menú en móvil.
  La tabla `PAGE_META` (en `index.html`) define título y subtítulo de cada vista.
- Breakpoints principales: 1280 px, 1100 px (la sidebar pasa a menú deslizante),
  900 px, 720 px, 560 px y 380 px.
- Evitar estilos en línea nuevos; usar las clases existentes (`.btn`,
  `.btn-primary`, `.btn-success`, `.btn-danger`, `.btn-sm`, `.btn-ghost`,
  `.badge`, `.card`, `.form-box`, `.table-box`, `.filter-btn`, `.size-pill`,
  `.prep-preview`, etc.).

## Política de seguridad (resumen)

1. Sin secretos en el repositorio ni en `localStorage`.
2. Demo ≠ producción: `admin/admin123` se muestran a propósito en el login.
3. Prevención de XSS: escapar siempre con `esc()`; sin `eval`, `new Function`,
   `document.write` ni HTML sin sanitizar.
4. Dependencias externas mínimas: Google Fonts y SheetJS 0.18.5 (cdnjs) con SRI.
   Cualquier otra requiere aprobación, versión fija e `integrity`.
5. Sin operaciones destructivas ni publicaciones sin autorización.
6. No borrar ni sobrescribir los documentos comerciales ni los datos semilla del
   demo sin pedirlo.

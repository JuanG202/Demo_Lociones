# Perfumes Granja — Demo_Lociones

PWA 100 % frontend (HTML + CSS + JavaScript, sin backend ni build) para administrar
una perfumería: inventario de esencias, fijadores y frascos, preparación de
fragancias, ventas, combos, recargas, cartera, lotes, lociones 1.1, consumo y usuarios.
Los datos del modo demo viven en `localStorage` del navegador.

## Estructura

| Archivo | Propósito |
| --- | --- |
| `index.html` | Toda la app: shell, vistas y lógica JavaScript embebida (~5 000 líneas). |
| `styles.css` | Sistema de diseño completo (tokens CSS, componentes, responsive). |
| `sw.js` | Service Worker (caché offline). **Subir `CACHE_NAME` al cambiar el shell.** |
| `manifest.json` | Manifiesto PWA (nombre, colores, iconos). |
| `assests/` | Iconos e imágenes (el nombre de la carpeta se conserva tal cual). |
| `propuesta_economica_perfumes_granja.html` / `Propuesta_Economica_Perfumes_Granja.doc` | Documentos comerciales para el cliente. No son parte de la app. |

## Cómo probar

- Servir la carpeta por HTTP (el Service Worker y las rutas absolutas no funcionan con `file://`):
  `npx serve .` o cualquier servidor estático local.
- Entrar con el botón **Entrar rápido como Demo (Admin)** o con `admin` / `admin123`.
- Revisar consola y probar las vistas afectadas antes de terminar.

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
  `#invTabla`, etc.) y los selectores de clase que alternan estado (`.tab[data-page]`,
  `.page`, `.filter-btn`, `.inv-cat-btn`, `.size-pill`, etc.) son contratos con la
  lógica: si se cambia el HTML, conservarlos.
- Al tocar `styles.css`, `index.html`, `manifest.json` o los iconos, subir la
  versión de `CACHE_NAME` en `sw.js`.
- Los textos de la interfaz y los mensajes al usuario están en español.

## Política de seguridad

1. **Sin secretos en el repositorio.** Nunca escribir claves, tokens, contraseñas
   reales ni credenciales de servicios en el código, en `localStorage`, en commits
   ni en capturas. No leer archivos `.env`, llaves privadas ni credenciales.
2. **Demo ≠ producción.** `admin/admin123` son credenciales de demostración
   mostradas a propósito en la pantalla de login. Cualquier autenticación real
   requiere backend; no presentar este demo como seguro para datos sensibles.
3. **Prevención de XSS.** Escapar siempre con `esc()`; no usar `eval`, `new Function`,
   `innerHTML` con datos sin sanitizar ni `document.write`. Mantener la Política de
   Seguridad de Contenidos (CSP) del `<head>` y el atributo `integrity` (SRI) del
   script externo; no cargar scripts, estilos ni fuentes de orígenes no autorizados.
4. **Dependencias externas mínimas.** Las únicas permitidas actualmente son
   Google Fonts y SheetJS 0.18.5 (cdnjs). Toda nueva dependencia externa requiere
   aprobación del usuario, versión fija y SRI.
5. **Operaciones destructivas.** No ejecutar `git push`, `git reset --hard`,
   `git clean`, borrados recursivos ni publicaciones sin autorización explícita.
   Los comandos de shell distintos de la inspección de git piden confirmación.
6. **Datos del demo.** No borrar ni sobrescribir `Propuesta_Economica_*` ni los
   datos semilla sin pedirlo. No añadir telemetría, analítica ni envío de datos a
   terceros.

## Guía de interfaz (estado actual)

- Diseño **moderno, luminoso y con aire**: se conserva la paleta original de la
  app (azul `#2563eb`, navy `#1a1a2e`/`#16213e`/`#0f3460`, gris claro `#f0f2f5`
  y acentos verde/rojo/ámbar/púrpura), tipografía `Outfit`, tarjetas blancas
  redondeadas con sombras suaves, sidebar oscura en escritorio y menú lateral
  deslizante en móvil.
- Los tokens de color, radios, sombras y espaciados están al inicio de
  `styles.css` (variables `--*`). Reutilizarlos en lugar de colores en línea.
- Priorizar espacio en blanco, jerarquía clara (título de página en la barra
  superior vía `PAGE_META`), objetivos táctiles cómodos y buen comportamiento
  en 360 px, 768 px, 1080 px y 1440 px.
- Evitar estilos en línea nuevos; usar clases existentes (`.btn`, `.btn-primary`,
  `.btn-success`, `.btn-danger`, `.btn-sm`, `.btn-ghost`, `.badge`, `.card`,
  `.form-box`, `.table-box`, etc.).

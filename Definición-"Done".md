<h1 align="center">Proyecto Final ABP - FullStack I</h1>
<h2 align="center">Definition of Done ✅</h2>

<p>Una funcionalidad y/o corrección se considera <strong>LISTA</strong> cuando cumple <em>todos</em> los criterios abajo. Cada PR debe adjuntar evidencia (capturas, links a CI, reporte de tests, etc.).</p>

<h3>🧑🏼‍💻 Codificación individual</h3>
<ul>
  <li>Se desarrolló en una <strong>rama individual</strong> (feature/<em>nombre</em> o fix/<em>nombre</em>), partiendo de la base actualizada.</li>
  <li>Se respetaron las <strong>convenciones</strong> de estilo del proyecto (Conventional Commits, nombres de archivos, módulos, patrones).</li>
  <li>El build local <strong>compila sin errores</strong> y sin warnings críticos.</li>
</ul>

<h3>🗺️ Diseño y maquetado</h3>
<ul>
  <li>Se aplicaron correctamente <strong>header y footer</strong> del proyecto.</li>
  <li>La UI cumple con el <strong>diseño</strong> acordado (spacing, tipografías, colores, estados hover/focus).</li>
  <li><strong>Accesibilidad (A11y):</strong> navegable con teclado, labels correctos, contraste AA, focus visible y mensajes de error anunciados.</li>
</ul>

<h3>🆗 Validación técnica (Front)</h3>
<ul>
  <li>HTML/CSS sin errores en <strong>W3C Validator</strong>.</li>
  <li><strong>Sin warnings</strong> relevantes en consola del navegador al usar la funcionalidad.</li>
  <li><strong>Lint</strong> (ESLint/TSLint) y <strong>format</strong> (Prettier) pasan en CI.</li>
  <li>Se evita <strong>lógica de transporte</strong> en componentes: consumo de API encapsulado en servicios.</li>
</ul>

<h3>🧩 Backend / API & Contrato</h3>
<ul>
  <li>Endpoints nuevos o modificados están documentados</li>
  <li>El <strong>contrato DTO</strong> está alineado con el front (mappers/serializers actualizados).</li>
  <li>Respuestas de error devuelven <strong>códigos y mensajes</strong> de negocio claros.</li>
</ul>

<h3>🔗 Integración Front–Back</h3>
<ul>
  <li>La funcionalidad funciona en el <strong>entorno integrado</strong> (dev/staging), con <strong>URLs correctas</strong> y CORS resuelto.</li>
  <li>Serializadores/mappers en front transforman <strong>API ⇄ UI</strong> (enums, números, fechas, colecciones anidadas).</li>
  <li>Manejo de <strong>errores</strong> estandarizado (offline, 5xx, negocio) sin romper el flujo de usuario.</li>
</ul>

<h3>🔒 Seguridad</h3>
<ul>
  <li>Sin exposición de <strong>secretos</strong> en el repo (keys, tokens).</li>
  <li>Autenticación/estado de sesión implementados según política (ej.: <strong>sessionStorage</strong> por defecto; localStorage sólo “recordarme”).</li>
  <li>Mensajes de auth no revelan existencia de cuentas (<em>no user enumeration</em>).</li>
</ul>

<h3>📈 Performance y Observabilidad</h3>
<ul>
  <li>Sin degradación perceptible de rendimiento (listas con <em>trackBy</em>, derivadas con signals/computed, sin renders innecesarios).</li>
  <li>Logs útiles (sin datos sensibles) y manejo correcto de estados de carga y vacíos.</li>
</ul>

<h3>🙇🏼‍♂️ Revisión cruzada</h3>
<ul>
  <li>Peer review realizada por al menos <strong>1 integrante</strong>.</li>
  <li>La PR incluye <strong>evidencias</strong> (capturas, GIF, video corto o link a deploy de PR).</li>
  <li>Se resolvieron los comentarios y se dejó registro de decisiones.</li>
</ul>

<h3>⬆️ Control de Versiones</h3>
<ul>
  <li>La rama se integró mediante <strong>Pull Request aprobado</strong> y checks de CI en verde.</li>
  <li>Commits con convención (<strong>feat</strong>, <strong>fix</strong>, <strong>chore</strong>, etc.).</li>
</ul>


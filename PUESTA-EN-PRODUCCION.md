# AgendaNova · Todo lo que falta para estar en producción y operar

Documento maestro. Estado a **27 de julio de 2026**.
Lo que hay hoy: una landing terminada y verificada, con datos de contacto de marcador, sin imágenes,
sin dominio y sin formulario conectado.

**Cómo leer las marcas:**

- 🔧 **Lo hago yo** — dame el dato y lo aplico al código en minutos.
- 👤 **Solo tú** — requiere tu identidad, tu tarjeta o tu firma. Te guío paso a paso.
- ⚖️ **Con un profesional** — gestoría o abogado. No improvises: trabajas con datos de salud.

---

## Resumen: dónde estás

| Bloque | Estado | Bloquea a |
|---|---|---|
| A · Contenido de la web | 🟡 Solo faltan tus datos de contacto y los legales | Publicar |
| B · Infraestructura | 🔴 Sin empezar | Todo lo demás |
| C · Legal y fiscal | 🔴 Sin empezar | Cobrar |
| D · El producto que vendes | 🔴 Sin empezar | Entregar al primer cliente |
| E · Captación | 🔴 Sin empezar | Tener clientes |

**Camino crítico** (lo que hay que empezar hoy porque tarda en llegar):

1. **Dominio** → sin él no hay email profesional, y sin email profesional no hay cold email.
2. **Verificación de WhatsApp Business API en Meta** → tarda días y a veces se atasca. Se empieza el
   primer día aunque no tengas cliente.
3. **Calentamiento del dominio de envío** → 2–3 semanas antes de mandar volumen de cold email.

Todo lo demás se puede hacer en paralelo.

---

# A · Contenido de la web

Lo que separa el archivo actual de una web publicable.

### A1 · Datos de contacto reales 🔧

Hoy hay marcadores. Necesito de ti:

| Dato | Formato | Dónde va |
|---|---|---|
| Teléfono | `+34 6XX XXX XXX` | Barra superior y footer |
| WhatsApp | Igual, sin `+` ni espacios: `346XXXXXXXX` | Botón flotante |
| Email | `hola@tudominio.es` | Footer, formulario y destino del envío |
| Horario de atención | Ahora pone "Lunes a viernes, 9:00–19:00" | Footer |

**Antes de decidir el email, decide el dominio (B1): el email cuelga de él.**

### A2 · Dominio en las etiquetas técnicas 🔧

`canonical`, Open Graph, `robots.txt` y `sitemap.xml` apuntan a `agendanova.net`. Si te quedas con ese
nombre no hay nada que tocar; si eliges otro, lo cambio yo en los cuatro sitios.

### A3 · El testimonio ✅ RESUELTO (por ahora)

La sección ya no finge ser un caso real. Se ha convertido en **el informe mensual simulado**:

- Titular: *"Así se vería tu informe al segundo mes"*.
- Sello visible en la propia tarjeta: **«Escenario calculado · todavía no es un cliente real»**.
- Fuera la cita entrecomillada inventada; en su lugar, el informe de una página (citas gestionadas,
  confirmadas, ausencias frente a línea base, reprogramadas) con los supuestos declarados: 200 citas/mes,
  ticket 60 €, 20% de ausencias de partida.

Vende igual —enseña el entregable que justifica la cuota— y es verdad.

**Cuando tengas tu primer caso real**, sustituye el bloque por el testimonio auténtico. Necesitas del
cliente: permiso por escrito (vale un email), nombre de la clínica, ciudad, número de gabinetes,
software, la cita textual y las tres cifras de su informe. El manual recomienda pedirlo a las 3–4
semanas del go-live, junto con el vídeo. Pásamelo y lo monto; hay un comentario en el HTML explicando
exactamente qué cambiar.

### A4 · Las imágenes 👤 → 🔧

Cinco fotos. Están todas especificadas en **`IMAGENES.md`**: término de búsqueda exacto en inglés,
descripción visual, nombre de archivo y la regla CSS donde se sustituyen.

- [ ] `hero-clinica-dental.jpg` — fondo del hero
- [ ] `hero-whatsapp-paciente.jpg` — tarjeta flotante
- [ ] `dentista-paciente.jpg` — sección de servicios
- [ ] `recepcion-clinica.jpg` — sección de casos
- [ ] `og-agendanova.jpg` — vista previa al compartir el enlace (1200 × 630 px)

Descárgalas de Unsplash o Pexels (uso comercial libre, sin atribución), pásalas por
[Squoosh](https://squoosh.app) y déjalas en `assets/`. **La web funciona sin ellas**: cada hueco tiene
debajo un degradado que se ve intencionado. No te bloquees aquí.

> La imagen OG es la más rentable de las cinco: es lo que ve el director de clínica cuando le reenvías
> el enlace por WhatsApp o LinkedIn. Si sale un rectángulo gris, pierdes la primera impresión.

### A5 · Páginas legales rellenadas ⚖️

`aviso-legal.html`, `privacidad.html` y `cookies.html` están escritas y maquetadas, con los huecos
resaltados en amarillo. Necesitan: razón social o tu nombre, NIF, domicilio fiscal, email de contacto y
ciudad de jurisdicción. **El aviso legal es obligatorio** (Ley 34/2002, LSSI-CE) en cualquier web con
actividad comercial.

Dame los datos y los relleno yo; la revisión final que la haga tu gestoría.

### A6 · Formulario que te llegue de verdad 🔧

Ahora abre el gestor de correo del visitante con los datos ya escritos. Funciona y no cuesta nada, pero
en móvil se pierde gente por el camino. Con una cuenta gratuita de [Formspree](https://formspree.io)
(50 envíos/mes) me pasas el endpoint y lo conecto en dos minutos. Paso 4 de `GUIA-DESPLIEGUE.md`.

### A7 · Detalles opcionales que suman 🔧

- ✅ **Fuente autoalojada — HECHO.** Inter vive ahora en `assets/fonts/` (dos ficheros, 133 KB) y se ha
  eliminado la llamada a Google Fonts. La web **no hace ni una sola petición a terceros**: coherente con
  que vendas cumplimiento RGPD, y una conexión externa menos que esperar.
- **Página de gracias** tras enviar el formulario: permite medir conversiones y queda más profesional
  que un mensaje verde.
- **Favicon a medida**: hoy es el logo en SVG embebido. Funciona; solo si quieres algo distinto.

---

# B · Infraestructura

### B1 · Registrar el dominio 👤 · 20 min · 10–15 €/año

**Decidido: `agendanova.net`.** La web ya apunta a ese dominio en las cuatro etiquetas técnicas
(`canonical`, Open Graph, `robots.txt` y `sitemap.xml`).

**Paso a paso:**

1. Entra en [Dinahosting](https://dinahosting.com) o [DonDominio](https://www.dondominio.com)
   (españoles, soporte en español y por teléfono — recomendados si es tu primer dominio).
2. Registra **`agendanova.net`**.
3. Mira si están libres **`agendanova.es`** y **`agendanova.com`** y regístralos también si lo están:
   son 10–15 € al año cada uno y evitan que un competidor —o alguien que quiera revendértelo— se quede
   con la versión que tus clientes teclearán por instinto. Vendes solo en España: **el `.es` es el que
   más conviene tener**, aunque publiques en el `.net`. Los apuntas al mismo sitio desde Vercel.
4. Activa la **protección de privacidad del WHOIS** (suele ser gratis): evita que tu domicilio quede
   público.
5. Comprueba que el nombre está libre como marca en el [buscador de la OEPM](https://www.oepm.es) y
   como usuario en LinkedIn.

> Si el `.es` está ocupado por otro negocio activo del mismo sector, dímelo: merece la pena replantear
> el nombre antes de imprimir tarjetas y calentar el dominio de envío.

### B2 · Publicar en Vercel 👤 · 10 min · gratis

Tres caminos, detallados en `GUIA-DESPLIEGUE.md`. Mi recomendación:

- **Hoy**, para verlo online ya: cuenta en [vercel.com/signup](https://vercel.com/signup) →
  **Add New… → Project** → arrastra **la carpeta `agendanova` entera** (no solo el `index.html`, o
  pierdes las páginas legales y `vercel.json`). En un minuto tienes una URL `.vercel.app` en producción.
- **Esta semana**, cuando la web deje de cambiar cada hora: repositorio de GitHub conectado a Vercel.
  Cada `git push` republica solo y queda historial para revertir. Puedo prepararte el repositorio local
  cuando me lo pidas.

### B3 · Conectar el dominio 👤 · 15 min + espera

1. En Vercel: proyecto → **Settings → Domains → Add** → escribe tu dominio, y añade también la versión
   con `www`.
2. Vercel te enseña **en pantalla los valores DNS exactos**. Cópialos de ahí, no de ninguna guía.
   Normalmente: registro `A` en `@` → `76.76.21.21`, y `CNAME` en `www` → `cname.vercel-dns.com`.
3. En el panel de tu registrador → zona DNS → añade esos registros y **borra los antiguos** que apunten
   a la página de aparcamiento, o entran en conflicto.
4. Espera al check verde (10 min – 2 h normalmente). El certificado HTTPS se emite solo y es gratis.
5. Avísame: actualizo dominio en `canonical`, Open Graph, `robots.txt` y `sitemap.xml`.

### B4 · Email profesional 👤 · 30 min · 0–7 €/mes

Escribir a un director de clínica desde `@gmail.com` te resta credibilidad justo donde te la juegas.

- **Gratis:** redirección del registrador `hola@tudominio.es` → tu Gmail. Recibes, pero respondes desde
  tu dirección personal. Apaño de una semana.
- **[Zoho Mail](https://www.zoho.com/es-xl/mail/):** plan gratuito con dominio propio, un usuario.
- **[Google Workspace](https://workspace.google.com):** ~6–7 €/mes. Lo estándar en agencias.

**Imprescindible después:** añade los registros **SPF, DKIM y DMARC** que te indique el proveedor. Sin
ellos tus cold emails van a spam — y el cold email es tu motor de pipeline nº 1.

### B5 · Search Console y analítica 👤 · 15 min · gratis

- [ ] Alta en [Google Search Console](https://search.google.com/search-console), verifica el dominio y
      envía `sitemap.xml`.
- [ ] Analítica: **si añades Google Analytics o Meta Pixel estás obligado a poner banner de cookies**
      (art. 22.2 LSSI) y a actualizar `cookies.html`. Hoy la web no instala ninguna cookie, por eso no
      lleva banner y carga más rápido. Si solo quieres saber cuánta gente entra, **Vercel Analytics** o
      **Plausible** miden sin cookies y te ahorran el banner. Dímelo y lo integro.

---

# C · Legal y fiscal para poder cobrar

⚖️ Todo este bloque con gestoría. Coste orientativo: 50–90 €/mes de gestoría, más el alta.

- [ ] **Alta de autónomo** (o sociedad, si lo prefieres) y alta censal en Hacienda. La cuota está
      bonificada los primeros meses; el importe varía por año y comunidad autónoma, que te lo confirme
      tu gestoría.
- [ ] **Contrato de servicio** con la clínica: alcance, precio, permanencia inicial de 3–6 meses,
      condiciones de la garantía "Agenda o Gratis" y cómo se mide.
- [ ] **Contrato de encargado del tratamiento (art. 28 RGPD)** — el documento clave. Tú tratas datos de
      pacientes por cuenta de la clínica. Sin esto firmado no puedes tocar una agenda. Una asesoría de
      protección de datos te lo prepara por poco dinero.
- [ ] **Texto de consentimiento del paciente** para recibir comunicaciones por WhatsApp, que entregas a
      la clínica para que lo recabe ella.
- [ ] **Registro de actividades de tratamiento** propio (te lo exige el RGPD y te lo pueden pedir).
- [ ] **Facturación recurrente**: Stripe (domiciliación y cobro automático) o Holded (facturación
      española + contabilidad). No persigas cobros a mano.
- [ ] **Cuenta bancaria separada** del negocio.
- [ ] Opcional pero recomendable: **seguro de responsabilidad civil profesional**.

> Las sanciones por infracción grave del RGPD van de 40.001 € a 300.000 €. En un sector de datos de
> salud, el cumplimiento no es burocracia: es argumento de venta y es lo que te separa de los "bots
> caseros".

---

# D · El producto que vendes

La web vende algo que todavía hay que poder entregar. Esto es tu know-how técnico, así que aquí solo
listo el orden.

- [ ] **Plantilla maestra del workflow** "Agenda Cero Huecos" en Make o n8n, probada con una agenda
      ficticia: recordatorio 48 h → confirmación 24 h con botones → reagendado guiado → aviso 2 h →
      lista de espera → encuesta post-cita → log para el informe.
- [ ] **Alta de WhatsApp Business API** con un BSP (360dialog, Wati, Twilio) y **verificación del número
      de empresa en Meta**. ⏱️ **Empieza por aquí: es lo que más tarda y lo que más se atasca.** La app
      normal de WhatsApp no permite integraciones.
- [ ] **Plantillas de mensaje aprobadas en Meta** (hay textos listos en el anexo A1 del manual).
- [x] ✅ **Demo interactiva en la web** — ya integrada en la sección *Demo*: el visitante pulsa los
      botones como un paciente (confirmar o reagendar) y ve actualizarse el panel de recepción en vivo.
      En la llamada de ventas puedes compartir pantalla y usarla directamente en el minuto 17, en lugar
      de un vídeo. La clínica "Sonrisa Plena" es ficticia y se declara como tal en el pie del bloque.
- [ ] **Demo grabada de 2–3 minutos** del flujo real ya montado en n8n/Make. Sigue mereciendo la pena
      para adjuntarla en el cold email, donde no puedes compartir pantalla.
- [ ] **Plantilla del informe mensual** (Looker Studio o una hoja automatizada) con ausencias evitadas y
      euros recuperados. Es tu herramienta de retención y de upsell.
- [ ] **Checklist de onboarding y SOPs** — anexo A3 del manual. Documenta desde el cliente 1, o nunca
      podrás delegar.
- [ ] Decidir cómo integras cada software clínico: API donde la haya (Dentalink), conector intermedio o
      RPA. Empieza por lo más simple que funcione.

---

# E · Empezar a operar

Una vez la web esté online, esto es el trabajo diario.

- [ ] **Lista de 200 clínicas ICP** (Google Maps por ciudad + Apollo/LinkedIn): clínica, ciudad, web,
      teléfono, nº de reseñas como proxy de tamaño, software si lo detectas, nombre del decisor, canal y
      estado. Clínica independiente, 1–3 gabinetes, >150 citas/mes.
- [ ] **Google Business Profile** y **página de empresa en LinkedIn** — el mismo día que publiques.
- [ ] **Dominio de envío para cold email** y 2–3 semanas de calentamiento antes de mandar volumen.
      Secuencia de 3 emails lista en el manual (parte 5.3).
- [ ] **Cal.com o Calendly** enlazado en la firma y en cada email.
- [ ] **CRM ligero** (Notion, Airtable o Pipedrive) para tu propio pipeline.
- [ ] **2 h diarias bloqueadas de captación**, tengas o no clientes.
- [ ] **Métricas semanales**: contactos → respuestas (>10%) → reuniones (>40%) → clientes (25–40%).

---

# F · Verificación final antes de dar el enlace a nadie

- [ ] Ábrela en el móvil: ahí la verá el grueso de los directores de clínica.
- [ ] Pulsa el botón flotante de WhatsApp → debe abrir un chat contigo con el mensaje ya escrito.
- [ ] Envía el formulario y comprueba que te llega.
- [ ] Mueve los cuatro controles de la calculadora y verifica que los números cuadran.
- [ ] Abre los tres enlaces legales del footer: ni 404 ni corchetes sin rellenar.
- [ ] Reenvíate el enlace por WhatsApp y mira la vista previa (imagen OG).
- [ ] Pásale [PageSpeed Insights](https://pagespeed.web.dev). Si baja de verde, el culpable suele ser una
      foto sin comprimir.
- [ ] Busca en el archivo que no quede ningún `[corchete]`, ningún `600 000 000` y ningún
      `agendanova.net` si tu dominio es otro.

---

# Qué necesito de ti para seguir

Ya resuelto: dominio decidido (`agendanova.net`), testimonio convertido en simulación etiquetada y
tipografía autoalojada. Quedan tres cosas:

1. **Teléfono, WhatsApp y email** definitivos → los aplico en los cinco sitios donde hay marcadores.
2. **Datos para las páginas legales**: nombre o razón social, NIF, domicilio fiscal y ciudad de
   jurisdicción → relleno los huecos amarillos.
3. **Formspree** (opcional): ábrete la cuenta gratuita, pásame el endpoint y conecto el formulario.

Con el punto 1 la web ya es publicable. El 2 es obligatorio antes de hacer publicidad de ella. El 3 es
una mejora de conversión.

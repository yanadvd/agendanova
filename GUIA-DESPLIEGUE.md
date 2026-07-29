# De carpeta local a web en producción

Guía completa: elegir y registrar el dominio, publicar en Vercel gratis, conectar el dominio propio y
dejar el formulario recibiendo avisos en tu bandeja. Tiempo total realista: **60–90 minutos**, incluida
la espera de propagación del DNS.

---

## Paso 0 · Personaliza el contenido antes de publicar (15 min)

Hay cinco cosas en `index.html` que llevan datos de marcador y que **no debes publicar tal cual**.
Búscalas con `Cmd+F` y sustitúyelas:

| Buscar | Qué es | Dónde aparece |
|---|---|---|
| `+34 600 000 000` | Teléfono | Barra superior y footer |
| `34600000000` | Número del botón flotante de WhatsApp (formato internacional sin `+` ni espacios) | Enlace `wa.me` al final del `<body>` |
| `hola@agendanova.net` | Email de contacto y destino del formulario | Footer, formulario y variable `DESTINO` del script |
| `agendanova.net` | Dominio | `<link rel="canonical">`, Open Graph, `robots.txt`, `sitemap.xml` |
| `[Nombre]`, `[Ciudad]`, `[Dra. Nombre Apellido]` | **Testimonio de ejemplo** | Sección "Casos" |

> ### ⚠️ El testimonio, en serio
> El bloque de la sección "Casos" es una **plantilla con corchetes**, no un caso real. Publicar un
> testimonio inventado como si fuera auténtico es publicidad engañosa (Ley 3/1991 de Competencia
> Desleal) y, en un sector sanitario, un problema reputacional del que no se vuelve.
>
> Hasta que tengas tu primer cliente con resultados y **permiso por escrito**, cambia el titular de la
> sección por *"Así funcionaría en tu clínica"* y etiqueta las cifras como simulación. En cuanto tengas
> el caso real —y según el manual, ese primer caso lo cambia todo— sustituye el bloque entero.

Completa también las tres páginas legales (`aviso-legal.html`, `privacidad.html`, `cookies.html`): todo
lo resaltado en amarillo son huecos por rellenar. El aviso legal con los datos del titular es
**obligatorio** por la LSSI-CE en cualquier web con actividad comercial.

---

## Paso 1 · Elige el nombre y registra el dominio (20 min)

### Cómo debe ser el nombre

La regla del manual: **sector + resultado**, y fuera "AI", "Bot" o "Tech" —suenan a proveedor técnico,
no a socio de negocio. El dentista no compra inteligencia artificial, compra una agenda llena.

| Nombre | Por qué funciona |
|---|---|
| **AgendaNova** | Agenda + renovación. Neutro, pronunciable, escalable a otros sectores sanitarios. |
| **AgendaViva** | Agenda que se mueve sola. Muy claro en español, fácil de recordar por teléfono. |
| **AgendaPlena** | El resultado literal: la agenda llena. |
| **CitaPlena** | Igual de directo, con la palabra que ellos usan a diario ("la cita"). |
| **CeroAusencias** | Nombra el dolor exacto. Muy potente en frío, algo más difícil de estirar a otros nichos. |
| **SonrisaFull** | Sectorial y simpático, pero el anglicismo lo hace menos serio para vender a un director. |
| **Recall Clinics** | Habla el idioma interno de la clínica; el término "recall" solo lo entiende el sector. |

Criterio de desempate: que se entienda **por teléfono a la primera** y que no te encierre solo en dental
—vas a replicar el mismo motor en fisioterapia, estética, podología y veterinaria (Fase 2 del manual).

### Comprueba disponibilidad y regístralo

> **Decidido:** el dominio del proyecto es **`agendanova.net`** y la web ya apunta ahí. Registra además
> el `.es` y el `.com` si están libres: vendes solo en España y el `.es` es el que teclearán por
> instinto.

1. Busca el nombre en un registrador y **registra las extensiones a la vez**. Cuestan unos 10–15 €
   al año cada una; las que no publiques bloquean que otro las use.
2. Registradores recomendables:
   - **[Dinahosting](https://dinahosting.com)** o **[DonDominio](https://www.dondominio.com)** — españoles,
     soporte en español y por teléfono. Lo más cómodo si es tu primer dominio.
   - **[Cloudflare Registrar](https://www.cloudflare.com/products/registrar/)** — el más barato (vende a
     precio de coste), pero el panel está en inglés y no gestiona `.es`.
   - **[Namecheap](https://www.namecheap.com)** — intermedio, panel sencillo.
3. Activa **la protección de privacidad del WHOIS** (suele ser gratis) para que tu dirección personal no
   quede pública.
4. Comprueba de paso que el nombre está libre como marca en el
   [buscador de la OEPM](https://www.oepm.es) y que el usuario está libre en LinkedIn.

> Registra el dominio **antes** de imprimir nada y antes de la primera campaña de cold email: el dominio
> de envío conviene "calentarlo" durante 2–3 semanas antes de mandar volumen.

---

## Paso 2 · Publica en Vercel (10 min)

Vercel sirve sitios estáticos gratis, con HTTPS automático y CDN global. Para una landing de un archivo
es la opción correcta: cero configuración, cero servidor que mantener.

Hay tres caminos. **Empieza por el A**, y pásate al C cuando quieras historial de cambios.

### Camino A · Arrastrar y soltar (2 minutos, sin instalar nada)

1. Crea una cuenta gratis en <https://vercel.com/signup>.
2. En el panel, pulsa **Add New… → Project → Deploy a template or drag a folder**.
   *(También sirve la herramienta directa: <https://vercel.com/new>.)*
3. Arrastra **la carpeta `agendanova` completa** —no solo el `index.html`, o perderás las páginas
   legales, `vercel.json` y `assets/`.
4. En un minuto tienes una URL del tipo `https://agendanova-xxxx.vercel.app` ya en producción.

### Camino B · Desde la terminal (CLI)

```bash
npm i -g vercel
```

```bash
cd /Users/david/Programas/agendanova && vercel --prod
```

La primera vez te pedirá iniciar sesión y confirmar el nombre del proyecto; acepta los valores por
defecto (no hay build ni framework que detectar).

### Camino C · Repositorio de GitHub (recomendado a partir del segundo cambio)

Es el flujo real de trabajo: cada `git push` republica la web sola, y cada cambio queda registrado.

```bash
cd /Users/david/Programas/agendanova && git init && git add -A && git commit -m "Landing AgendaNova"
```

```bash
gh repo create agendanova --private --source=. --push
```

*(Sin la CLI de GitHub: crea el repositorio vacío en <https://github.com/new>, y luego
`git remote add origin <URL>` + `git push -u origin main`.)*

Después, en Vercel: **Add New… → Project → Import Git Repository** → elige `agendanova` → **Deploy**.
No cambies ningún ajuste: Framework Preset *Other*, sin Build Command, Output Directory la raíz.

**A partir de aquí, publicar un cambio es esto:**

```bash
git add -A && git commit -m "Actualizo precios" && git push
```

Vercel detecta el push, republica en ~20 segundos y conserva la versión anterior por si quieres
revertir. Cada rama distinta de `main` genera además una URL de previsualización para enseñar cambios
sin tocar la web pública.

---

## Paso 3 · Conecta tu dominio (15 min + propagación)

1. En Vercel: tu proyecto → **Settings → Domains → Add**.
2. Escribe `agendanova.net` (tu dominio real) y añade también `www.agendanova.net`. Vercel redirige uno al
   otro automáticamente; deja como principal el que prefieras —el corto, sin `www`, es lo habitual hoy.
3. Vercel te mostrará **en pantalla los valores DNS exactos que debes copiar**. Úsalos siempre, aunque
   no coincidan con los de esta guía. Habitualmente son:

   | Tipo | Nombre | Valor |
   |---|---|---|
   | `A` | `@` | `76.76.21.21` |
   | `CNAME` | `www` | `cname.vercel-dns.com` |

4. Entra en el panel de tu registrador → zona DNS → añade esos dos registros. **Borra los registros `A`
   o `CNAME` antiguos** que apunten a la web de aparcamiento del registrador, o entrarán en conflicto.
5. Vuelve a Vercel y espera al check verde. Suele tardar entre 10 minutos y 2 horas (el DNS puede llegar
   a 24–48 h, pero es raro). El certificado HTTPS se emite solo, gratis, en cuanto valida el dominio.
6. Cuando esté en verde, actualiza el dominio dentro de los archivos: `<link rel="canonical">` y las
   etiquetas Open Graph de `index.html`, más `robots.txt` y `sitemap.xml`. Vuelve a desplegar.

### Email profesional con tu dominio

Escribir desde `gmail.com` a un director de clínica te resta credibilidad justo donde más te juegas.
Opciones, de más barata a más cómoda:

- **Redirección gratuita** del registrador: `hola@agendanova.net` → tu Gmail. Recibes, pero respondes
  desde tu dirección personal. Solución de una semana, no definitiva.
- **[Zoho Mail](https://www.zoho.com/es-xl/mail/)** — plan gratuito con dominio propio para un usuario.
- **[Google Workspace](https://workspace.google.com)** — unos 6–7 €/mes. Lo que usan casi todas las
  agencias: buzón, calendario y Meet con tu dominio.

Al configurarlo, añade los registros **SPF, DKIM y DMARC** que te indique el proveedor. Sin ellos tus
cold emails acabarán en spam, y el cold email es el motor de pipeline nº 1 del manual.

---

## Paso 4 · Haz que el formulario te llegue de verdad (10 min)

Tal como está, el formulario **abre el gestor de correo del visitante** con todos los datos ya escritos.
Funciona sin backend y sin coste, pero depende de que el visitante pulse "Enviar" en su cliente de
correo, y en móvil se pierde gente.

Para recibir los envíos directamente en tu bandeja:

1. Crea una cuenta gratis en **[Formspree](https://formspree.io)** (50 envíos al mes en el plan gratuito;
   de sobra para empezar) y copia el endpoint que te dan: `https://formspree.io/f/XXXXXXX`.
2. En `index.html`, busca `<form class="form rv" id="leadForm" novalidate>` y sustitúyelo por:

   ```html
   <form class="form rv" id="leadForm" action="https://formspree.io/f/XXXXXXX" method="POST">
   ```

3. En el bloque `/* ---- Formulario ---- */` del `<script>`, borra la línea `e.preventDefault();` y el
   bloque que construye el `mailto:` (desde `var cuerpo =` hasta el final de la función). La validación
   de campos obligatorios puedes dejarla: se ejecuta antes del envío.
4. Envía una prueba y confirma el email de verificación que te manda Formspree la primera vez.

**Alternativas:** Vercel Forms (si migras a un proyecto Next.js), Tally o Typeform embebidos, o un
webhook a tu propio flujo de n8n/Make —que es lo coherente con lo que vendes: que el lead entre solo en
tu CRM y te avise por WhatsApp.

---

## Paso 5 · Antes de dar el enlace a nadie (10 min)

- [ ] Ábrela en el móvil. Es donde la va a ver el 70% de los directores de clínica.
- [ ] Pulsa el botón flotante de WhatsApp: debe abrir un chat contigo con el mensaje ya escrito.
- [ ] Envía el formulario y comprueba que te llega.
- [ ] Mueve los cuatro controles de la calculadora y verifica que los números cuadran.
- [ ] Abre los tres enlaces legales del footer: ninguno debe dar 404 ni mostrar corchetes sin rellenar.
- [ ] Comparte el enlace contigo mismo por WhatsApp y mira la vista previa: si sale gris, falta la imagen
      `og:image` con URL absoluta (ver `IMAGENES.md`).
- [ ] Pásale [PageSpeed Insights](https://pagespeed.web.dev). Sin imágenes pesadas debería salir en verde;
      si baja, el culpable casi siempre es una foto sin comprimir.
- [ ] Dala de alta en [Google Search Console](https://search.google.com/search-console) y envía el
      `sitemap.xml`.
- [ ] Crea el **Google Business Profile** y la página de empresa en LinkedIn el mismo día, como dice el
      manual.

---

## Notas finales

**Analítica y cookies.** La web no instala ninguna cookie, por eso no lleva banner: carga más rápido y no
molesta al visitante. En cuanto añadas Google Analytics, Meta Pixel o Vercel Analytics, **estás obligado**
a poner un banner de consentimiento previo (art. 22.2 LSSI y guía de la AEPD) y a actualizar
`cookies.html`. Si solo quieres saber cuánta gente entra, Vercel Analytics o Plausible miden sin cookies
y te ahorran el banner —pero revisa igualmente su documentación de privacidad antes de activarlos.

**Tipografía.** ✅ Ya resuelto: Inter está autoalojada en `assets/fonts/` (dos ficheros woff2, 133 KB en
total, uno por subconjunto). La web no hace **ninguna** petición a servidores de terceros, así que la IP
del visitante no llega a Google. Si algún día cambias la tipografía, mantén ese criterio: descarga los
`.woff2` y sírvelos desde tu dominio.

**Coste total de tener esto en marcha:** dominio 10–15 €/año, Vercel 0 €, Formspree 0 €, email 0–7 €/mes.
Es exactamente el "landing page: 0–100 €" que presupuesta el manual en su desglose de costes iniciales.

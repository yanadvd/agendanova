# Imágenes de la landing · AgendaNova

La página funciona **sin ninguna imagen**: cada hueco tiene debajo un degradado en tonos grafito/beige
que se ve intencionado, no roto. Puedes publicar hoy y añadir las fotos mañana.

Todas las imágenes se colocan en `assets/` y se referencian **desde el CSS** (dentro del `<style>` de
`index.html`). No hay etiquetas `<img>` que tocar: basta con guardar el archivo con el nombre indicado
y la imagen aparece sola.

---

## Criterio común (léelo antes de elegir)

- **Luz natural, tonos claros, madera clara.** Nada de azul clínico saturado ni instrumental agresivo.
- **Personas reales trabajando**, no modelos posando con bata impoluta y sonrisa de catálogo.
- **Evita primeros planos de bocas abiertas, sangre o cirugía.** Vendes tranquilidad de gestión, no
  odontología.
- **Nada de "IA", pantallas con código, robots ni gráficos futuristas.** El posicionamiento es
  resultado económico, no tecnología.
- Comprime antes de subir: [Squoosh](https://squoosh.app) → WebP calidad 75, o JPEG calidad 80.
  Objetivo: **menos de 400 KB** la del hero y **menos de 250 KB** el resto.
- **Licencia:** Unsplash y Pexels son de uso libre también comercial y no exigen atribución. Freepik sí
  la exige en el plan gratuito. Descarga siempre desde la fuente original y guarda el enlace.

---

## 1 · Fondo del hero

| | |
|---|---|
| **Archivo** | `assets/hero-clinica-dental.jpg` |
| **Tamaño** | 2400 × 1400 px (horizontal, < 400 KB) |
| **Dónde se usa** | CSS, regla `.hero__stage` → `background-image`, primera `url()` |

**Búsqueda exacta en inglés:** `modern dental clinic interior wide`
Alternativas: `dental office reception natural light` · `dentist chair modern clinic` ·
`bright dental practice interior`

**Descripción visual:** gabinete o sala de espera de clínica dental moderna en plano amplio horizontal,
luz natural entrando por una ventana, paredes blancas y detalles de madera clara, ambiente ordenado y
silencioso. **Sin caras en primer plano** y con la mitad izquierda relativamente despejada: encima va el
titular "Tu agenda llena. Sin ausencias." en blanco sobre un degradado oscuro.

**Enlaces de partida:**
- <https://unsplash.com/s/photos/dental-clinic-interior>
- <https://www.pexels.com/search/dental%20clinic/>

---

## 2 · Tarjeta flotante del hero

| | |
|---|---|
| **Archivo** | `assets/hero-whatsapp-paciente.jpg` |
| **Tamaño** | 600 × 700 px (vertical, < 200 KB) |
| **Dónde se usa** | CSS, regla `.hero__card-img` → `background-image` |

**Búsqueda exacta en inglés:** `person holding smartphone messaging close up`
Alternativas: `patient using phone waiting room` · `hands typing message phone natural light`

**Descripción visual:** manos sosteniendo un móvil con una conversación de mensajería abierta, plano
cercano, fondo desenfocado y cálido. Se ve pequeña (250 px de ancho), así que el gesto tiene que leerse
al instante: alguien confirmando algo desde el teléfono.

> Esta tarjeta se oculta por debajo de 1024 px de ancho, así que no es crítica para móvil.

---

## 3 · Sección de servicios (los cinco módulos)

| | |
|---|---|
| **Archivo** | `assets/dentista-paciente.jpg` |
| **Tamaño** | 1200 × 1500 px (vertical, < 250 KB) |
| **Dónde se usa** | CSS, regla `.svc__media` → `background-image` |

**Búsqueda exacta en inglés:** `dentist with patient smiling modern clinic`
Alternativas: `dental hygienist patient natural light` · `dentist consultation smiling patient`

**Descripción visual:** dentista (o higienista) atendiendo a un paciente que sonríe, en consulta moderna
con luz natural. Trato cercano, ambiente limpio y cálido, **sin instrumental agresivo a la vista**. Es
la única foto de la página que muestra el momento clínico: transmite el "para esto sirve tener la agenda
llena".

---

## 4 · Sección de casos / testimonio

| | |
|---|---|
| **Archivo** | `assets/recepcion-clinica.jpg` |
| **Tamaño** | 1200 × 1200 px (cuadrada o vertical, < 250 KB) |
| **Dónde se usa** | CSS, regla `.testi__media` → `background-image` |

**Búsqueda exacta en inglés:** `dental clinic reception desk staff`
Alternativas: `medical receptionist smiling front desk` · `dental team clinic reception`

**Descripción visual:** mostrador de recepción de clínica con la recepcionista atendiendo, luz natural,
tonos claros. Es la persona a la que le quitas trabajo con el sistema: que se vea tranquila, no
desbordada al teléfono.

---

## 5 · Imagen para redes sociales (Open Graph)

| | |
|---|---|
| **Archivo** | `assets/og-agendanova.jpg` |
| **Tamaño** | **1200 × 630 px exactos** (< 300 KB) |
| **Dónde se usa** | `<head>` de `index.html`, etiqueta `<meta property="og:image">` |

**Búsqueda exacta en inglés:** `modern dental clinic interior`

**Descripción visual:** recepción de clínica dental moderna, luz natural, blancos y madera clara, sin
personas reconocibles. Es lo que se ve cuando compartes el enlace por WhatsApp, LinkedIn o email —el
canal por el que vas a captar—, así que conviene añadirle encima el logo y el titular
"Agenda llena, sin ausencias" con Canva o Figma.

Cuando la subas, cambia también la URL absoluta en el `<head>`:
`<meta property="og:image" content="https://TU-DOMINIO.es/assets/og-agendanova.jpg">`
(Las redes sociales exigen URL absoluta; la ruta relativa que hay ahora no les vale.)

---

## 6 · Logotipos de software clínico (opcional)

Los cinco círculos de "Gesden · Dentalink · Clinic Cloud · Klinikare · Ofimedic" muestran **texto**, no
logotipos, y es deliberado: usar marcas ajenas sin permiso en una web comercial es un riesgo legal
innecesario cuando estás empezando.

Cuando tengas 4–5 clínicas cliente, sustituye esos círculos por **los logotipos de tus clientes** —con
su permiso por escrito—, que es lo que hace la referencia de diseño y lo que de verdad genera confianza.
El HTML está preparado: cada círculo es un `<div class="circle">` dentro de `.circles` en la sección
`#problema`.

---

## Checklist antes de publicar

- [ ] Las 4 fotos descargadas, recortadas al tamaño indicado y comprimidas (< 400/250 KB).
- [ ] Guardadas en `assets/` con **exactamente** los nombres de este documento.
- [ ] Imagen OG creada a 1200 × 630 px y `og:image` apuntando a la URL absoluta del dominio.
- [ ] Enlaces de descarga y licencias guardados en un documento aparte, por si algún día te los piden.

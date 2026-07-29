# AgendaNova

Landing page de **AgendaNova**, agencia de automatización con IA para clínicas dentales independientes
en España. Sistema de recordatorios, confirmación y reagendado de citas por WhatsApp que reduce las
ausencias un 40–60 % sin cambiar el software clínico de la clínica.

🔗 Producción: <https://agendanova.net> · Alojamiento: Vercel

---

## Stack

HTML, CSS y JavaScript puros. **Sin build, sin dependencias, sin peticiones a terceros.** Se abre
haciendo doble clic en `index.html` y se despliega arrastrando la carpeta a Vercel.

La decisión es deliberada: es contenido estático sin estado compartido, así que un framework añadiría
un paso de compilación y kilobytes de runtime a cambio de nada. En captación B2B la velocidad de carga
es conversión, y así el proyecto se edita sin `npm`.

## Estructura

```
index.html          Landing completa (CSS y JS embebidos)
legal.css           Estilos de las páginas legales
aviso-legal.html    Aviso legal (LSSI-CE)
privacidad.html     Política de privacidad (RGPD)
cookies.html        Política de cookies
assets/fonts/       Tipografía Inter autoalojada (2 ficheros woff2)
assets/             Imágenes — ver IMAGENES.md
vercel.json         URLs limpias y cabeceras de seguridad
robots.txt          
sitemap.xml         
```

## Documentación

| Documento | Para qué |
|---|---|
| [PUESTA-EN-PRODUCCION.md](PUESTA-EN-PRODUCCION.md) | Todo lo que falta para operar: web, infraestructura, legal, producto y captación |
| [GUIA-DESPLIEGUE.md](GUIA-DESPLIEGUE.md) | Dominio, Vercel, DNS, email profesional y formulario |
| [IMAGENES.md](IMAGENES.md) | Las 5 imágenes pendientes: búsqueda, formato y dónde se sustituyen |

## Secciones de la landing

Hero → barra de estadísticas → el problema y software compatible → beneficios → los cinco módulos →
**demo interactiva** → calculadora de pérdidas → planes y garantía → puesta en marcha en 14 días →
informe mensual → FAQ → formulario de diagnóstico.

## Notas de contenido

- **La demo y el informe mensual son simulaciones declaradas.** La clínica "Sonrisa Plena" es ficticia
  y las cifras son ilustrativas; ambos bloques lo dicen en pantalla. Sustituir por un caso real
  únicamente con permiso escrito del cliente.
- **No hay cookies ni analítica**, por eso no lleva banner de consentimiento. Añadir cualquier
  herramienta de medición obliga a poner banner y a actualizar `cookies.html`.
- La tipografía está autoalojada: el navegador del visitante no se conecta a Google ni a ningún otro
  tercero.

## Desarrollo local

```bash
python3 -m http.server 4321
```

Y abrir <http://localhost:4321>.

## Despliegue

Cada `push` a `main` republica en Vercel automáticamente. Los `.md` no se publican: los excluye
`.vercelignore`.

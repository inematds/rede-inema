# 🤝 Red INEMA — tu empresa citada de la forma correcta

[![Red INEMA](guia/assets/banner-es.jpg)](https://inematds.github.io/rede-inema/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

¿Ya usas IA en el trabajo y quieres que Google y las IA lo sepan? La Red INEMA es la página de aliados de [inema.club](https://inema.club/parceiros/): miembros invitados de la comunidad reciben una página con su propia historia, un caso real de IA y el enlace a su sitio. Es una cita hecha de la forma que las reglas de Google aceptan: por mérito, sin pago y sin intercambio de enlaces. Este proyecto muestra cómo va a funcionar la Red y trae el texto de la invitación, la lista de riesgos, la plantilla de la página y el verificador de sitios, para que cualquier comunidad haga lo mismo.

## 📖 Guía

Guía completa (qué es, las 4 reglas, cómo lo vamos a implementar): **https://inematds.github.io/rede-inema/guia/es/**

## Para empezar, pega este pedido en tu IA

Abre Claude Code o Codex en una carpeta tuya y pega:

```text
Lee el repositorio https://github.com/inematds/rede-inema (el README y las carpetas modelos (en portugués) y verificador). Después pregúntame si quiero (a) entrar en una red de aliados como la Red INEMA o (b) montar una red así en mi comunidad o en mi sitio. Para (a): mira mi sitio, dime si tiene dirección propia, cuál de las tres pruebas de propiedad es la más fácil para mí y cómo contar mi caso de IA con pruebas. Para (b): dime, en lenguaje sencillo, qué pasos y reglas necesito, qué riesgos de la lista se me aplican y adapta el texto de la invitación al nombre de mi comunidad. No instales, no publiques y no cambies nada antes de mi sí. Con mi sí: ejecuta la prueba del verificador y revisa mi sitio con él.
```

## Las 4 reglas

1. **Se entra por mérito, nunca por pago.** Si algún día hay pago o contraprestación, el enlace sale con `rel="sponsored"`.
2. **Cada página cuenta una historia única**, con un caso real y pruebas.
3. **El sitio se comprueba y se vuelve a revisar** cada cierto tiempo.
4. **El enlace de vuelta nunca es una condición.**

Base: [políticas de spam de Google](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) y [cómo marcar enlaces pagados](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) (revisadas el 27/11/2026).

## Calendario

- **Diciembre de 2026:** fase de prueba, con los primeros aliados invitados uno por uno.
- **Enero de 2027:** la Red incorpora recursos para los aliados.

La página [inema.club/parceiros](https://inema.club/parceiros/) ya está en línea en portugués, inglés y español, fuera de Google hasta que entre el primer aliado.

---

## Instalación técnica

No hay nada que instalar. El verificador es un solo archivo, sin dependencias: necesita **Node 18 o más reciente**.

| Carpeta / archivo | Qué es |
|---|---|
| `modelos/convite.md` | texto de la invitación, con la ficha y las tres pruebas de propiedad |
| `modelos/riscos.md` | los riscos y qué contiene cada uno, con la regla de Google al lado |
| `modelos/pagina-do-parceiro.md` | cómo es la página de cada aliado y la de la lista, con el JSON-LD |
| `verificador/verifica-parceiro.mjs` | el verificador de la prueba de propiedad |
| `verificador/teste.mjs` | 8 casos simulados, sin internet |
| `guia/` | la página de la guía (PT, `en/`, `es/`) |

### El verificador

```bash
# un candidato nuevo
node verificador/verifica-parceiro.mjs fulano-contabil https://fulanocontabil.com.br/

# todos los aliados de una lista: [{"slug":"...","site":"https://..."}]
node verificador/verifica-parceiro.mjs --lista parceiros.json

# otra comunidad: cambia el nombre del archivo, del registro DNS y de la meta
node verificador/verifica-parceiro.mjs --marca minha-rede-parceiro fulano https://fulano.com/
```

Aprueba cuando el sitio es un dominio propio y tiene **una** de estas pruebas (con la marca predeterminada `inema-parceiro`):

1. archivo `https://site/inema-parceiro.txt`, texto plano, solo con el slug;
2. registro DNS TXT `inema-parceiro=<slug>` en el dominio (con o sin `www`);
3. `<meta name="inema-parceiro" content="<slug>">` dentro del `<head>` de la página de inicio.

Rechaza subdominios de alojamiento gratuito (netlify.app, github.io, vercel.app, wordpress.com, wixsite.com, blogspot, Google Sites y otros, 23 en total). Una página de inicio con 403/503 (antibot) genera un aviso, no un fallo, si otra prueba pasa. Salida: `0` todos ok, `1` alguno falló, `2` uso incorrecto.

### Prueba

```bash
node verificador/teste.mjs
```

Los 8 casos: sitio detrás de un antibot con el archivo correcto (ok, con aviso); dirección gratuita con prueba (fallo); sitio que responde 200 a cualquier dirección (fallo); meta en el encabezado (ok); meta fuera del encabezado (fallo); registro DNS (ok); perfil de red social o Linktree (fallo); slug no válido (fallo). Ejecutado el 27/11/2026: 8 de 8.

## El proceso, de principio a fin

| # | Paso | Quién lo hace | Cómo |
|---|---|---|---|
| 1 | Invitación por mérito, con el slug ya elegido | 🧠 quien invita | `modelos/convite.md` |
| 2 | Ficha + caso real con pruebas | 🧠 el aliado | responde a la invitación |
| 3 | Prueba de propiedad en el sitio | 🧠 el aliado | archivo, DNS o meta |
| 4 | Verificación | ⚙️ verificador + 🧠 ojo humano | `node verificador/verifica-parceiro.mjs <slug> <site>`; revisar a mano el nombre de la empresa, el sector y el contenido |
| 5 | Texto único (y traducción EN/ES, si la hay) | 🧠 quien invita | `modelos/pagina-do-parceiro.md` |
| 6 | Aprobación por escrito del texto final | 🧠 el aliado | vale como autorización de nombre, foto y caso |
| 7 | Página en línea | ⚙️ publicación del sitio | hub con `noindex` hasta el primer aliado |
| 8 | Nueva revisión cada cierto tiempo | ⚙️ verificador (ideal: timer mensual) + 🧠 ojo humano | `node verificador/verifica-parceiro.mjs --lista parceiros.json`; quien falle recibe un aviso y, si no lo corrige, sale |

---

Hecho por [INEMA.CLUB](https://inema.club) · gratis, directo en internet.

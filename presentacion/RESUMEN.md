# Presentación ejecutiva — tacto (nombre provisional)

Archivos:

- `tacto-presentacion.pptx`: PowerPoint 16:9 editable, con el guion en las notas del presentador.
- `tacto-presentacion.pdf`: la misma presentación en PDF.
- `vista-general.jpg`: vista general de las 7 diapositivas.

Duración estimada de la exposición: **4 minutos** (unos 35 s por diapositiva).

---

## Estructura

| # | Diapositiva | Mensaje principal |
|---|---|---|
| 1 | **Portada** | tacto: preséntate con un toque. |
| 2 | **Una nueva forma de presentarse** | Comparación entre la tarjeta de papel y tacto. |
| 3 | **El producto** | Frente y reverso de la tarjeta, y sus 4 componentes. |
| 4 | **¿Cómo funciona?** | 3 pasos, con el flujo real en iPhone y en Samsung. |
| 5 | **Pruébalo ahora** (demo) | QR a la demo del piloto y qué está probado y qué solo desarrollado. |
| 6 | **Una tarjeta, información siempre actualizable** | El servicio continuo, con un ejemplo de antes y después. |
| 7 | **Diseñado para generar confianza** | 6 atributos, medidas en preparación y cierre con la marca. |

La demo va en el lugar 5, justo después de explicar cómo funciona, para que la
presentación termine con la marca y el eslogan.

## Guion (también en las notas de cada diapositiva)

1. **Portada.** "Les presento tacto, una nueva forma de entregar la tarjeta
   de presentación. Es una tarjeta física, con el diseño de su empresa, que
   lleva un chip NFC. Basta acercarla a un teléfono para compartir el
   contacto profesional. Preséntate con un toque."
2. **Una nueva forma de presentarse.** La tarjeta de papel se desactualiza,
   obliga a reimprimir, se tipea a mano y termina perdida. Con tacto, se
   acerca el teléfono y se guarda el contacto, los datos se actualizan a
   distancia y no hay que instalar aplicaciones.
3. **El producto.** Al frente, la identidad corporativa. Al reverso, la
   indicación de acercar el teléfono y un QR opcional. Adentro, un chip
   NTAG215 pasivo: sin batería ni imanes, y no afecta tarjetas bancarias.
   Detrás, un perfil digital con el contacto listo para guardar.
4. **¿Cómo funciona?** Acercar la tarjeta, se abre el perfil, guardar el
   contacto. En iPhone se abre directamente para crear el contacto; en
   Samsung: "Guardar contacto" → abrir la descarga → Importar. Probado con
   teléfonos reales de ambas marcas.
5. **Pruébalo ahora.** Escanear el QR: abre la misma página que la tarjeta,
   con datos ficticios. Qué está probado con teléfonos reales y qué está
   desarrollado en el piloto.
6. **Siempre actualizable.** Personalización, configuración inicial, gestión
   de perfiles, actualización remota y soporte. Un cambio de cargo, móvil o
   correo se publica sin fabricar otra tarjeta. Aclaración: quien ya guardó
   el contacto conserva la versión que guardó.
7. **Confianza.** Fácil, compatible, seguro, privado, personalizado y
   siempre al día. Transparencia sobre lo que está en preparación. Cierre:
   "tacto: preséntate con un toque."

## Decisiones de diseño

- **Estética de producto premium:** negro (`#0B0B0D`), blanco y gris niebla
  (`#F5F5F7`), con **un solo acento naranja** (`#FF5B2E`) para el símbolo
  NFC, los números y los detalles. Alterna diapositivas oscuras (portada,
  demo, cierre) y claras (contenido).
- **Tipografía Arial** en todo el documento: limpia, de lectura fácil y
  presente en cualquier PowerPoint, así que no hay sustituciones al abrirlo.
  Títulos de 36 pt y textos de 13 a 22 pt.
- **Motivo visual repetido:** íconos lineales dentro de círculos y el punto
  naranja de la marca ("tacto.").
- **Deck estructurado:** tema propio (colores y fuentes), 4 diseños
  (portada, claro, niebla, oscuro), secciones y títulos en marcadores de
  posición. Cambiar el color de acento en el tema actualiza toda la
  presentación.
- **Sin encabezados, pies de página ni franjas decorativas.** Una idea por
  diapositiva y poco texto.
- **Imágenes:**
  - **Capturas reales del piloto:** la página pública que abre la tarjeta,
    generada con el código del repositorio (`panel-core.js` y
    `c/assets/card.js`) y con datos ficticios. El marco del teléfono es una
    ilustración.
  - **Maquetas de la tarjeta:** diseño conceptual, marcado así en las
    diapositivas 1 y 3. No es una fotografía de un producto fabricado.
  - **Código QR real:** apunta a una página pública de demostración
    (`…/nfc-contact/c/demo/`), idéntica a la que abre una tarjeta real del
    panel: solo la ficha del contacto, con datos ficticios.
  - **No se usaron imágenes generadas con IA.**

## Supuestos y criterios de veracidad

- **Nombre:** en esta conversación no se definió un nombre, así que se usó
  **tacto** como provisional, como pediste.
- **Método presentado:** la **opción 1, página adaptativa solo con URL**
  (D17), que es el método actual del proyecto. No se mencionan el método
  híbrido ni otros que se descartaron.
- **Probado con teléfonos reales:** la lectura de la tarjeta y el guardado
  del contacto en iPhone y en Samsung.
- **Desarrollado, pero sin prueba física completa:** el panel de gestión y la
  actualización remota. Se presentan como "desarrollado en el piloto", no
  como "probado".
- **En preparación** (se muestran como tal, no como disponibles): el bloqueo
  del chip contra escritura, el dominio propio verificable y el acceso
  protegido al panel.
- **QR:** se muestra como **opcional**. Abre la misma página, pero su uso
  en la tarjeta no se ha definido.
- **Funcionamiento sin internet:** **no se presenta.** La tarjeta con URL
  necesita conexión; esto queda en las notas de las diapositivas 4 y 5.
- **Impresión en PVC (Zebra ZC100):** se menciona como "impresos en PVC". En
  las notas se aclara que las pruebas de impresión están pendientes.
- **Seguridad:** no se afirma que el producto sea 100 % seguro.
  - Lo que hoy es cierto en el piloto: conexión HTTPS, la página no pide
    contraseñas ni datos bancarios, no hay rastreo ni permisos, y cada
    tarjeta se verifica al grabarla.
  - Lo demás aparece como "en preparación".
- **Aclaración honesta en la diapositiva 6:** los contactos que otra persona
  ya guardó en su teléfono no se actualizan solos.
- **Fuera de la presentación:** precios, suscripciones, modelos de negocio,
  competencia, arquitectura y roadmap.

## Antes de presentarla

- **La demo usa el dominio del piloto** (`tomasfouyet.github.io`), que se ve
  en la barra del navegador al escanear. Cuando exista un dominio propio,
  conviene regenerar el QR.
- **Lleva una tarjeta grabada** con la opción 1 para que el cliente la
  acerque a su propio teléfono.
- **Revisa las maquetas:** muestran una empresa ficticia ("Ejemplo
  Ingeniería"). Si tienes el logo del cliente, se puede rehacer la tarjeta
  con su identidad.

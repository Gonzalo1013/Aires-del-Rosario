# Mails de presentación a empresas

| Archivo | Para qué |
| --- | --- |
| `presentacion-empresas.html` | Mail diseñado con la estética del sitio. Para empresas con las que ya hubo algún contacto (una llamada, una recomendación, un cliente que pidió info). |
| `presentacion-empresas-combinar.html` | El mismo mail con `{{Nombre}}` y `{{Empresa}}`, para mandarlo con YAMM desde una planilla (ver abajo). |
| `contactos-plantilla.csv` | Columnas de la planilla de contactos para importar en Google Sheets. |
| `presentacion-empresas-corto.txt` | Versión corta en texto plano (~100 palabras). Para el primer contacto en frío: los mails cortos y sin diseño se parecen a un mail de persona a persona y llegan menos a spam. |
| `../public/email/` | Logo, foto e íconos de la firma. Se publican con el sitio y el mail las toma de `https://airesdelrosario.com.ar/email/...`. Los íconos (`icono-*.png`) son de Font Awesome Free 6.7 (licencia CC BY 4.0), pasados a PNG de 48px en el azul de marca `#124f90` sobre fondo blanco: los clientes de correo no muestran SVG. |

## Antes del primer envío

1. **Publicar el sitio** con la carpeta `public/email/`. Hasta que esté online, las imágenes del mail no cargan.
2. Reemplazar los marcadores `[Nombre]` y `[Empresa]`. La firma es siempre la de Gonzalo Arroyo y ya viene puesta.
3. Mandarse una prueba a una cuenta de Gmail y otra de Outlook/Hotmail, y abrirla también en el celular.

## Cómo mandarlo desde Gmail

1. Abrir `presentacion-empresas.html` en Chrome (doble clic).
2. `Cmd + A` y `Cmd + C` para copiar todo.
3. En Gmail, **Redactar** y pegar con `Cmd + V` en el cuerpo.
4. Completar los marcadores, el asunto y enviar.

Gmail conserva las tablas, los colores y las imágenes porque todos los estilos van inline.

## Envío desde una planilla (YAMM)

Para no reemplazar el nombre a mano en cada mail. Usa YAMM (Yet Another Mail Merge), un complemento gratuito de Google Sheets; el plan gratis manda hasta 20 mails por día.

1. En Google Sheets: **Archivo → Importar** `contactos-plantilla.csv`, borrar la fila de ejemplo y cargar los contactos. **Cada fila tiene que tener `Nombre` y `Empresa`**: si una celda queda vacía, el mail sale con "Hola, :".
2. Abrir `presentacion-empresas-combinar.html` en Chrome, copiar todo y pegarlo en un **borrador** de Gmail. En el asunto también se puede usar `{{Empresa}}`.
3. En la planilla: **Extensiones → Complementos → Descargar complementos**, instalar *Yet Another Mail Merge*.
4. **Extensiones → Yet Another Mail Merge → Start Mail Merge**, elegir el borrador.
5. Mandarse primero el **mail de prueba** que ofrece YAMM y revisar que el nombre y la empresa aparezcan bien.
6. Enviar. YAMM marca en la planilla quién lo abrió, quién respondió y quién se dio de baja.

Los nombres entre `{{ }}` tienen que coincidir **exactamente** con los títulos de las columnas (mayúsculas y tildes incluidas).

## Asuntos sugeridos

Cortos, concretos y con el nombre de la empresa:

- `Publicidad – Mantenimiento de aires para [Empresa]`
- `Publicidad – ¿Quién revisa los aires de [Empresa]?`
- `Publicidad – Aires acondicionados de [Empresa] antes del verano`

**Sobre la palabra "Publicidad":** la Disposición 4/2009 de la Dirección Nacional de Protección de Datos Personales exige que un mail publicitario enviado **sin consentimiento previo** lleve el término "publicidad" en el encabezado, además de la opción de baja y el aviso legal que ya trae el pie. Si la empresa ya pidió información o es cliente, no hace falta. Ante la duda, consultar con un abogado.

## Buenas prácticas

- **Personalizar cada envío**: el nombre de la persona y la empresa, y si se puede una línea sobre su rubro ("vi que tienen tres sucursales…").
- **Ir de a pocos**: Gmail limita los envíos diarios y marca como spam las cuentas que mandan muchos mails iguales de golpe. Unos 20 a 30 por día, personalizados.
- **Seguimiento**: si no responden, un recordatorio breve a los 4–7 días ("Te escribo de nuevo por si se perdió mi mail anterior…"). Como máximo dos seguimientos.
- **Bajas**: si alguien responde BAJA, sacarlo de la lista ese mismo día y no volver a escribirle.
- **Dirección propia**: mandar desde una casilla con el dominio del sitio (por ejemplo `contacto@airesdelrosario.com.ar`) da más confianza que una de Gmail y mejora la entrega.

# Automatización de facturación electrónica (n8n + ARCA/AFIP)

Flujo automatizado self-hosted en **n8n** que procesa solicitudes de facturación entrantes por correo electrónico, extrae y valida los datos fiscales mediante IA, registra el seguimiento en **Google Sheets** y emite comprobantes electrónicos contra los servicios de **ARCA/AFIP**, enviándolos automáticamente al cliente.

> **Nota de privacidad:** toda la documentación y la exportación del flujo están anonimizadas. No se incluyen certificados digitales, claves privadas, CUITs, correos ni comprobantes reales.

## Problema y solución
En estudios contables y PyMEs, leer pedidos por correo, calcular IVA, verificar numeración correlativa y cargar manualmente cada factura consume horas administrativas y favorece errores o duplicados. Este workflow encadena lectura, estructuración con IA, control de estado y autorización electrónica en un único pipeline trazable.

## Flujo de trabajo
1. **Ingesta de correos (Gmail):** detecta mensajes con solicitudes de facturación.
2. **Extracción y estructuración con IA (Gemini):** interpreta el texto del pedido, identifica datos fiscales, detecta tipo de comprobante (**A** o **B**) y calcula importes e impuestos/IVA en formato estructurado.
3. **Registro y prevención de duplicados (Google Sheets):** almacena cada solicitud con su estado y valida claves antes de emitir para evitar doble facturación.
4. **Autenticación ante ARCA/AFIP:** gestión de ticket de acceso (**TRA**) usando certificados X.509 / PEM en el entorno del servicio.
5. **Pre-validación de numeración:** consulta del último comprobante autorizado (`FECompUltimoAutorizado`).
6. **Emisión electrónica:** solicitud de autorización (`FECAESolicitar`) vía wrapper REST / nodos HTTP sobre el protocolo de ARCA/AFIP (compatible con [AfipSDK](https://github.com/afipsdk)).
7. **QR y entrega:** generación del código QR del comprobante en Base64 y envío automático por correo junto con actualización del estado en la planilla.
8. **Manejo de errores:** monitoreo con `Error Trigger` global para capturar fallos de API, validación o conectividad sin dejar comprobantes inconsistentes.

## Stack y componentes
- **Orquestación:** n8n (self-hosted).
- **IA:** Google Gemini para extracción y normalización de datos fiscales.
- **Productividad e integraciones:** Gmail API, Google Sheets API, HTTP Request / REST wrappers, código QR en Base64.
- **Integración fiscal:** Web Services de ARCA/AFIP (`FECompUltimoAutorizado`, `FECAESolicitar`, tickets TRA).

## Seguridad y buenas prácticas para despliegue
- Almacenar credenciales de Google, claves de Gemini y certificados X.509 / PEM únicamente en el gestor de credenciales de n8n o variables de entorno protegidas.
- Probar primero en entorno de **homologación** antes de habilitar emisión productiva.
- Mantener endurecida la instancia self-hosted de n8n (autenticación, acceso restringido y backups cifrados).
- Antes de compartir una exportación JSON del flujo, verificar que no queden IDs de planillas privadas, tokens ni direcciones reales.

## Contacto
Desarrollado por **Santiago Lacourrege** — [github.com/SantiLacu](https://github.com/SantiLacu)

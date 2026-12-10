# BIBLIA IA — MVP v1 (prototipo navegable)

## Qué incluye
- Interfaz adaptable a móvil y escritorio.
- Navegación entre Inicio, Generador de sermones, Estudio bíblico, Devocionales y Cuenta.
- Formulario del Generador de Sermones.
- Salida de demostración local para probar el flujo y copiar un bosquejo.
- Archivos base para PWA (manifest y service worker).

## Qué NO incluye todavía
- No está conectado a un modelo de IA.
- No tiene inicio de sesión, base de datos, guardado en la nube ni pagos.
- No incluye una traducción bíblica con licencia.
- No debe presentarse como producto comercial terminado.

## Probar desde Android
1. Descarga y descomprime el ZIP.
2. Sube la carpeta a un servicio de hosting estático con HTTPS (por ejemplo, un proyecto nuevo de GitHub Pages o Netlify).
3. Abre la URL publicada en Chrome Android.
4. En el menú de Chrome selecciona **Instalar aplicación** o **Añadir a pantalla principal**.

También puedes abrir `index.html` para revisar el diseño, aunque la instalación PWA requiere hosting HTTPS.

## Siguiente fase técnica
1. Crear repositorio y despliegue de prueba.
2. Añadir backend seguro para llamadas a IA (la clave API nunca va en el navegador).
3. Añadir autenticación y base de datos.
4. Añadir control de cuotas, historial y planes.
5. Revisar licencias de traducciones bíblicas antes de mostrar texto bíblico o monetizar.

## Dirección propuesta
Primero PWA responsive; después empaquetado Android. Arquitectura prevista: frontend web + backend seguro + proveedor de IA + base de datos/autenticación + pagos.

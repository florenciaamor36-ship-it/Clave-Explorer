# Clave Explorer

Gestor Android de archivos offline de **La Clave Argentina**, construido como fork de [MP Manager](https://github.com/AbdurazaaqMohammed/MP-Manager) bajo GPL-3.0. Nombre e identidad visual propios; se conservan los avisos y créditos de las obras originales.

## Enfoque

- Operaciones locales: archivos, carpetas, almacenamiento, archivos comprimidos y utilidades de APK.
- Objetivo de producto: funcionamiento offline, sin servicios online ni analítica remota.
- La integración se realiza en una rama de trabajo, manteniendo intacta la base de upstream en `main`.

## Estado actual

**Edición de trabajo en recorte offline; todavía no es un APK listo para instalar.** Se quitaron permisos de red del manifiesto, se deshabilitaron entradas visibles de conexión/servidor/LAN/MCP/vista web y descargas de paquetes/idiomas, y se desactivó la comprobación online de actualizaciones. El modo de vista HTML local del sistema no se declara compatible hasta probarlo. Falta compilar y ejecutar tests; no llamar “offline verificado” ni distribuir hasta que Actions compruebe el manifiesto del APK y pasen las pruebas.

## Licencia y atribución

Este programa deriva de MP Manager y está bajo **GNU GPL-3.0**. Si distribuimos un binario modificado, también publicaremos el código fuente correspondiente bajo GPL-3.0, con LICENSE, avisos y créditos upstream preservados. La identidad comercial de esta edición es La Clave Argentina; no es un producto oficial de MP Manager ni de sus autores.

- Proyecto upstream: https://github.com/AbdurazaaqMohammed/MP-Manager
- Licencia: [LICENSE](LICENSE)
- Versión de desarrollo: 0.1.0 (`ar.laclaveargentina.claveexplorer`)

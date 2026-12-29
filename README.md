# Clave Explorer

Gestor Android de archivos offline de **La Clave Argentina**, construido como fork de [MP Manager](https://github.com/AbdurazaaqMohammed/MP-Manager) bajo GPL-3.0. Nombre e identidad visual propios; se conservan los avisos y créditos de las obras originales.

## Enfoque

- Operaciones locales: archivos, carpetas, almacenamiento, archivos comprimidos y utilidades de APK.
- Objetivo de producto: funcionamiento offline, sin servicios online ni analítica remota.
- La integración se realiza en una rama de trabajo, manteniendo intacta la base de upstream en `main`.

## Estado actual

**Fork de trabajo en rebranding/offline; aún no es un APK listo para instalar.** Esta primera pasada cambia nombre/identificador y quita del manifiesto permisos de red y superficies servidoras detectadas. Falta compilar, revisar módulos transitivos y confirmar que las herramientas locales sigan funcionando; no asumir todavía aislamiento de red completo hasta superar esa auditoría.

## Licencia y atribución

Este programa deriva de MP Manager y está bajo **GNU GPL-3.0**. Si distribuimos un binario modificado, también publicaremos el código fuente correspondiente bajo GPL-3.0, con LICENSE, avisos y créditos upstream preservados. La identidad comercial de esta edición es La Clave Argentina; no es un producto oficial de MP Manager ni de sus autores.

- Proyecto upstream: https://github.com/AbdurazaaqMohammed/MP-Manager
- Licencia: [LICENSE](LICENSE)
- Versión de desarrollo: 0.1.0 (`ar.laclaveargentina.claveexplorer`)

# Arquitectura de Kurova_API_places

La dirección admitida es infraestructura → aplicación → dominio. Infraestructura puede implementar los puertos del dominio. cmd/api compone los adaptadores. HTTP, archivos, SQL y configuración quedan en infraestructura.

## Ramas de trabajo

- feature/place
- feature/search
- feature/import

## Revisión

Cada cambio se integra en develop con pruebas de la regla o contrato afectado. Comprobar los límites entre paquetes con PowerShell 7 desde la raíz.

~~~powershell
pwsh -File scripts/check-architecture.ps1
~~~

El archivo scripts/dependencies.json enumera las dependencias locales permitidas. Declarar una dependencia en Cargo sólo cuando se utilice. Revisar manualmente el uso de módulos estándar con efectos externos y la separación de responsabilidades dentro de cada paquete.

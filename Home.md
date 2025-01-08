# Convenciones de Nombres para Proyectos

Este documento describe las convenciones de nombres que deben seguirse para los diferentes tipos de proyectos dentro de nuestra organización. Estas convenciones aseguran que los nombres de los proyectos sean claros, consistentes y fáciles de entender.

## Convenciones Generales

- **Backend API**: `api.nombre`
- **Frontend Web**: `front.nombre`
- **Documentación**: `doc.nombre`
- **Monorepo**: `service.nombre`

## Ejemplos de Nombres para un Proyecto Completo

### Backend API

- **Nombre del Proyecto**: `smartflow-api`
- **Descripción**: Este proyecto contiene la API backend para el sistema SmartFlow.

### Frontend Web

- **Nombre del Proyecto**: `smartflow-web`
- **Descripción**: Este proyecto contiene la aplicación web frontend para el sistema SmartFlow.

### Servicio de Autenticación

- **Nombre del Proyecto**: `smartflow-auth-service`
- **Descripción**: Este proyecto contiene el servicio de autenticación para el sistema SmartFlow.

### Biblioteca de Utilidades

- **Nombre del Proyecto**: `smartflow-utils`
- **Descripción**: Este proyecto contiene una biblioteca de utilidades comunes para el sistema SmartFlow.

### Documentación

- **Nombre del Proyecto**: `smartflow-docs`
- **Descripción**: Este proyecto contiene la documentación para el sistema SmartFlow.

## Monorepo

Para proyectos que utilizan un monorepo, se debe seguir la convención `service.nombre` para nombrar los servicios individuales dentro del monorepo.

### Ejemplo de Monorepo

- **Nombre del Proyecto**: `smartflow-service`
- **Descripción**: Este proyecto contiene múltiples servicios para el sistema SmartFlow, cada uno siguiendo la convención `service.nombre`.

## Resumen

Seguir estas convenciones de nombres ayuda a mantener la claridad y consistencia en nuestros proyectos, facilitando la comprensión y el mantenimiento tanto para los desarrolladores actuales como para los futuros.



1. Claridad y Descriptividad
El nombre del proyecto debe ser claro y describir su propósito o función.
Ejemplo: smartflow-api, smartflow-backend, smartflow-frontend.
2. Consistencia
Mantén una convención de nombres consistente en todos tus proyectos.
Ejemplo: Si usas guiones para separar palabras en un proyecto (smartflow-api), usa la misma convención en otros (smartflow-backend).
3. Evitar Caracteres Especiales
Evita el uso de caracteres especiales que puedan causar problemas en diferentes sistemas de archivos o herramientas.
Ejemplo: Usa guiones (-) o guiones bajos (_) en lugar de espacios o caracteres especiales.
4. Uso de Prefijos y Sufijos
Usa prefijos o sufijos para indicar el tipo de proyecto o su propósito.
Ejemplo: api-smartflow, smartflow-service, smartflow-web.
5. Versionado
Si es necesario, incluye la versión en el nombre del proyecto.
Ejemplo: smartflow-api-v1, smartflow-backend-v2.
6. Evitar Abreviaturas Confusas
Evita abreviaturas que no sean ampliamente reconocidas o que puedan ser confusas.
Ejemplo: En lugar de sf-api, usa smartflow-api.


Ejemplos de Convenciones de Nombres
Proyecto Backend
smartflow-backend
smartflow-api
smartflow-service
Proyecto Frontend
smartflow-frontend
smartflow-web
smartflow-ui
Proyecto de Biblioteca
smartflow-lib
smartflow-utils
smartflow-sdk
Proyecto de Documentación
smartflow-docs
smartflow-manual
smartflow-guides
Ejemplo de Nombres para un Proyecto Completo
Backend API: smartflow-api
Frontend Web: smartflow-web
Servicio de Autenticación: smartflow-auth-service
Biblioteca de Utilidades: smartflow-utils
Documentación: smartflow-docs
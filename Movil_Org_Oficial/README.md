# OrgTrack Móvil

Aplicación móvil para la gestión y seguimiento de envíos de OrgTrack.

##  Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente:

- **Node.js**: Se recomienda la versión LTS más reciente.
- **Expo Go**: Instala la aplicación Expo Go en tu dispositivo móvil (Android/iOS).
  -  **Importante**: Asegúrate de que la aplicación Expo Go esté actualizada a la **última versión** disponible en la tienda de aplicaciones. Versiones antiguas pueden causar incompatibilidad con el SDK del proyecto.
- **Git**: Para clonar el repositorio.

##  Instalación

1.  Clona este repositorio:
    ```bash
    git clone <URL_DEL_REPOSITORIO>
    cd OrgTrack-Movil
    ```

2.  Instala las dependencias. Debido a conflictos de versiones con algunas librerías, es **necesario** usar el siguiente comando obligatoriamente:
    ```bash
    npm install --legacy-peer-deps
    ```
    >  **Nota**: No uses simplemente `npm install` ya que fallará.

##  Configuración de la API

El proyecto ya viene configurado para conectarse a la API de producción desplegada. No es necesario realizar configuraciones adicionales para la conexión al backend.

La configuración se encuentra en `app/config/api-config.ts`:

```typescript
export const BACKEND_CONFIG = {
  API_BASE: 'https://orgtrack.dasalas.shop/api',
};
```

##  Ejecución

Para levantar el proyecto y probarlo en tu dispositivo:

1.  Inicia el servidor de desarrollo:
    ```bash
    npx expo start
    ```

2.  Escanea el código QR que aparecerá en la terminal usando la aplicación **Expo Go** en tu dispositivo móvil:
    - **Android**: Usa la cámara de la app Expo Go o la cámara del sistema.
    - **iOS**: Usa la cámara del sistema.

## Solución de Problemas Comunes

- **Error de dependencias**: Si ves errores al instalar, recuerda usar siempre `--legacy-peer-deps`.
- **Error al abrir en Expo Go**: Si la app crashea al abrir o dice que el SDK no es compatible, actualiza la app de Expo Go desde la Play Store o App Store.
- **Limpiar caché**: Si tienes problemas extraños, intenta iniciar con caché limpia:
    ```bash
    npx expo start --clear
    ```
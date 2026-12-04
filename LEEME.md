# Clúster PGM: app para celular (GitHub Pages)

Esta carpeta solo "envuelve" la app de Apps Script para que se instale como una app en el celular. No tiene datos ni lógica propia.

## 1. Pegar la URL de la app
1. En Apps Script, andá a **Implementar → Administrar implementaciones** y copiá la URL que termina en `/exec`.
2. Abrí `index.html` y reemplazá `PEGAR_URL_EXEC` por esa URL.

## 2. Subir a GitHub
1. Entrá a github.com con la cuenta del Clúster y creá un repositorio **público** (por ejemplo `cluster-pgm`).
2. Usá **Add file → Upload files**, arrastrá todos los archivos de esta carpeta y hacé clic en **Commit changes**.
3. Andá a **Settings → Pages**. En Source elegí **Deploy from a branch**, después la rama `main` y la carpeta `/ (root)`, y hacé clic en **Save**.
4. En 1 o 2 minutos queda publicada en `https://USUARIO.github.io/cluster-pgm/`.

## 3. Avisarle a la app su dirección
En la app, entrá a **Configuración** y completá **APP_URL** con la dirección de GitHub. Así los links de los mails abren la app instalada.

## 4. Instalar en el celular
- **iPhone (Safari):** abrí la dirección, tocá **Compartir → Agregar a inicio**.
- **Android (Chrome):** abrí la dirección, tocá el menú **⋮ → Instalar app** (o "Agregar a pantalla principal").

## Actualizaciones
Cuando cambie el código, solo hay que hacer **Implementar → Administrar implementaciones → Editar → Nueva versión** en Apps Script. GitHub no se toca.

## A tener en cuenta
- Con cuentas Gmail, Google puede mostrar arriba una franja gris que dice "Esta aplicación fue creada por un usuario de Google". Es normal.
- En iPhone, Safari a veces pide volver a iniciar sesión en Google. Pasa más si el iPhone bloquea las cookies de terceros (**Ajustes → Safari**).

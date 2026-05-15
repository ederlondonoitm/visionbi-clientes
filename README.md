# Vision BI · Gestión de Clientes

Aplicación web para gestión de clientes con sincronización en tiempo real con Google Sheets. Migración de extensión Chrome a plataforma web accesible desde cualquier navegador.

**Demo:** [Desplegar en GitHub Pages / Netlify](#despliegue)

---

## Tabla de contenidos
1. [Funcionalidades](#funcionalidades)
2. [Stack tecnológico](#stack-tecnológico)
3. [Configuración de Google Sheets API](#configuración-de-google-sheets-api)
4. [Instalación y uso local](#instalación-y-uso-local)
5. [Despliegue](#despliegue)
6. [Decisiones técnicas](#decisiones-técnicas)
7. [Estructura del proyecto](#estructura-del-proyecto)

---

## Funcionalidades

- ✅ **CRUD completo de clientes** — crear, listar, editar y eliminar
- ✅ **Búsqueda en tiempo real** por nombre, documento, correo o ubicación
- ✅ **Formulario con validaciones completas** (ver tabla de campos)
- ✅ **Dígito de verificación NIT** — cálculo automático con fórmula oficial
- ✅ **Listas dependientes** — municipios filtrados por departamento
- ✅ **Sincronización Google Sheets** — lectura y escritura en tiempo real
- ✅ **Indicador de estado de conexión** en tiempo real
- ✅ **Interfaz responsiva** — funciona en móvil, tablet y desktop

---

## Stack tecnológico

| Capa | Tecnología | Justificación |
|---|---|---|
| Frontend | React 18 (CDN) | Componentes reactivos sin build step — desplegable como HTML estático |
| Estilos | CSS custom properties | Sin dependencias, control total del diseño |
| Base de datos | Google Sheets API v4 | Requisito del proyecto |
| Autenticación | API Key / OAuth 2.0 | Configurable por el usuario |
| Despliegue | GitHub Pages / Netlify | Hosting gratuito, sin backend |

---

## Configuración de Google Sheets API

### Paso 1 — Crear proyecto en Google Cloud Console

1. Ve a [https://console.cloud.google.com](https://console.cloud.google.com)
2. Crea un nuevo proyecto (ej. `visionbi-clientes`)
3. Asegúrate de que el proyecto esté seleccionado en el menú superior

### Paso 2 — Activar Google Sheets API

1. En el menú lateral: **APIs y servicios → Biblioteca**
2. Busca `Google Sheets API`
3. Haz clic en **Activar**

### Paso 3 — Generar credenciales

#### Opción A: API Key (más simple, Sheet debe ser público)

1. Ve a **APIs y servicios → Credenciales**
2. Haz clic en **+ Crear credenciales → Clave de API**
3. Copia la clave generada (formato `AIza...`)
4. Opcional: restringe la clave a la Google Sheets API y tu dominio
5. En tu Google Sheet: **Compartir → Cualquier persona con el enlace puede ver**

> ⚠️ Esta opción requiere que el Sheet sea visible públicamente. No recomendado para datos sensibles en producción.

#### Opción B: OAuth 2.0 (recomendada para producción)

1. Ve a **APIs y servicios → Pantalla de consentimiento OAuth**
2. Selecciona **Externo**, rellena nombre de app y correo
3. Agrega el scope: `https://www.googleapis.com/auth/spreadsheets`
4. Ve a **Credenciales → + Crear credenciales → ID de cliente OAuth**
5. Tipo de aplicación: **Aplicación web**
6. Agrega en "Orígenes autorizados": tu dominio (ej. `https://tuusuario.github.io`)
7. Descarga el JSON con `client_id` y `client_secret`
8. Para obtener el `access_token` inicial: usa [Google OAuth Playground](https://developers.google.com/oauthplayground/)
   - Selecciona scope `Google Sheets API v4 → spreadsheets`
   - Autoriza e intercambia por token
   - Copia el `access_token` (válido por 1 hora)

> Para una integración completa OAuth en producción, implementar el flujo PKCE en el frontend con refresh de token automático.

### Paso 4 — Crear el Google Sheet

1. Ve a [https://sheets.google.com](https://sheets.google.com) y crea un Sheet nuevo
2. Renombra la hoja a exactamente `Clientes`
3. Copia el ID del Sheet desde la URL:
   ```
   https://docs.google.com/spreadsheets/d/[ESTE_ES_EL_ID]/edit
   ```
4. La app creará automáticamente la cabecera al conectarse por primera vez:
   ```
   ID | Razon Social | Tipo de Persona | Tipo de Documento | Numero de Documento | Departamento | Municipio | Ciudad | Direccion | Telefono | Correo | Fecha de Nacimiento | Fecha de Creacion
   ```

### Paso 5 — Configurar la app

1. Abre la aplicación en tu navegador
2. Haz clic en **⚙ Configurar Sheet** (esquina superior derecha)
3. Ingresa:
   - **ID del Sheet** (obtenido en el paso anterior)
   - **Modo de autenticación**: API Key u OAuth
   - La clave/token correspondiente
4. Haz clic en **Guardar configuración**
5. La app se conectará automáticamente y cargará los clientes existentes

---

## Instalación y uso local

No requiere instalación de dependencias. Es un archivo HTML estático:

```bash
# Clonar repositorio
git clone https://github.com/tuusuario/visionbi-clientes.git
cd visionbi-clientes

# Opción 1: abrir directamente
open index.html

# Opción 2: servidor local (recomendado para evitar CORS)
npx serve .
# o
python3 -m http.server 8080
```

### Variables de entorno / configuración sensible

La configuración (Sheet ID, API Key) se guarda en `localStorage` del navegador, **nunca en el código fuente**. No hay archivo `.env` que commitear.

---

## Despliegue

### GitHub Pages (recomendado)

```bash
# En tu repositorio de GitHub:
# Settings → Pages → Source: main branch / (root)
# La app estará disponible en: https://tuusuario.github.io/visionbi-clientes
```

Agrega tu dominio de GitHub Pages como origen autorizado en las credenciales OAuth de Google Cloud Console.

### Netlify

1. Arrastra la carpeta del proyecto a [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. O conecta el repositorio de GitHub para deploys automáticos

### Vercel

```bash
npm i -g vercel
vercel
```

---

## Decisiones técnicas

### Autenticación: API Key vs OAuth 2.0

Se optó por **soportar ambas opciones** con selección en la UI:

| | API Key | OAuth 2.0 |
|---|---|---|
| Complejidad | Baja | Media |
| Seguridad | Requiere Sheet público | Sheet privado |
| Token refresh | No aplica | Manual (mejora futura) |
| Recomendado para | Pruebas/demo | Producción |

Para la prueba técnica se recomienda **API Key** por simplicidad. En producción se usaría OAuth 2.0 con flujo PKCE y refresh automático del token.

### Sin backend

La app funciona completamente en el frontend, comunicándose directamente con la Google Sheets API v4 REST. Esto elimina la necesidad de un servidor intermedio y permite hospedar gratis en GitHub Pages.

### Estructura de datos en el Sheet

El número de documento NIT se guarda como `900123456-7` (con dígito de verificación). Para otros tipos de documento se guarda el número puro. El ID es un string único generado en el cliente (`timestamp + random`).

### Manejo de filas en Sheet

Se mantiene un mapa en memoria `{ [clientId]: rowIndex }` que se sincroniza con el Sheet en cada carga. Las operaciones de actualización y eliminación usan el índice de fila exacto. Se hace un refresh post-escritura para mantener el mapa actualizado.

### Fórmula dígito de verificación NIT

```javascript
// Pesos: [71,67,59,53,47,43,41,37,29,23,19,17,13,7,3]
function calcDV(nit) {
  const weights = [71,67,59,53,47,43,41,37,29,23,19,17,13,7,3];
  const digits = String(nit).split('').map(Number);
  let sum = 0;
  for (let i = 0; i < digits.length; i++) {
    const wIdx = weights.length - digits.length + i;
    if (wIdx >= 0) sum += digits[i] * weights[wIdx];
  }
  const rest = sum % 11;
  return rest > 1 ? 11 - rest : rest;
}
// Ejemplo: calcDV(900123456) === 7 → se guarda como "900123456-7"
```

---

## Estructura del proyecto

```
visionbi-clientes/
├── index.html          # App completa (React + CSS + lógica)
└── README.md           # Este archivo
```

---

## Contacto evaluador

Para compartir el Google Sheet de prueba con el evaluador, usa **Compartir → luis.visionbi@gmail.com** con permisos de **Lectura**.

---

*Vision BI · Prueba Técnica 2026 · Confidencial*

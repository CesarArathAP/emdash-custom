# EmDash Portfolio Site

Este proyecto es un sitio web de portfolio de prueba creado con [EmDash](https://github.com/emdash-cms/emdash), un CMS nativo de Astro que almacena su esquema en la base de datos, no en el código.

## ¿Qué es EmDash?

EmDash es un CMS (Sistema de Gestión de Contenidos) diseñado específicamente para Astro, el framework web moderno. A diferencia de otros CMS, EmDash almacena la estructura de contenido (esquemas de colecciones y campos) directamente en la base de datos, permitiendo flexibilidad y dinamismo sin necesidad de cambios en el código.

### Principales Características

- **Esquema en la base de datos**: Las colecciones y campos se definen en la DB, no en el código.
- **Tablas SQL reales**: Cada colección tiene su propia tabla SQL tipada, no utiliza EAV (Entity-Attribute-Value).
- **Integración nativa con Astro**: Diseñado para funcionar perfectamente con Astro.
- **Almacenamiento flexible**: Soporta almacenamiento local o en la nube (S3, Cloudflare R2).
- **Autenticación con passkeys**: Seguridad moderna sin contraseñas.
- **Admin UI Reactiva**: Interfaz de administración construida con React.
- **Plugins extensibles**: Sistema de plugins para funcionalidades adicionales.
- **Soporte multi-entorno**: Funciona en Node.js con SQLite, PostgreSQL, o Cloudflare Workers con D1.

### Alcance

EmDash está en fase beta y es ideal para:
- Sitios web personales (blogs, portfolios, landing pages)
- Proyectos de contenido dinámico
- Equipos pequeños que necesitan un CMS headless
- Desarrolladores que quieren un CMS integrado con Astro

No es adecuado para:
- Aplicaciones enterprise a gran escala (aún en beta)
- Sitios con requisitos de alta concurrencia extrema

## Instalación y Configuración

### Prerrequisitos

- **Node.js** 22+
- **pnpm** 10+ (instálalo con `corepack enable` o `npm install -g pnpm`)
- **Git**

### Pasos de Instalación

1. **Crear el proyecto**:
   ```bash
   npm create emdash@latest
   ```
   Selecciona las opciones deseadas (Node.js, Portfolio, pnpm, etc.)

2. **Instalar dependencias**:
   ```bash
   pnpm install
   ```

3. **Configurar la base de datos**:
   ```bash
   pnpm bootstrap
   ```
   Esto inicializa la base de datos y carga datos de ejemplo.

4. **Ejecutar en desarrollo**:
   ```bash
   pnpm dev
   ```
   Abre http://localhost:4321 para ver el sitio.
   Para acceder al admin: http://localhost:4321/_emdash/admin

### Errores Comunes y Soluciones

#### Error de compilación de better-sqlite3 en Windows

**Síntoma**: Durante `pnpm install`, aparece un error como:
```
gyp ERR! find VS You need to install the latest version of Visual Studio including the "Desktop development with C++" workload.
```

**Causa**: better-sqlite3 requiere compilación nativa, pero faltan las herramientas de desarrollo de C++ y el Windows SDK.

**Solución**:
1. Instala Visual Studio Build Tools:
   ```bash
   winget install Microsoft.VisualStudio.2022.BuildTools --override "--passive --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   ```
2. Instala el Windows SDK desde: https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/
3. Vuelve a ejecutar `pnpm install`

**Nota**: Si usas Node.js 24+, es posible que no haya binarios precompilados disponibles, por lo que la compilación es obligatoria.

#### Error de corepack en Windows

**Síntoma**: `corepack enable` falla con error de permisos.

**Solución**: Instala pnpm manualmente:
```bash
npm install -g pnpm
```

#### Versión de Node.js incompatible

**Síntoma**: Errores relacionados con versiones antiguas de Node.js.

**Solución**: Asegúrate de tener Node.js 22+. Para cambiar versiones, instala nvm-windows:
```bash
winget install CoreyButler.NVMforWindows
nvm install 22
nvm use 22
```

## Estructura del Proyecto

```
my-site/
├── src/
│   ├── live.config.ts    # Configuración de colecciones y admin
│   └── ...               # Archivos de Astro
├── seed/                 # Datos iniciales
├── astro.config.mjs      # Configuración de Astro
├── package.json
└── README.md
```

## Comandos Útiles

- `pnpm dev` - Servidor de desarrollo
- `pnpm build` - Construir para producción
- `pnpm preview` - Vista previa de producción
- `pnpm seed` - Cargar datos de ejemplo
- `pnpm typecheck` - Verificación de tipos

## Contribuyendo

Este proyecto usa EmDash. Para contribuir al CMS principal, visita [emdash-cms/emdash](https://github.com/emdash-cms/emdash).

## Licencia

Este proyecto está bajo la licencia MIT.

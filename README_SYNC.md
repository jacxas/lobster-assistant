# 🔄 Sistema de Sincronización de Repositorios Lobster

## 📋 Descripción General

Este proyecto utiliza **GitHub Actions** para mantener sincronizados automáticamente los 4 repositorios relacionados con el asistente Lobster.

## 🏗️ Arquitectura de Repositorios

### Repositorios Principales
1. **lobster-assistant** (Principal / Fuente)
2. **lobster_assist_web**
3. **lobster_assistant_web**
4. **lobster-assistant-web**

### Flujo de Sincronización

```
lobster-assistant (Fuente Principal)
        |
        +---> lobster_assist_web
        |
        +---> lobster_assistant_web
        |
        +---> lobster-assistant-web
```

## ⚙️ Cómo Funciona el Workflow

### Disparadores Automáticos
- ✅ **Push a main**: Cuando haces push a la rama `main`
- ✅ **Manual**: Desde "Actions" en GitHub (workflow_dispatch)

### Proceso Step by Step

1. **Detectar cambios**: Se clona `lobster-assistant` como referencia
2. **Comparar repositorios**: Compara cambios con cada repo destino
3. **Sincronizar archivos**: Copia archivos usando rsync
4. **Crear commits**: Genera commits descriptivos automáticos
5. **Push cambios**: Empuja cambios a cada repositorio

## 📦 Qué Se Sincroniza

### ✅ Se Sincroniza
- `package.json` y `package-lock.yaml` / `pnpm-lock.yaml`
- Archivos de configuración (`.prettierrc`, `tsconfig.json`, `vite.config.ts`, etc.)
- Carpetas del proyecto (`client/`, `server/`, `shared/`, `bot/`, `src/`, `docs/`)
- Archivos de documentación (`README.md`, etc.)
- Configuración de componentes (`components.json`)
- Parches (`patches/`)

### ❌ NO Se Sincroniza
- `.git/` (historial de Git de cada repo)
- `.github/workflows/` (workflows propios de cada repositorio)
- `node_modules/` (dependencias instaladas)
- `dist/` (compilado de construcción)
- `.next/` (caché de Next.js)
- `.vercel/` (caché de Vercel)

## 🚀 Cómo Usar

### Opción 1: Sincronización Automática

1. **Haz cambios en `lobster-assistant`**
   ```bash
   git add .
   git commit -m "Your changes"
   git push origin main
   ```

2. **El workflow se ejecutará automáticamente** (ver en Actions)

3. **Los otros repos se actualizarán automáticamente** con tus cambios

### Opción 2: Sincronización Manual

1. Ve a **Actions** en GitHub
2. Selecciona **"🔄 Sincronizar Repositorios Lobster"**
3. Click en **"Run workflow"**
4. Selecciona la rama: `main`
5. Click en **"Run workflow"**

### Ver Logs de Sincronización

1. Ve a **Actions** en GitHub
2. Haz click en el último workflow que se ejecutó
3. Expande los pasos para ver detalles

## 📊 Monitoreo y Logs

### Entender los Logs del Workflow

**Salida Exitosa:**
```
✅ Cambios sincronizados en lobster_assist_web
ℹ️ No hay cambios para sincronizar en lobster_assistant_web
✅ Cambios sincronizados en lobster-assistant-web
```

**Información en Logs:**
- ✅ Qué repositorio se sincronizó
- 🔍 Archivos que cambiaron
- ⏰ Commit que disparó la sincronización
- 👤 Usuario que hizo el cambio

## ⚠️ Consideraciones Importantes

### 1. Conflictos de Merge

**¿Qué ocurre si hay conflictos?**
- El workflow usa rsync (no git merge)
- Se toman los archivos de la fuente (`lobster-assistant`)
- Los cambios locales se sobrescriben
- Se crea un commit descriptivo

**Si necesitas cambios locales en un repo:**
- Excluye ese repo de la sincronización
- Modifica `.github/workflows/sync-repos.yml`

### 2. Permisos Necesarios

Asegúrate de que:
- ✅ El token `GITHUB_TOKEN` tiene permisos de lectura/escritura
- ✅ Los repositorios tienen branch protection deshabilitado o configurado correctamente
- ✅ El usuario tiene acceso a todos los repositorios

### 3. Archivos Únicos por Repositorio

Si un repositorio tiene archivos únicos importantes:

**Opción A: Crear `.syncignore`** (si lo implementas)
```
README_UNIQUE.md
special-config.json
```

**Opción B: Modificar rsync en el workflow**
```bash
rsync ... --exclude='special-file.md' ...
```

## 🔧 Personalización

### Cambiar la Frecuencia de Sincronización

Ahora: Solo cuando haces push a `main`

Para agregar una ejecución programada, edita `.github/workflows/sync-repos.yml`:

```yaml
on:
  push:
    branches:
      - main
  schedule:
    - cron: '0 0 * * *'  # Ejecutar diariamente a las 00:00 UTC
  workflow_dispatch:
```

**Ejemplos de Cron:**
- `0 * * * *` = Cada hora
- `0 0 * * *` = Diariamente a las 00:00 UTC
- `0 0 * * 0` = Semanalmente los lunes
- `0 */6 * * *` = Cada 6 horas

### Agregar Más Repositorios

1. Edita `.github/workflows/sync-repos.yml`
2. Agrega a la matriz:

```yaml
strategy:
  matrix:
    include:
      - repo: tu-nuevo-repo
        url: https://github.com/jacxas/tu-nuevo-repo.git
      - repo: otro-repo
        url: https://github.com/jacxas/otro-repo.git
```

### Excluir Archivos Específicos

En el paso `rsync`, agrega `--exclude`:

```bash
rsync -av --delete \
  --exclude='.git' \
  --exclude='.github/workflows' \
  --exclude='node_modules' \
  --exclude='dist' \
  --exclude='TU_ARCHIVO_UNICO.md' \
  ../ ./
```

## 📝 Estructura de Commits Automáticos

Cada sincronización genera un commit con esta estructura:

```
🔄 Sincronización automática desde lobster-assistant

- Actualización de archivos de configuración
- Sincronización de dependencias
- Alineación de estructura de proyecto

Triggered by: abc123def456789
```

**Información del commit:**
- Emoji de sincronización
- Repositorio origen
- Cambios realizados
- SHA del commit que disparó la sincronización

## 🐛 Solución de Problemas

### El workflow no se ejecuta

**Causas posibles:**
- Archivo `.github/workflows/sync-repos.yml` no está en la rama `main`
- Los permisos del token son insuficientes
- El repositorio está archivado

**Solución:**
```bash
# Verificar que el archivo existe
git log --follow .github/workflows/sync-repos.yml

# Verificar permisos
echo "Revisa Settings > Actions > General > Workflow permissions"
```

### Error: "Permission denied"

**Causa:** `GITHUB_TOKEN` sin permisos

**Solución:**
1. Ve a **Settings** del repositorio
2. **Actions** > **General**
3. Bajo "Workflow permissions", selecciona **"Read and write permissions"**
4. Guarda cambios

### Sincronización incompleta

**Debug:**
1. Revisa logs en **Actions**
2. Busca líneas con "❌" o "Error"
3. Verifica que rsync está correctamente configurado
4. Comprueba que no hay conflictos de permisos

### Los cambios no se aplican en algunos repos

**Causas posibles:**
- Branch protection en `main` requiere PR
- Token sin permisos
- El repositorio está archivado

**Solución:**
```bash
# Verifica las reglas de protección de rama
# En GitHub: Settings > Branches > Branch protection rules

# Desactiva o configura permitir pushes automatizados
```

## 🔐 Seguridad

### Best Practices

1. **Usa tokens específicos**
   - No uses tokens personales
   - GitHub Actions proporciona `GITHUB_TOKEN` automáticamente

2. **Limita permisos**
   - Solo `contents: write` si es necesario
   - No des permisos de admin

3. **Monitorea cambios**
   - Revisa los logs regularmente
   - Crea alertas para fallos

4. **Control de rama**
   - Usa branch protection en `main`
   - Requiere reviews para cambios manuales

## 📞 Soporte y Contacto

Si encuentras problemas:

1. **Revisa los logs** en Actions
2. **Verifica permisos** en Settings
3. **Comprueba la configuración** del workflow
4. **Consulta la documentación** de GitHub Actions

---

**Última actualización:** 2026-06-06
**Creado por:** Lobster Automation System

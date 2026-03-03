
---

### **Estilos y Temas (Tailwind CSS)**
```markdown
# 🎨 Estilos y Temas - Tailwind CSS

## Configuración

### tailwind.config.js
```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f0fdf4',
          500: '#10B981', // Verde principal
          600: '#059669',
          700: '#047857'
        },
        secondary: {
          500: '#3B82F6' // Azul
        }
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif']
      }
    }
  },
  plugins: []
}
```

## Paleta de Colores CanchApp

- **Primary Green:** `#10B981` - Botones principales, marcadores
- **Secondary Blue:** `#3B82F6` - Enlaces, estado activo
- **Gray Scale:** Tailwind default - Textos, backgrounds
- **Success:** `#10B981` - Confirmaciones
- **Error:** `#EF4444` - Errores, cancelaciones
- **Warning:** `#F59E0B` - Alertas

## Componentes Reutilizables

### Botones
```jsx
// Botón Primario
<button className="bg-primary-500 hover:bg-primary-600 text-white px-6 py-3 rounded-lg">
  Reservar
</button>

// Botón Secundario
<button className="bg-white border-2 border-primary-500 text-primary-500 px-6 py-3 rounded-lg">
  Ver Detalles
</button>
```

### Cards
```jsx
<div className="bg-white rounded-lg shadow-md hover:shadow-xl transition-shadow p-4">
  {/* Contenido */}
</div>
```

## Responsive Design

```jsx
{/* Mobile-first approach */}
<div className="
  grid 
  grid-cols-1      /* Mobile */
  md:grid-cols-2   /* Tablet */
  lg:grid-cols-3   /* Desktop */
  gap-4
">
```

## Utilities Personalizadas

```css
/* src/index.css */
@layer utilities {
  .card-hover {
    @apply transition-all duration-300 hover:scale-105 hover:shadow-xl;
  }
  
  .btn-primary {
    @apply bg-primary-500 hover:bg-primary-600 text-white font-semibold py-2 px-4 rounded-lg transition-colors;
  }
}
```
```

---

### 8. **Deployment (Despliegue en Vercel)**
```markdown
# 🚀 Despliegue en Vercel

## Configuración Inicial

### 1. Preparar el Proyecto

Crear `vercel.json` en la carpeta `canchapp/`:

```json
{
  "version": 2,
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "routes": [
    {
      "src": "/[^.]+",
      "dest": "/",
      "status": 200
    }
  ]
}
```

### 2. Configurar Variables de Entorno en Vercel

En **Settings → Environment Variables**:

```
VITE_API_BASE_URL=https://api.canchapp.com/api
VITE_MAPBOX_ACCESS_TOKEN=pk.eyJ1...
```

⚠️ **Importante:** Actualizar URL restrictions en Mapbox:
```
https://canchapp.vercel.app/*
https://*.vercel.app/*
```

## Deploy con GitHub

### 1. Conectar Repositorio
- Ve a [vercel.com/new](https://vercel.com/new)
- Conecta el repo `CanchaAppWeb`
- **Root Directory:** [canchapp](http://_vscodecontentref_/1)
- Framework: Vite (auto-detectado)

### 2. Build Settings
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- **Install Command:** `npm install`

### 3. Deploy Automático
Cada push a `main` despliega automáticamente.

## URLs del Proyecto

- **Production:** https://canchapp.vercel.app
- **Preview (branches):** https://canchapp-[branch].vercel.app

## Comandos CLI

```bash
# Instalar Vercel CLI
npm i -g vercel

# Deploy manual
vercel

# Deploy a producción
vercel --prod

# Ver logs
vercel logs
```

## Troubleshooting

### Error: "vite: command not found"
- Verificar que **Root Directory** esté configurado como [canchapp](http://_vscodecontentref_/2)

### Error: Variables de entorno undefined
- Asegurarse que las variables empiezan con `VITE_`
- Verificar en Vercel Dashboard → Settings → Environment Variables
- Hacer redeploy después de agregar variables

### Error 404 en rutas
- Verificar que `vercel.json` tiene las rutas configuradas correctamente
```

---

### 9. **Guía de Contribución**
```markdown
# 👥 Guía de Contribución

## Flujo de Trabajo Git

### Branches

- `main` - Producción estable
- `develop` - Integración de features
- `feature/[nombre]` - Nuevas funcionalidades
- `bugfix/[nombre]` - Correcciones

### Crear una Feature

```bash
# Desde develop
git checkout develop
git pull origin develop

# Crear branch
git checkout -b feature/agregar-filtros

# Desarrollar...
# Commits frecuentes
git add .
git commit -m "feat: agregar filtro por precio"

# Push
git push origin feature/agregar-filtros

# Crear Pull Request a develop
```

## Convenciones de Código

### Naming Conventions

```javascript
// Componentes: PascalCase
const CanchaCard = () => {}

// Functions/Variables: camelCase
const fetchCanchas = async () => {}
const totalReservas = 10;

// Constants: UPPER_SNAKE_CASE
const API_TIMEOUT = 10000;

// Files: PascalCase para componentes, camelCase para utils
CanchaCard.jsx
apiService.js
```

### Commits

Seguir [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: agregar componente de calendario
fix: corregir bug en geolocalización
docs: actualizar README
style: formatear código
refactor: optimizar renderizado de mapa
test: agregar tests para reservas
```

## Code Review Checklist

- [ ] El código sigue las convenciones establecidas
- [ ] No hay console.logs en producción
- [ ] Componentes tienen PropTypes/TypeScript
- [ ] No hay código duplicado
- [ ] Responsive design verificado
- [ ] Performance optimizado (memoization, lazy loading)
- [ ] Accesibilidad considerada (a11y)

## Testing (Futuro)

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Coverage
npm run test:coverage
```
```

---

### 10. **FAQ y Troubleshooting**
```markdown
# ❓ FAQ y Troubleshooting

## Preguntas Frecuentes

### ¿Cómo obtener un token de Mapbox?

1. Crear cuenta en [mapbox.com](https://www.mapbox.com/)
2. Ir a [Account → Access Tokens](https://account.mapbox.com/access-tokens/)
3. Copiar el token default o crear uno nuevo
4. Agregar URL restrictions para seguridad

### ¿Cómo configurar Backend local?

Consulta la documentación del backend en:
[Backend Wiki](link-to-backend-wiki)

### ¿El MVP incluye pagos?

No. El MVP se enfoca en descubrimiento y reservas. Los pagos se implementarán en versiones futuras.

## Problemas Comunes

### El mapa no carga

**Causas:**
- Token de Mapbox inválido
- Variable de entorno no configurada
- Restricciones de URL en Mapbox

**Solución:**
```javascript
// Verificar que el token esté configurado
console.log(import.meta.env.VITE_MAPBOX_ACCESS_TOKEN);

// Debe retornar: pk.eyJ1...
```

### Error de CORS al llamar API

**Causa:** Backend no permite requests desde `localhost:5173`

**Solución (Backend Django):**
```python
# settings.py
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
    "http://127.0.0.1:5173",
]
```

### Build falla en Vercel

**Causa:** Variables de entorno no configuradas

**Solución:**
1. Vercel Dashboard → Settings → Environment Variables
2. Agregar todas las variables `VITE_*`
3. Redeploy

### Estilos de Tailwind no se aplican

**Causa:** Archivos no incluidos en `content` de `tailwind.config.js`

**Solución:**
```javascript
// tailwind.config.js
content: [
  "./index.html",
  "./src/**/*.{js,jsx,ts,tsx}", // Asegurar que incluye .jsx
]
```

## Contacto del Equipo

- **Product Owner:** Julian Alejandro Muñoz Perez
- **Repositorio:** [github.com/cuybyter-alt/CanchaAppWeb](https://github.com/cuybyter-alt/CanchaAppWeb)
- **Email:** [email del equipo]
```

---

## 📝 Checklist para Crear la Wiki

- [ ] Crear repositorio wiki en GitHub o usar GitHub Wiki
- [ ] Escribir Home con visión general
- [ ] Documentar Getting Started con pasos claros
- [ ] Explicar arquitectura y decisiones técnicas
- [ ] Listar y documentar componentes principales
- [ ] Documentar integración con Mapbox
- [ ] Explicar comunicación con API Backend
- [ ] Documentar sistema de estilos Tailwind
- [ ] Guía completa de deployment
- [ ] Establecer guía de contribución
- [ ] Crear sección FAQ/Troubleshooting
- [ ] Agregar diagramas (arquitectura, flujo de datos)
- [ ] Incluir screenshots del MVP
- [ ] Mantener actualizada con cada sprint

---

## 🎯 Recomendaciones Finales

1. **Usa Markdown** para toda la documentación
2. **Agrega ejemplos de código** reales del proyecto
3. **Incluye screenshots** de la UI actual
4. **Mantén actualizada** la wiki con cada sprint
5. **Versiona la documentación** junto con el código
6. **Crea diagramas visuales** (puedes usar Mermaid en GitHub)
7. **Documenta las decisiones** arquitectónicas (ADR - Architecture Decision Records)

¿Necesitas que desarrolle alguna sección específica con más detalle o agregarías algo más basado en las características actuales del proyecto?---

## 📝 Checklist para Crear la Wiki

- [ ] Crear repositorio wiki en GitHub o usar GitHub Wiki
- [ ] Escribir Home con visión general
- [ ] Documentar Getting Started con pasos claros
- [ ] Explicar arquitectura y decisiones técnicas
- [ ] Listar y documentar componentes principales
- [ ] Documentar integración con Mapbox
- [ ] Explicar comunicación con API Backend
- [ ] Documentar sistema de estilos Tailwind
- [ ] Guía completa de deployment
- [ ] Establecer guía de contribución
- [ ] Crear sección FAQ/Troubleshooting
- [ ] Agregar diagramas (arquitectura, flujo de datos)
- [ ] Incluir screenshots del MVP
- [ ] Mantener actualizada con cada sprint

---

## 🎯 Recomendaciones Finales

1. **Usa Markdown** para toda la documentación
2. **Agrega ejemplos de código** reales del proyecto
3. **Incluye screenshots** de la UI actual
4. **Mantén actualizada** la wiki con cada sprint
5. **Versiona la documentación** junto con el código
6. **Crea diagramas visuales** (puedes usar Mermaid en GitHub)
7. **Documenta las decisiones** arquitectónicas (ADR - Architecture Decision Records)

¿Necesitas que desarrolle alguna sección específica con más detalle o agregarías algo más basado en las características actuales del proyecto?
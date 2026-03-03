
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
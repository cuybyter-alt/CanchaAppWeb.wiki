# 🏗️ Arquitectura del Frontend

## Stack Tecnológico

### Core
- **Framework:** React 18 con Vite
- **Lenguaje:** JavaScript (ES6+)
- **Styling:** Tailwind CSS 3.x
- **Routing:** React Router DOM v6

### Librerías Principales
- **Mapbox GL:** Visualización geolocalizada de canchas
- **Axios:** Cliente HTTP para API
- **React Icons:** Iconografía

## Estructura de Carpetas
```
canchapp/
├── public/          # Archivos estáticos
├── src/
│   ├── assets/      # Imágenes, fuentes
│   ├── components/  # Componentes reutilizables
│   │   ├── common/  # Componentes comunes
│   │   ├── layout/  # Navbar, Sidebar, Footer
│   │   └── map/     # Componentes del mapa
│   ├── pages/       # Páginas de la aplicación
│   ├── services/    # Servicios API
│   ├── hooks/       # Custom hooks
│   ├── utils/       # Utilidades
│   ├── config/      # Configuraciones
│   ├── App.jsx      # Componente principal
│   └── main.jsx     # Entry point
├── .env.local       # Variables de entorno
└── package.json
```


## Decisiones Arquitectónicas

### ¿Por qué React + Vite?
- **Rendimiento:** HMR instantáneo
- **Productividad:** Experiencia de desarrollo optimizada
- **Ecosistema:** Amplia comunidad y librerías
- **Escalabilidad:** Arquitectura basada en componentes

### ¿Por qué Tailwind CSS?
- **Velocidad de desarrollo:** Utility-first approach
- **Consistencia:** Sistema de diseño predefinido
- **Responsive:** Mobile-first por defecto
- **Bundle size:** PurgeCSS elimina CSS no utilizado
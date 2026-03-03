# 🚀 Guía de Inicio - CanchApp Frontend

## Prerrequisitos
- Node.js >= 18.x
- npm >= 9.x
- Git
- Cuenta de Mapbox (para token de API)

## Instalación Local

### 1. Clonar el repositorio
```bash
git clone https://github.com/cuybyter-alt/CanchaAppWeb.git
cd CanchaAppWeb/canchapp
```

### 2. Instalar dependencias
```bash
npm install
```

### 3. Configurar variables de entorno
Crear archivo `.env.local`:
```env
VITE_API_BASE_URL=http://localhost:8000/api
VITE_MAPBOX_ACCESS_TOKEN=tu_token_aqui
```

### 4. Ejecutar en desarrollo
```bash
npm run dev
```

Abre [http://localhost:5173](http://localhost:5173)

## Scripts Disponibles
- `npm run dev` - Servidor de desarrollo
- `npm run build` - Build de producción
- `npm run preview` - Preview del build
- `npm run lint` - Linter de código
```
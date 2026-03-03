# 🧩 Componentes Principales

## Layout Components

### Navbar
**Ubicación:** `src/components/layout/Navbar.jsx`

Barra de navegación principal con logo, enlaces y acceso a perfil.

```jsx
<Navbar>
  - Logo CanchApp
  - Enlaces: Home, Explorar, Mis Reservas
  - Botón Login/Perfil
</Navbar>
```

### Sidebar
**Ubicación:** `src/components/layout/Sidebar.jsx`

Panel lateral con filtros de búsqueda de canchas.

**Funcionalidades:**
- Filtro por ciudad
- Filtro por rango de precio
- Filtro por disponibilidad horaria
- Búsqueda por nombre

---

## Map Components

### MapView
**Ubicación:** `src/components/map/MapView.jsx`

Componente principal del mapa con integración de Mapbox GL.

**Props:**
```typescript
{
  center: [longitude, latitude],
  zoom: number,
  markers: Array<Marker>,
  onMarkerClick: (markerId) => void
}
```

**Features:**
- Geolocalización del usuario
- Marcadores interactivos de canchas
- Popups con información básica
- Controles de navegación y zoom

### MarkerPopup
**Ubicación:** `src/components/map/MarkerPopup.jsx`

Popup que se muestra al hacer clic en un marcador.

**Información mostrada:**
- Nombre del complejo
- Dirección
- Precio por hora
- Botón "Ver detalles"

---

## Feature Components

### CanchaCard
**Ubicación:** `src/components/common/CanchaCard.jsx`

Card para mostrar información de una cancha en listas.

**Props:**
```typescript
{
  id: string,
  nombre: string,
  direccion: string,
  precio: number,
  imagen: string,
  disponibilidad: boolean,
  rating: number
}
```

### CalendarioReservas
**Ubicación:** `src/components/reservas/CalendarioReservas.jsx`

Calendario interactivo para selección de fecha y hora.

**Funcionalidades:**
- Vista mensual/semanal
- Horarios disponibles en tiempo real
- Validación de horarios ocupados
- Selección de duración (1-2 horas)
```
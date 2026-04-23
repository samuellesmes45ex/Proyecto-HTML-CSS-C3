# UberX × SpaceX — Space Rides

Aplicación web mobile-first que simula reservas de viajes espaciales.
Alianza ficticia entre UberX y SpaceX.

## Tecnologías

- HTML5 semántico
- CSS3 puro (sin frameworks ni librerías)
- Sin JavaScript

## Estructura

```
/
├── index.html              → Redirección a splash
├── /screens/
│   ├── splash.html         → Pantalla de carga
│   ├── home.html           → Inicio con destinos
│   ├── travel.html         → Mapa + bottom sheet
│   ├── booking.html        → Resumen de reserva
│   ├── payment-methods.html→ Métodos de pago
│   └── receipt.html        → Recibo de viaje
├── /css/
│   ├── app.css             → Design system + tokens
│   ├── utils.css           → Helpers de layout
│   └── components.css      → Componentes reutilizables
└── /assets/
    ├── /img/
    ├── /icons/
    └── /fonts/
```

## Navegación

La navegación es **multipágina real** mediante `<a href="...">`:

```
splash.html → home.html → travel.html → payment-methods.html → receipt.html
```

## Cómo ejecutar

1. Clonar o descargar el repositorio
2. Abrir `index.html` en el navegador
   - Con Live Server (VS Code): click derecho → Open with Live Server
   - O simplemente abrir el archivo directamente en el navegador

## Features CSS-only

| Feature | Uso |
|---|---|
| `backdrop-filter: blur()` | Glassmorphism en cards |
| `input[type=checkbox]:checked` | Bottom sheet expandible |
| `input[type=range]` | Swipe to confirm |
| `@keyframes` | Animaciones de entrada |
| `clamp()` | Tipografía fluida |
| `:focus-visible` | Accesibilidad de teclado |

## Rama de trabajo

`feature/ux-spacex-travel`

## Convención de commits

```
feat(splash): pantalla de carga con trazo orbital
feat(home): layout con destinos y acciones rápidas
feat(travel): bottom sheet CSS-only expandible
feat(payment): lista de métodos con badge default
feat(receipt): recibo con flight details
```

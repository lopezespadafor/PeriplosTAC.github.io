# Periplos TAC - Sitio Web Corporativo

## Descripción General

Sitio web corporativo profesional para PERIPLOS-TOPOGRAFÍA APLICADA A LA CONSTRUCCIÓN SL, empresa de topografía y levantamientos para la construcción ubicada en Granada, España. El sitio web presenta los servicios, proyectos realizados y facilita el contacto directo con la empresa.

## Preferencias del Usuario

- Estilo de comunicación: Lenguaje simple y cotidiano
- Diseño: Aspecto serio y profesional
- Colores: Esquema oscuro con acentos dorados/cobre

## Arquitectura del Proyecto

### Stack Tecnológico

**Frontend**: HTML5 + CSS3 + JavaScript Vanilla
- Sin frameworks ni librerías externas
- Diseño responsive mobile-first
- Carga rápida y simple de mantener

### Estructura de Archivos

```
PeriplosTACcom/
├── index.html              # Página principal
├── styles.css              # Estilos globales
├── favicon.svg             # Icono del sitio
└── attached_assets/
    └── stock_images/       # Imágenes del proyecto
```

### Diseño y Estilos

**Esquema de Colores**:
- Background: #0f172a (azul marino oscuro)
- Texto: #f1f5f9 (blanco apagado)
- Primary: #c47f17 (dorado/cobre)
- Accent: #d4900f (dorado brillante)
- Cards: #1e293b (azul oscuro)
- Border: #334155 (gris azulado)

**Componentes Principales**:
- Header fijo con logo SVG profesional
- Navegación responsive con menú móvil
- Hero section con imagen de fondo
- Secciones: Sobre nosotros, Servicios, Catastro, Proyectos, Contacto
- Footer con información de contacto
- Botón flotante de WhatsApp

### Características

**Logo Profesional**: 
- Icono SVG de topografía (hexágono con punto central y líneas)
- Tipografía en dos líneas: "PERIPLOS" y "TOPOGRAFÍA"

**Navegación**:
- Sobre nosotros
- Servicios
- Proyectos  
- Contacto (botón destacado)
- WhatsApp (enlace directo)

**Integración WhatsApp**:
- Número: +34 625 33 58 15
- Enlace directo: wa.me/34625335815
- Botón flotante verde en la esquina inferior derecha

**Información de Contacto**:
- Teléfono: 625 33 58 15
- Email: contacto@periplos.es
- Dirección: Calle Martin Luther King, 82, 18210 Peligros, Granada
- Horario: Lun-Vie 09:00–18:00

**Servicios Ofrecidos**:
1. Levantamientos topográficos
2. Replanteos y control de obra
3. MDT, volúmenes y cubicaciones
4. Asesoramiento técnico y apoyo
5. Catastro y Registro

**Proyectos Destacados**:
- Urbanización residencial Peligros (2024)
- Edificio residencial Granada Centro (2024)
- Cubicación de movimiento de tierras (2023)
- Certificación catastral vivienda unifamiliar (2024)

### Servidor de Desarrollo

**Workflow**: Web Server
- Comando: `python3 -m http.server 5000`
- Puerto: 5000
- Tipo: Servidor HTTP simple para archivos estáticos

### Responsive Design

**Breakpoints**:
- Desktop: > 880px (menú completo visible)
- Mobile: ≤ 880px (menú hamburguesa)
- Grids adaptativos con auto-fit/minmax

### Interactividad JavaScript

- Toggle de menú móvil
- Scroll suave a secciones (smooth scroll)
- Animaciones hover en cards
- Enlaces de WhatsApp y teléfono funcionales

## Actualizaciones Recientes

**Fecha**: Octubre 2025

**Cambios Implementados**:
1. Conversión de Next.js a HTML/CSS estático
2. Nuevo diseño oscuro profesional y serio
3. Logo SVG profesional con icono de topografía
4. Actualización de número de WhatsApp a +34 625 33 58 15
5. Cambio de "Sobre" a "Sobre nosotros" en navegación
6. Optimización de rutas de imágenes
7. Mejora de estilos con efectos hover y transiciones

## Información Legal

**Empresa**: PERIPLOS TOPOGRAFÍA APLICADA A LA CONSTRUCCIÓN SL
**CIF**: B18505925
**Ubicación**: Peligros, Granada, España

# 🏛️ Plataforma Digital - Municipalidad de Quetzaltenango

Demo funcional de la Fase 1 del proyecto de plataforma web municipal para la Municipalidad de Quetzaltenango (Xela), Guatemala.

## 🎯 Descripción

Este es un prototipo completamente funcional que demuestra las capacidades de la **Fase 1: Plataforma Web Municipal (Estática)** del proyecto propuesto. Incluye todas las funcionalidades core sin el módulo de pagos en línea.

## ✨ Características Implementadas

### 📄 Páginas Principales
- **Inicio**: Hero section, accesos rápidos, mensaje del alcalde y últimas noticias
- **Trámites**: Catálogo completo con buscador, requisitos y costos
- **Noticias**: Grid de noticias con imágenes y categorías
- **Transparencia**: Presupuestos, compras y documentos públicos
- **Directorio**: Listado de dependencias municipales con contactos
- **Tickets**: Sistema de quejas, sugerencias y solicitudes
- **Contacto**: Información de contacto y mapa de ubicaciones

### 🎨 Diseño
- ✅ Colores institucionales (azul y dorado)
- ✅ Responsive design (móvil, tablet, desktop)
- ✅ Tipografía Inter (profesional y legible)
- ✅ Imágenes de Unsplash (público dominio)
- ✅ Layout consistente con header y footer

### 🚀 Funcionalidades
- ✅ Botón flotante de WhatsApp
- ✅ Botón de chatbot (demo con alert)
- ✅ Buscador de trámites en tiempo real
- ✅ Formulario de tickets con generación de número
- ✅ Datos de prueba en JSON
- ✅ Navegación responsive con menú móvil

### 📊 Datos de Prueba
Todos los datos están centralizados en `/src/data/mockData.json`:
- Información municipal
- 3 noticias de ejemplo
- 5 trámites municipales
- 5 dependencias
- Datos de transparencia
- Ubicaciones de servicios

## 🛠️ Stack Tecnológico

- **Framework**: Astro 4.0
- **Lenguaje**: JavaScript (Astro components)
- **Estilos**: CSS puro (sin frameworks)
- **Fuentes**: Google Fonts (Inter)
- **Imágenes**: Unsplash (públicas)

## 📦 Instalación

```bash
# Clonar repositorio
git clone https://github.com/tu-usuario/muni-xela-demo.git
cd muni-xela-demo

# Instalar dependencias
npm install

# Ejecutar en desarrollo
npm run dev

# Construir para producción
npm run build

# Previsualizar build
npm run preview
```

## 🌐 Despliegue

### GitHub Pages

1. Actualiza `astro.config.mjs` con tu usuario:
```javascript
export default defineConfig({
  site: 'https://TU-USUARIO.github.io',
  base: '/muni-xela-demo',
});
```

2. Habilita GitHub Pages en Settings > Pages > Source: GitHub Actions

3. Push al repositorio activará el deploy automático

### Netlify / Vercel

Conecta el repositorio y despliega automáticamente. No requiere configuración adicional.

## 📁 Estructura del Proyecto

```
muni-xela-demo/
├── src/
│   ├── data/
│   │   └── mockData.json          # Datos de prueba
│   ├── layouts/
│   │   └── BaseLayout.astro       # Layout principal
│   ├── pages/
│   │   ├── index.astro            # Página de inicio
│   │   ├── tramites.astro         # Catálogo de trámites
│   │   ├── noticias.astro         # Noticias municipales
│   │   ├── transparencia.astro    # Portal de transparencia
│   │   ├── directorio.astro       # Directorio municipal
│   │   ├── tickets.astro          # Sistema de tickets
│   │   └── contacto.astro         # Página de contacto
│   └── public/                    # Assets estáticos
├── astro.config.mjs               # Configuración de Astro
├── package.json
└── README.md
```

## 🎨 Personalización

### Colores
Los colores están definidos en variables CSS en `BaseLayout.astro`:
```css
:root {
  --blue-primary: #1e40af;
  --blue-dark: #1e3a8a;
  --gold: #d97706;
  /* ... */
}
```

### Datos
Edita `/src/data/mockData.json` para cambiar:
- Información de contacto
- Noticias
- Trámites
- Dependencias
- Presupuestos

### Imágenes
Reemplaza las URLs de Unsplash en `mockData.json` con tus propias imágenes.

## 🚧 Funcionalidades No Implementadas (Fase 2)

Las siguientes funcionalidades muestran mensajes de "próximamente":
- Pagos en línea
- Pasarela bancaria
- Descarga de estados de cuenta
- Firma electrónica
- Chatbot con IA (solo demo)
- Artículos completos de noticias
- Descarga de documentos PDF

Estas son parte de la **Fase 2: Pagos y Trámites en Línea** del proyecto real.

## 📝 Notas para la Presentación

Este demo es ideal para:
- ✅ Demostrar la UI/UX de la plataforma
- ✅ Validar el diseño responsive
- ✅ Mostrar la navegación y estructura
- ✅ Presentar a stakeholders sin backend
- ✅ Obtener feedback temprano

**No incluye**:
- ❌ Backend funcional
- ❌ Base de datos
- ❌ Autenticación
- ❌ Integración con sistemas municipales
- ❌ Pagos reales

## 🤝 Contribuciones

Este es un proyecto de demostración. Para sugerencias o mejoras, abre un issue en el repositorio.

## 📄 Licencia

Este proyecto es un demo para propósitos de presentación. El código es de uso libre para la Municipalidad de Quetzaltenango.

## 📞 Contacto

Para más información sobre la implementación completa del proyecto, contacta al equipo de desarrollo.

---

**Desarrollado con ❤️ para la Municipalidad de Quetzaltenango**

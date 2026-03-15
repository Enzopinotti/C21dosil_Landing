# 🏠 Century 21 Dosil - Plataforma Inmobiliaria

Bienvenido al repositorio de la plataforma web de **Century 21 Dosil**. Esta aplicación ha sido desarrollada para ofrecer una experiencia premium en la búsqueda y gestión de propiedades inmobiliarias, combinando un diseño moderno con funcionalidades robustas. Desarrollado en Fedes Consultora (www.fedes.ai).

## 🚀 Características Principales

- **Catálogo Dinámico:** Exploración fluida de propiedades con filtros avanzados.
- **Fichas de Propiedad Detalladas:** Información técnica completa, servicios, galería de imágenes y ubicación integrada.
- **Gestión de Contactos:** Integración con **Formspree** para consultas vía email y acceso directo a **WhatsApp**.
- **Diseño Responsivo:** Experiencia optimizada para móviles, tablets y escritorio.
- **Mapas Interactivos:** Localización precisa mediante Google Maps.

## 🛠️ Tecnologías Utilizadas

- **Frontend:** React.js
- **Enrutamiento:** React Router DOM
- **Estilos:** Arquitectura CSS moderna (Sass listo para expansión)
- **Servicios:**
  - [Formspree](https://formspree.io/) para el manejo de formularios.
  - Google Maps API (Embed) para ubicación.
  - WhatsApp Business API para contacto directo.

## 📦 Instalación y Configuración

Para ejecutar este proyecto localmente, sigue estos pasos:

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/C21-Dosil-Real-Estate.git
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Iniciar el servidor de desarrollo:**
   ```bash
   npm start
   ```

## 📧 Configuración de Contacto

El formulario de contacto utiliza **Google Apps Script** para el procesamiento de leads. Para que funcione correctamente, debes configurar las siguientes variables en un archivo `.env` en la raíz del proyecto:

```env
REACT_APP_LEADS_DEPLOY_ID=tu_id_de_despliegue
REACT_APP_CONTACT_SECRET_KEY=tu_clave_secreta
```

1. **Despliegue:** Crea un Script de Google Apps que reciba peticiones POST y guarde los datos en una hoja de cálculo.
2. **Seguridad:** Asegúrate de que la `SECRET_KEY` coincida entre tu script y la aplicación React.

---

Desarrollado con ❤️ para Century 21 Dosil.
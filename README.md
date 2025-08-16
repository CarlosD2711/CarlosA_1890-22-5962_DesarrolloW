# Censo El Progreso — Carlos Arriola (1890-22-5962)



## 👤 Autor
- **Nombre:** Carlos Arriola  
- **Carné:** 1890-22-5962

## 🔗 Sitio publicado
- URL pública: (agrega aquí tu URL de GitHub Pages)

## 🧩 Tecnologías
- **HTML5**, **CSS3**, **JavaScript (ES6+)**
- **Bootstrap 5** (con overrides de tema propio)

## 📡 API usada
- Base: `https://censopoblacion.azurewebsites.net/API/indicadores/2/{codigo}`
- Ejemplos:  
  - Resumen departamental: `.../2/999`  
  - Guastatoya: `.../2/201`  
  - Morazán: `.../2/202`, etc.

> El proyecto maneja CORS con un *fallback proxy* y contempla respuestas doble-serializadas (string JSON).

## 🚀 Ejecutar localmente
1. Clona o descarga este repositorio.
2. Asegúrate de tener la carpeta `bootstrap-5.3.7-dist/` junto al `index.html`.  
3. Abre `index.html` en tu navegador.

> Alternativa: sirve con un HTTP server simple:
> ```bash
> python -m http.server 5500
> ```
> Luego abre `http://localhost:5500`.

## 📱 Funcionalidad
- Selector de municipio (999, 201–208).
- KPIs: población total, hombres, mujeres (con %), viviendas.
- Barras por sexo y por grandes grupos de edad (0–14, 15–64, 65+).
- Tabla de indicadores ampliada (alfabetismo, hogares, urbano/rural, pueblos, etc.).
- Feedback de carga (spinner), manejo de errores y marca de tiempo de actualización.

## ✅ Checklist de rúbrica
- [x] **Consumo dinámico de API** (selector de municipios).
- [x] **Mayor cantidad de datos posibles** (KPIs + barras + tabla ampliada).
- [x] **HTML5 + CSS3/Bootstrap** con tema personalizado.
- [x] **Responsivo** (grid Bootstrap, headers fijos de tabla, layout adaptable).
- [x] **Publicación** (GitHub Pages) con **Nombre–Carné**.



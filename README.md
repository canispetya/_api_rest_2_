# API REST #2 - Clase GhibliAPI (Studio Ghibli Films)

Actividad para practicar:
- consumo de API REST con fetch + async/await
- encapsulación en clases (POO)
- métodos que transforman datos (map/filter)
- cache en memoria para evitar llamadas repetidas

## Endpoint
- Principal (según enunciado): https://ghibliapi.herokuapp.com/films
- Alternativo espejo: https://ghibliapi.vercel.app/films

## ✅ Funcionalidades solicitadas
La clase `GhibliAPI` expone métodos para:
1) Listar títulos y director (por consola con console.table)
2) Listar título y año (release_date)
3) Pedir un año por prompt y mostrar películas de ese año
4) Listar título y descripción
5) Listar IDs

## Optimización (Cache)
- `getFilms()` guarda la respuesta en `this.cache`.
- Las siguientes llamadas usan cache y no vuelven a hacer fetch.

## ▶️ Cómo ejecutar
1. Abrir `index.html` en el navegador
2. Abrir consola (F12 → Console)
3. Presionar botones y observar:
   - salida en pantalla (<pre>)
   - tablas en consola (console.table)

# 🎬 Studio Ghibli Films - API REST Explorer

Herramienta interactiva para explorar el universo de las películas del Studio Ghibli con un diseño inspirado en la estética mágica y acogedora del estudio.

## 🎨 Diseño Ghibli Moderno

Esta aplicación ha sido rediseñada con la estética visual del Studio Ghibli en mente:

- **Paleta de colores**: Tonos verdes naturales, cremas y acentos cálidos inspirados en los paisajes de las películas de Ghibli
- **Tipografía amigable**: Fuentes limpias y legibles que transmiten calidez
- **Efectos visuales sutiles**: Sombras suaves, gradientes delicados y transiciones fluidas
- **Experiencia acogedora**: Interfaz intuitiva y accesible que invita a la exploración

## 📚 Objetivos Educativos

Práctica de conceptos clave en desarrollo web:
- Consumo de APIs REST con `fetch` + `async/await`
- Encapsulación en clases (Programación Orientada a Objetos)
- Transformación de datos con `map()` y `filter()`
- Optimización con cache en memoria
- Diseño responsivo y UX moderna

## 🌐 Endpoint

- **Principal**: https://ghibliapi.herokuapp.com/films
- **Espejo actual**: https://ghibliapi.vercel.app/films

## ✨ Funcionalidades

La clase `GhibliAPI` proporciona métodos para:

1. **👥 Títulos y Directores** - Visualiza quién dirigió cada película
2. **📅 Títulos y Años** - Explora las películas por año de estreno
3. **🔍 Filtrar por Año** - Busca películas de un año específico
4. **📖 Títulos y Descripciones** - Lee las sinopsis
5. **🔢 Listar IDs** - Accede a los identificadores únicos

## ⚙️ Optimización

- **Caching inteligente**: La primera llamada a `getFilms()` hace fetch. Las siguientes utilizan el cache local.
- **Mejor rendimiento**: Evita peticiones innecesarias a la API

## 🚀 Cómo Usar

1. Abre `index.html` en tu navegador
2. Haz clic en cualquiera de los botones para explorar
3. Abre la consola del navegador (F12 → Console) para ver tablas detalladas
4. Observa los cambios en:
   - La sección "Resultado" (en pantalla)
   - La consola (tablas con `console.table()`)

## 💡 Conceptos Importantes

- **`async/await`**: Escribe código asíncrono de forma legible y clara
- **`map()`**: Transforma elementos (ej: extraer solo títulos y directores)
- **`filter()`**: Selecciona elementos que cumplan una condición (ej: películas de un año)
- **Cache local**: `this.cache` almacena datos para evitar peticiones repetidas

## 📱 Características Adicionales

- Diseño completamente responsivo
- Animaciones suaves y transiciones fluidas
- Interfaz accesible con tooltips descriptivos
- Estado dinámico que refleja las acciones del usuario

---

✨ *Disfrutando el múndico del Studio Ghibli a través del código*
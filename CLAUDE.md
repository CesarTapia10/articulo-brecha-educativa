# Proyecto: artículo web "La brecha educativa urbano–rural en el Perú"

## Qué hay que construir
Una página web **estática y visual** (un solo `index.html`, sin frameworks, sin backend, sin build) que presente el artículo del proyecto como un reportaje con scroll, al estilo de los especiales de datos de un periódico. Se publicará en **GitHub Pages** y su enlace se compartirá en LinkedIn.

## Contexto del proyecto
- Curso de ciencia de datos, UPC. Reto del profesor: inspirarse en el video de Hans Rosling "200 Countries, 200 Years, 4 Minutes" (BBC, 2010) y demostrar que hoy se puede hacer algo así con datos abiertos y Python.
- El entregable se comparte en LinkedIn y debe seguir la metodología de Rollins como hilo narrativo, sin listar los 10 pasos: problema → datos → preparación → modelo → evaluación → conclusión y próximos pasos.
- Tema: la brecha educativa entre el Perú urbano y el rural, 2004–2025.
- Fuente: INEI, Encuesta Nacional de Hogares (ENAHO), módulo 300 (Educación), 2004–2025. Son 2 254 933 registros de personas, ponderados con el factor de expansión FACTOR07.

## Datos disponibles (carpeta `data/`)
No inventes cifras: usa solo estos archivos y las cifras de la sección "Texto y cifras".
- `burbujas_departamento.csv`: una fila por año (2004–2025) y departamento (25). Columnas: `anio, departamento, region (Costa/Sierra/Selva), pct_rural, pct_secundaria_25mas, poblacion`. Alimenta el gráfico de burbujas animado.
- `secundaria_urbano_rural.csv`: % de adultos (25+) con secundaria completa o más, por año y área (Urbano/Rural).
- `modelo_resultados.json`: métricas del árbol de decisión, matriz de confusión e importancia de variables.

## Imágenes disponibles (carpeta `img/`)
Son PNG/GIF estáticos ya validados. Úsalos como respaldo, para la imagen de vista previa (og:image) o si un gráfico interactivo no carga.

## Referencia
`referencia/version_interactiva_v1.html` es una primera versión funcional, con el texto y los 4 gráficos en Plotly. Úsala como base de contenido, pero el diseño debe ser **más visual**: portada a pantalla completa, secciones que aparecen al hacer scroll, cifras grandes y animadas.

## Estructura de la página
1. **Portada (hero)** a pantalla completa: título "El campo peruano estudia más que hace 20 años. Entonces, ¿por qué la brecha casi no se mueve?", una cifra gancho grande ("1 de cada 4" vs. "2 de cada 3") e indicación de bajar.
2. **El reto**: Rosling 2010 vs. hoy (Python, Plotly, scikit-learn, Colab).
3. **Los datos**: tarjetas con las cifras 22 años · 2,25 millones de registros · 25 departamentos, y la nota de 2020 (encuesta telefónica por COVID).
4. **Gráfico estilo Rosling**: burbujas por departamento, animadas 2004→2025, con botón de reproducir, slider de años y tooltip. Eje X = % rural, eje Y = % secundaria completa (25+), tamaño = población, color = región.
5. **Lo que encontramos**: 4 hallazgos en tarjetas, con el gráfico de líneas urbano vs. rural y la brecha marcada.
6. **El modelo**: explicación breve, 3 cifras grandes (74 de 100 · 58 de 100 sin modelo · 2 de cada 3 detectados), matriz de confusión amigable e importancia de variables.
7. **Qué significa**: conclusión, limitaciones y próximos pasos.
8. **Cierre**: pregunta para LinkedIn, hashtags, créditos del equipo y enlaces a GitHub y LinkedIn.

## Texto y cifras (verificadas en el notebook, no cambiarlas)
- Secundaria completa o más (25+): urbano 57,0 % → 66,2 %; rural 14,2 % → 24,9 % (2004 → 2025). La brecha pasa de 42,8 a 41,3 puntos.
- Matrícula de 12 a 16 años: rural 63,7 % → 85,4 %. La brecha baja de 12,5 a 4,7 puntos.
- Estudios universitarios: la brecha se amplía de 14,5 a 16,1 puntos.
- Analfabetismo rural (15+): 25,4 % → 17,7 %.
- Jóvenes rurales de 25 a 34 años con secundaria completa: 26,9 % → 56,0 %.
- Departamentos que más avanzaron: Moquegua (+22,0 pts), Huancavelica (+19,2) y Ayacucho (+17,0). En Cajamarca solo el 16 % de los adultos rurales terminó la secundaria (2023–2025).
- Mujer rural con secundaria completa: 9,8 % → 18,9 %. El hombre rural en 2004 tenía 18,6 %.
- Modelo (árbol de decisión, 2023–2025): exactitud 73,6 % frente a 58,2 % de la línea base; detecta el 66,9 % de quienes no terminaron. Importancia de variables: área 37,1 %, edad 37,0 %, lengua materna 13,2 %, departamento 8,7 %, sexo 4,0 %.

## Reglas técnicas
- Un solo `index.html` con CSS y JS dentro. Los datos se cargan con `fetch('data/...')` desde la misma carpeta.
- Gráficos con **Plotly.js por CDN**. Sin React, sin npm, sin bundlers.
- Animaciones de scroll con `IntersectionObserver`, sin librerías.
- Responsive: debe verse bien en el celular, porque la mayoría abre LinkedIn desde el teléfono.
- Etiquetas meta Open Graph (`og:title`, `og:description`, `og:image` = `img/2_burbujas_departamentos_2025.png`) para que LinkedIn muestre una buena vista previa.
- Paleta: azul `#2a78d6` (urbano/Costa), naranja `#eb6834` (rural/Sierra), verde `#2e9d6a` (Selva), texto `#1d1d1b`, fondo claro.
- Accesible: contraste suficiente, `alt` en las imágenes y tamaño de letra legible.
- Cita la fuente debajo de cada gráfico: "Fuente: INEI, ENAHO 2004–2025. Elaboración propia."

## Despliegue
1. Crear el repositorio `articulo-brecha-educativa` en GitHub.
2. Subir `index.html`, `data/` e `img/`.
3. Activar GitHub Pages (Settings → Pages → Branch: main, carpeta / root).
4. URL final: `https://<usuario>.github.io/articulo-brecha-educativa/`.

## Pendientes que debe completar el equipo
- [x] Nombres de los integrantes (5): Angelina Sharely Barrientos Quispe, Chiara Gabriela Cuyan Matos, Leonardo Melendez Alvarez, Daniel Romero Flores y César Augusto Tapia Sotomayor.
- [x] Nombre exacto del curso: Data Science Foundations (sección 15764, grupo 1) · Docente: Paul Marcel Morales Bustamante.
- [x] LinkedIn de Angelina Sharely Barrientos Quispe (https://www.linkedin.com/in/angelina-barrientos-a57a09395).
- [x] LinkedIn de Daniel Romero Flores (https://www.linkedin.com/in/daniel-romero-a019783a0/).
- [x] LinkedIn de César Augusto Tapia Sotomayor (https://www.linkedin.com/in/cesartapia-upc).
- [ ] LinkedIn de Chiara Gabriela Cuyan Matos y de Leonardo Melendez Alvarez (marcados con `<!-- TODO: LinkedIn -->` en `index.html`).
- [ ] Enlace al repositorio del notebook.

## Criterios de terminado
- La página abre localmente (con `python -m http.server`) y en GitHub Pages sin errores en la consola.
- Los 4 gráficos cargan y el de burbujas se anima de 2004 a 2025.
- Todas las cifras coinciden con la sección "Texto y cifras".
- Se ve bien a 375 px de ancho (celular) y a 1440 px (escritorio).

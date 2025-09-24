- Sucesor de LEAP (leap estimation animal pose)--> SLEAP (Social Leap estimation animal pose). El original estaba pensado para estimar el comportamiento de un animal , el nuevo permite la evaluacion de varios animales.
- Modelo de deep learning SUPERVISADO



Apuntes de chat gpt (de artículo)
### 1. **¿Qué es SLEAP?**

- SLEAP es un sistema basado en _deep learning_ para rastrear las poses de múltiples animales en entornos complejos.
- Está diseñado para superar los desafíos de rastrear animales en condiciones difíciles (oclusiones, iluminaciones variables, etc.).
- Permite estudiar el comportamiento animal de manera precisa y automática, con el objetivo de eliminar el trabajo manual de etiquetado en la investigación animal.

### 2. **Arquitectura y Enfoques del Modelo**

- **Modelo de Estimación de Poses Múltiples**: SLEAP utiliza modelos de estimación de poses que identifican múltiples puntos clave en los animales.
- **Técnicas de Identificación Basadas en la Temporalidad y la Apariencia**:
    - **Basado en la Temporalidad**: Usa el flujo óptico para mantener la identidad de los animales entre fotogramas consecutivos, minimizando los cambios de identidad (ID switches).
    - **Basado en la Apariencia**: Utiliza características visuales únicas de cada animal (como patrones de pelaje) para asignar identidades, sin depender de la temporalidad.

### 3. **Metodología para el Rastreo y la Identificación**

- **Modelo de Flujo Óptico para Rastreo Temporal**:
    - Este método predice el desplazamiento de las poses entre fotogramas usando flujo óptico.
    - Ventaja: No requiere entrenamiento adicional, y es adecuado para entornos donde los animales son visualmente similares.
    - Desventaja: Los errores de identidad pueden propagarse en secuencias largas.
- **Modelo de Identidad Basado en la Apariencia**:
    - Realiza un seguimiento utilizando mapas de probabilidad de clase (segmentación) para asignar identidades únicas a cada animal.
    - Es adecuado para largos periodos de tiempo ya que los errores de identidad no se acumulan.
    - Requiere que los animales tengan características distintivas (como patrones en el pelaje) para diferenciarse.

### 4. **Ventajas y Limitaciones de los Modelos**

- **Temporal Tracking**:
    - Pros: Simple y no necesita entrenamiento específico para cada animal.
    - Contras: Errores de identidad se acumulan con el tiempo, lo que no es ideal para videos largos o aplicaciones en tiempo real.
- **Appearance-Based Tracking**:
    - Pros: Minimiza los errores de identidad acumulativos, ideal para animales con características físicas distintas.
    - Contras: Necesita que los animales sean identificables visualmente y requiere etiquetado de identidad.

### 5. **Pruebas y Rendimiento de SLEAP**

- Se probó en condiciones complejas, como entornos de laboratorio con varias especies (ratones, moscas, gerbos), para evaluar su precisión.
- **Resultados de Precisión**:
    - SLEAP logró una precisión de casi el 100% en identificación para algunos animales.
    - Modelos de ID basados en la apariencia alcanzaron una precisión de 93% para gerbos en un entorno complejo.
- **Rendimiento en Velocidad**:
    - Los modelos _top-down_ basados en la apariencia lograron una alta velocidad de inferencia (hasta 800 FPS en algunos casos), adecuada para aplicaciones en tiempo real.

### 6. **Aplicaciones de SLEAP**

- Puede ser utilizado en estudios de comportamiento animal, como análisis de interacción social, patrones de movimiento y experimentos de aprendizaje.
- Permite estudiar animales en situaciones difíciles, como agrupaciones o con objetos de enriquecimiento, sin necesidad de intervención manual constante.

### 7. **Herramientas Adicionales en SLEAP**

- **GUI para Revisión de Errores**: Incluye una interfaz gráfica para facilitar la detección y corrección de errores de identidad, lo que ahorra tiempo en la revisión de largos videos.
- **Compatibilidad con Múltiples Tipos de Datasets**: Funciona bien en experimentos con diferentes especies y configuraciones experimentales.

### 8. **Limitaciones y Áreas para Mejoras Futuras**

- **Limitaciones**:
    - Los modelos de apariencia requieren que los animales tengan características visuales distintivas.
    - La corrección manual de identidades puede ser necesaria en ciertos contextos, lo que limita su aplicabilidad en videos muy largos.
- **Posibles Mejoras**:
    - Mejorar el manejo de cambios de identidad en condiciones de oclusión extrema.
    - Optimizar el modelo para especies sin características distintivas, aplicando nuevas técnicas de aprendizaje.

### 9. **Conclusión**

- SLEAP representa un avance importante en el rastreo de poses animales, siendo capaz de manejar múltiples animales y de ofrecer una alta precisión.
- Sus modelos flexibles permiten adaptarse a distintos entornos experimentales, lo que lo convierte en una herramienta valiosa para el análisis de comportamiento en animales.
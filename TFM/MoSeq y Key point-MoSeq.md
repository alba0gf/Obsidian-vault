
### MoSeq
Utiliza machine learning no supervisado para asociar videos 3d (imputs) (NO KEY-POINTS) a silabas (outputs)--> Sílabas: módulos de movimiento ej: giros, paradas...
- Estas sílabas se identifican por discontinuidades en el movimiento, que en el caso del ratón se dan en intervalos de sub-segundos
- Estriado dorsolateral (DLS): En esta región del cerebro se oganizan los movimientos que se detectan con MoSeq. 
	- Esto se sabe por registros neuronales en los que se detecta actividad en esta area. Por manipulación genética..
		- Esta zona se puede estimular con dopamina
- **Problema**: Depende de deep cameras.
- **Solución: Key-Point MoSeq:**  El estudio mejora el modelo MoSeq, que utiliza cámaras de profundidad para analizar el comportamiento animal. Debido a problemas con datos de puntos clave, se desarrolló keypoint-MoSeq, que corrige la dinámica de pose y las sílabas de comportamiento, incluso con datos ruidosos.
## KeyPoint MoSeq
Motion Sequencing (MoSeq)
Una plataforma de análisis unsupervised del comportamiento animal que utiliza key-points para identificar módulos de comportamiento (denominados "sílabas") = acciones.

- Desafíos: Ruido: en los algoritmos de seguimiento de movimiento de key-points continuos (se detectan micromovimientos de manera constante, de cada uno de estos puntos), hay mucha información que no se asocia a un módulo de comportamient o a una acción, es decir, que es irrelevante = ruido de fondo.
- Ventajas: funciona mejor que otros modelos. Puede aplicarse en múltiples espcies. Capturar correlaciones entre actividad neuronal y comportamiento.


- Mismo intervalo desubsegundos respecto a las discontinuidades en ambos modelos
- Permite distinguir ruido de comportamiento
- Sensible a transiciones de comportamiento. Identifica mejor los límites de cada módulo de comportamiento, no segmenta tanto el un comportamiento cmo otros modelos. Esto no siempore es una ventaja.
- Correlación entre transiciones de estados y actividad cerebral.
	-
- Funciona en otras especies y entornos (setups).






- Herramienta
"Keypoint-MoSeq: parsing behavior by linking point tracking to pose dynamics
https://www.nature.com/articles/s41592-024-02318-2"

- Aplicación
"Revealing the structure of pharmacobehavioral space through Motion Sequencing" 2020
https://pmc.ncbi.nlm.nih.gov/articles/PMC7606807/pdf/nihms-1619406.pdf
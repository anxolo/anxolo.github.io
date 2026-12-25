---
layout: new_apuntamentos
title: "Preparación de datos"
subject: "Aprendizaxe Automática I"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/preparacion-datos.pdf"
---

## Preparación de datos

Os **datos** son valores ou variables que teñen valor cuantitativo ou cualitativo. A súa preparación consiste nun pre-procesamento e limpeza dos mesmos, para poder ser analizados correctamente. Isto é preciso porque os datos poden ter erros de escritura, abreviaturas, celas baleiras, formatos inconsistentes ou transposición de palabras.

Un conxunto de datos chámase **dataset**. Este pode obterse mediante unha aplicación CRUD, IoT, webs, aplicacións multimedia, logs ou APIs e pode estar en XML, JSON, CSV, base de datos ou formatos multimedia entre outros. O dataset ou táboa divídese en campos ou columnas, que indican as variables ou atributos. Son as características que emprega o modelo de ML para facer predicións sobre un target (a variable a predicir).

## Procesamento de datos

<figure>
  <img src="img/preparacion-datos-1.png" alt="Diagrama de procesos" width="1400" height="560" loading="lazy">
  <figcaption>Diagrama de procesos</figcaption>
</figure>

### Recollida de datos e calidade

Tras a recollida de datos, explicada anteriormente, realízase un control de calidade inicial para examinar o número total de rexistros e atributos, detectar a presenza de valores perdidos e verificar os tipos de datos presentes.

Estes tipos de datos pódense clasificar en **categóricos ou cualitativos** (que poden ser **nominais** como a nacionalidade, ou **ordinais** como o nivel de satisfacción) e **numéricos ou cuantitativos** (que poden ser **discretos** como a cantidade de estudantes, ou **continuos** como a altura dunha persoa). Así mesmo, compróbase a **estruturación adecuada** da información, a **coherencia** dos valores dentro dos rangos esperados e a correcta **definición** dos valores calculados.

### Pre-procesamento

Para unha análise óptima debemos, entre outras cousas, limpar os datos (encher valores ausentes, eliminar datos ou caracteres innecesarios...), transformalos (normalizar, reducir a dimensión, dar coherencia aos intervalos, reducir o ruído...), reducir a mostra, balancear as clases ou discretizalos (converter atributos continuos en categóricos).

**Valores ausentes:** debemos ter en conta por que faltan (tanto respecto á fila como á columna) e eliminalos se non son útiles ou enchelos no caso de que sexa posible.

### Normalización

A normalización consiste na estandarización dos datos nun formato único para a súa comparación consistente. Hai dúas formas principais de realizar dita transformación:

-   Min-max: Transformación lineal nun rango específico (normalmente \[0, 1\])

    $$
    x' = \frac{x - x_{min}}{x_{max} - x_{min}}
    $$

-   Z-score: Escala os datos para ter unha media igual a 0 e unha desviación estándar igual a 1

    $$
    z = \frac{x - \text{avg}(x)}{\text{stdev}(x)}
    $$

### Discretización

A discretización consiste en transformar unha variable numérica en categorías ou grupos. Hai varias formas de realizar dita transformación:

-   **Equal-width bins**: Divide o rango dunha característica en $$N$$ grupos de igual tamaño.

-   **Equal-height bins**: Divide o rango dunha característica en $$N$$ grupos co mesmo número de elementos (observacións).

-   **Feature/Problem-specific bins**: Baseado en criterios específicos do problema (por exemplo, división por grupos de idade), dependendo do contexto.

### Redución

A redución consiste en diminuír o tamaño ou a complexidade dun conxunto de datos mentres se preserva a información máis importante. Hai dúas formas principais de aplicala:

-   **Mostraxe e selección de características:** Escoller os elementos ou as características máis relevantes. Por exemplo, eliminar as variables menos informativas cando están altamente correlacionadas.

-   **Agregación:** Unir atributos que poden proporcionar máis información xuntos (por exemplo, o Índice de Masa Corporal - BMI, que resulta mellor que usar o peso e a altura por separado).

### Exploración: Correlación

A correlación permite medir como de relacionadas están dúas variables e en que dirección o fan. Hai dous métodos principais:

-   **Pearson**: Mide a forza e dirección dunha relación lineal entre dúas variables numéricas. Por exemplo, canto máis estudas (Hours), maior nota sacas (Grade) dunha forma constante.

-   **Spearman**: Mide relacións monótonas, aínda que non sexan lineais, utilizando rangos (ordes de menor a maior) no canto dos valores directos. Serve cando os cambios non son proporcionais pero seguen unha tendencia (por exemplo, se as notas aumentan de forma irregular pero sempre soben).

### Exploración: División de clases por pares de características

Consiste en cruzar as diferentes variables dun conxunto de datos para analizar visualmente como se distribúen e se as distintas clases ou grupos se poden separar con claridade segundo eses atributos.

<figure>
  <img src="img/preparacion-datos-2.png" alt="Exemplo de cruzamento de variables" width="708" height="645" loading="lazy">
  <figcaption>Exemplo de cruzamento de variables</figcaption>
</figure>

### Exploración: Cuestións relacionadas co tempo

A análise temporal permite identificar patróns e evitar os erros máis comúns no tratamento de datos históricos:

-   **Distribución de datos no tempo**: Analizar como varían os datos e os seus patróns ao longo do tempo.

-   **Fuga de datos**: Uso de información que non estará dispoñible no momento de realizar a predición (por exemplo, utilizar a nota final dun exame antes de que este se realice).

-   **Snapshot**: Comprobar se existen datos temporais e verificar se os valores por defecto ou descoñecidos son adecuados.

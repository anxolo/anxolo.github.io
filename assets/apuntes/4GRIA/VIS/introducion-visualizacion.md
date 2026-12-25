---
layout: new_apuntamentos
title: "Introdución á visualización de datos"
subject: "Experiencia de usuario e visualización da información"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/introducion-visualizacion.pdf"
---

## Que é a visualización de datos?

A visualización de datos consiste en representar os datos mediante os atributos de obxectos, comunmente formas xeométricas abstractas como rectángulos, círculos ou triángulos, aos que se lles denomina marcas.

Estes atributos, que varían en relación cos datos, reciben o nome de canles visuais (por exemplo, as variacións de tamaño, posición ou cor que se empregan para indicar diferentes valores).

A visualización de datos é importante porque serve para ver patróns, tendencias ou excepcións de forma áxil. Como indica John W. Tukey "O maior valor dunha imaxe é cando nos forza a darnos conta do que nunca esperabamos ver". Este campo toca catro áreas: a comunicación, o deseño, a análise de datos e a tecnoloxía.

## Percepción visual

### Fundamentos

A **percepción** é o proceso de dar sentido ao que captan os ollos. Gran parte do proceso que ocorre no noso cerebro é a **percepción visual**. Hai tres tipos de memoria fundamentais:

-   Memoria icónica (rexistro de percepcións visuais)

-   Memoria a curto prazo (memoria de traballo)

-   Memoria a longo prazo

<figure>
  <img src="img/introducion-visualizacion-1.png" alt="Modelo multialmacén de memoria" width="546" height="307" loading="lazy">
  <figcaption>Modelo multialmacén de memoria</figcaption>
</figure>

A **memoria a curto prazo** é onde se fai o traballo de captación dos sentidos. A información reside nela durante o procesamento consciente. É importante saber que é temporal, unha gran porción está dedicada á información visual e ten capacidade limitada.

Para unha mellor percepción respecto a información visual, recoméndase usar atributos preatentivos, como orientación, forma, lonxitude, anchura, tamaño, curvatura, marcas, recadro, cor, intensidade, posición ou movemento, para destacar elementos que se teñan que percibir de forma instantánea e simple sobre outros ou agrupar e destacar información.

Unhas das mellores prácticas para facilitar a percepción son evitar os gráficos circulares, e especialmente os seus deseños en 3D, e substituílos por gráficos de barras.

### Uso de cores

O uso da cor nas visualizacións debe facerse cunha plena conciencia do contexto, xa que o que vemos está fortemente influenciado pola contorna que o rodea. Entre as boas prácticas e aspectos clave atópanse:

-   **Consistencia e paletas:** É fundamental manter a consistencia. Recoméndase escoller unha paleta de cores para uso estándar e outra para a énfase

-   **Uso moderado:** A cor debe empregarse con moderación. O seu obxectivo é contar unha historia e manter a atención da audiencia a través dos datos, non saturar co deseño

-   **Tipos de uso efectivo da cor:**

    -   **Secuencial:** Ordenada de menor a maior valor

    -   **Diverxente:** Dúas cores secuenciais cun punto medio neutro

    -   **Categórica:** Cores contrastadas para comparacións individuais

    -   **De destaque (Highlight):** Para resaltar elementos concretos

    -   **De alerta:** Para avisar ou advertir o lector

-   **Aspectos culturais:** Deben terse en conta as connotacións culturais das cores, xa que o significado pode variar radicalmente dun país a outro (por exemplo, o vermello pode denotar urxencia ou problemas en Occidente, pero felicidade e positividade en China)

### Simplicidade

Unha das mellores prácticas para a construción de gráficos é a simplicidade. Débense eliminar os píxeles non precisos, evitar combinacións de cores que dificulten a lectura, non introducir imaxes innecesarias e especificar fontes e unidades do que estamos a representar, entre outros.

## Gráficos e taxonomías

### Tipos de gráficos

-   **Gráfico de área (Area Chart):** Codifica os datos empregando a posición e a altura, amosando tendencias ou volume ao longo do tempo.

-   **Gráfico de barras (Bar Chart):** Codifica os datos mediante a altura ou lonxitude da barra, servindo para realizar comparacións entre categorías.

-   **Diagrama de caixa (Box Plot):** Codifica os datos empregando a posición e a altura/lonxitude para amosar a distribución dos datos.

-   **Gráfico de viñeta (Bullet Graph):** Codifica os datos mediante lonxitude/altura, posición e cor para comparar un valor real fronte a un obxectivo e bandas de rendemento.

    <figure>
      <img src="img/introducion-visualizacion-2.png" alt="Como ler un gráfico de viñeta" width="1225" height="414" loading="lazy">
      <figcaption>Como ler un gráfico de viñeta</figcaption>
    </figure>

-   **Mapa coroplético (Choropleth Map):** Codifica os datos utilizando a cor e a posición para amosar información de xeito xeográfico.

-   **Gráfico de barras diverxentes (Diverging Bar Chart):** Codifica os datos mediante a altura ou lonxitude de barras que diverxen a partir dun punto medio para amosar comparacións categóricas.

-   **Gráfico de puntos (Dot Plot):** Codifica os datos empregando a posición para realizar comparacións.

-   **Gráfico de puntos con dispersión (Dot Plot with Jitter):** Emprega a posición para amosar comparacións pero despraza os puntos de forma aleatoria para reducir a superposición.

-   **Diagrama de Gantt (Gantt Chart):** Codifica os datos utilizando a lonxitude e a posición para amosar a cantidade de traballo completado en segmentos de tempo.

-   **Mapa de calor (Heat Map):** Codifica unha táboa de datos empregando a cor para resaltar as diferenzas na táboa sen mostrar os números.

-   **Táboa de resaltado (Highlight Table):** Amosa os números da táboa e emprega ademais a cor para resaltar as diferenzas entre eles.

-   **Histograma (Histogram):** Codifica os datos utilizando a altura para amosar unha distribución.

-   **Gráfico de liñas (Line Chart):** Codifica os datos empregando a posición e adoita amosar tendencias ao longo do tempo.

-   **Gráfico de piruleta (Lollipop Chart):** Codifica os datos mediante a altura ou lonxitude dunha barra e amosa comparacións categóricas.

### Taxonomías

A continuación, preséntase a taxonomía estruturada para a selección do gráfico axeitado segundo o obxectivo analítico:

<figure>
  <img src="img/introducion-visualizacion-3.jpg" alt="Taxonomía e suxestións de gráficos segundo o obxectivo" width="1400" height="1082" loading="lazy">
  <figcaption>Taxonomía e suxestións de gráficos segundo o obxectivo</figcaption>
</figure>

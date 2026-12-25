---
layout: new_apuntamentos
title: "Aprendizaxe non supervisada"
subject: "Aprendizaxe Automática I"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/aprendizaxe-non-supervisada.pdf"
---

## Un mundo de datos

Actualmente vivimos nun mundo onde todo o que facemos se converte en datos: cousas tan simples como facer unha compra con tarxeta, usar redes sociais, facer fotos e vídeos ou ver unha serie en *streaming* producen gran parte da información manexada hoxe en día.

Non obstante, que son os datos? Os datos son información empregada para calcular, analizar ou planificar algo, que comunmente é captada por sensores ou outros dispositivos de entrada e analizada por computadores. Un dato precisa dun atributo para ser información, xa que se vemos algo como "67" non nos transmite nada: pode ser a distancia percorrida por un vehículo, o importe dunha factura ou a idade dunha persoa, entre outros. Para facilitar esta asignación adóitanse empregar formatos tabulares para o seu almacenamento.

O coñecemento é a habilidade de entender a información, facer predicións e tomar decisións con ela. Ás veces temos demasiados datos, polo que cómpre considerar técnicas para reducilos, como o clustering, a redución dimensional ou o modelado de tópicos.

## Clustering

O **clustering** ou agrupación é unha técnica fundamental da aprendizaxe non supervisada que consiste en identificar e agrupar un conxunto de obxectos ou puntos de datos en grupos significativos, de tal maneira que os elementos pertencentes a un mesmo **clúster** presenten unha alta similitude entre si e unha alta diferenza respecto aos elementos doutros grupos. O seu obxectivo principal é descubrir a estrutura intrínseca dos datos e reducir a complexidade ou cantidade de exemplos manexados mediante a análise das súas características subxacentes, tales como a distancia, a densidade ou as propiedades xeométricas.

### K-Means

O algoritmo K-Means ten como obxectivo principal dividir os datos en $$k$$ *clústeres*, buscando minimizar a distancia intra-*clúster*, é dicir, a distancia entre os puntos de datos e o seu centroide correspondente. O proceso comeza posicionando aleatoriamente $$k$$ centroides. A continuación, nun ciclo iterativo que se repite ata acadar a estabilización, cada punto de datos asígnase ao seu centroide máis próximo, e a posición de cada centroide recalcúlase tomando a media de todos os puntos asignados a el. O pseudocódigo do algoritmo establece que se elixen $$k$$ obxectos como centros iniciais dos *clústeres*, asígnase cada punto ao centroide cuxa media sexa a máis próxima segundo a métrica de distancia elixida, recalcúlanse as posicións dos $$k$$ centroides unha vez asignados todos os puntos, e repítense os pasos de asignación e recálculo ata que os centroides deixen de cambiar e os puntos permanezan no seu *clúster* asignado. A súa complexidade computacional exprésase como $$O(k \cdot n \cdot t \cdot x)$$, onde $$k$$ é o número de clústeres, $$n$$ o de puntos, $$t$$ o de iteracións e $$x$$ o de dimensións.

<figure>
  <img src="img/aprendizaxe-non-supervisada-1.jpg" alt="Evolución tras varias iteracións" width="684" height="396" loading="lazy">
  <figcaption>Evolución tras varias iteracións</figcaption>
</figure>

Entre as súas características principais, K-Means require que o valor de $$k$$ sexa definido *a priori* e cada exemplo asígnase a un único *clúster* de forma estrita, sen manexar graos de pertenza como outros algoritmos. É un método rápido e efectivo baixo a condición de que os *clústeres* posúan forma esférica, estean ben separados, teñan volumes similares e conten cun número de puntos (densidades) comparable. Con todo, K-Means presenta problemas importantes cando a medida de similitude é inadecuada ou cando se enfronta a datos con *clústeres* de diferentes tamaños, diferentes densidades, ou formas non globulares/non esféricas.

### Expectation Maximization

O enfoque de maximización da esperanza (EM), aplicado comunmente a mesturas de gaussianas, parte da xeración aleatoria de $$k$$ distribucións de probabilidade. O algoritmo itera ata a converxencia alternando dúas fases fundamentais: o paso E (*Expectation-step*), onde se avalía a probabilidade de que os puntos de datos fosen xerados por cada distribución de probabilidade, e o paso M (*Maximization-step*), onde se recalculan os parámetros de ditas distribucións baseándose nas probabilidades calculadas.

Tomando como exemplo un caso unidimensional de mestura de gaussianas entre dúas distribucións $$a$$ e $$b$$, o algoritmo calcula a probabilidade condicional de que un punto $$x_i$$ pertenza á distribución $$b$$ mediante a función de densidade de probabilidade normal:

$$
P(x_i | b) = \frac{1}{\sqrt{2\pi\sigma_b^2}} \exp\left\{ -\frac{(x_i - \mu_b)^2}{2\sigma_b^2} \right\}
$$

A partir disto, o grao de pertenza ou probabilidade posterior defínese como:

$$
b_i = P(b | x_i) = \frac{P(x_i | b)P(b)}{P(x_i | b)P(b) + P(x_i | a)P(a)}
$$

e de forma complementaria para a distribución $$a$$, $$a_i = P(a \mid  x_i) = 1 - b_i$$. Durante a maximización actualízanse analiticamente os parámetros da media $$\mu_b$$ e a varianza $$\sigma_b^2$$ ponderados polas probabilidades de pertenza dos puntos:

$$
\mu_b = \frac{b_1 x_1 + b_2 x_2 + \dots + b_n x_n}{b_1 + b_2 + \dots + b_n}
$$

$$
\sigma_b^2 = \frac{b_1(x_1 - \mu_b)^2 + \dots + b_n(x_n - \mu_b)^2}{b_1 + b_2 + \dots + b_n}
$$

aplicándose de forma análoga para $$\mu_a$$ e $$\sigma_a^2$$ da distribución $$a$$.

### Clustering xerárquico

A aprendizaxe non supervisada xerárquica consiste en atopar *clústeres* sucesivos construídos a partir doutros previamente establecidos, organizando os datos en forma dunha árbore xerárquica. Este tipo de *clustering* divídese fundamentalmente en dous enfoques operativos: o método aglomerativo (de abaixo cara a arriba ou *bottom-up*), que comeza considerando cada punto como un *clúster* individual e os vai fusionando, e o método divisivo (de arriba cara a abaixo ou *top-down*), que parte dun único *clúster* global e o vai subdividindo. Para determinar a relación e distancia entre grupos durante o proceso de comparación de *clústeres*, o sistema emprega criterios baseados en ligazóns de distancia mínima (*min*) ou máxima (*max*).

### Clustering non paramétrico

O *clustering* non paramétrico exemplifícase principalmente a través do algoritmo DBSCAN (*Density-Based Spatial Clustering of Applications with Noise*). Este enfoque baséase na densidade espacial para agrupar datos e illar o ruído mediante un ciclo principal estruturado en tres fases. Primeiro, identifica os puntos dentro da veciñanza definida por unha distancia épsilon ($$\varepsilon$$) para cada punto, distinguindo aqueles puntos centrais que alcanzan o número mínimo de puntos requiridos (*MinPts*) para conformar unha rexión densa. Segundo, atopa os compoñentes conectados dos puntos centrais no grafo de veciños, ignorando os puntos que non son centrais. Terceiro, asigna cada punto que non é central a un *clúster* próximo se se atopa dentro da distancia $$\varepsilon$$, ou pola contra clasifícao formalmente como ruído (*noise point*). Graficamente, o modelo distingue de forma clara entre puntos centrais, puntos de bordo (*border points*) e puntos de ruído.

### Mapas autoorganizados

Os mapas autoorganizados (SOM) comparten similitudes operativas co algoritmo K-Means, pero diferéncianse en que os representantes (neuronas ou nodos) están estruturados e posúen veciños dentro dunha malla de 1D ou 2D. Cando un representante específico é seleccionado e adaptado para axustarse aos datos de entrada, os seus nodos veciños na malla tamén son actualizados de maneira coordinada, aplicándolles unha taxa de adaptación menor en función da súa proximidade topolóxica.

### Avaliación de clústeres

Para avaliar a calidade das agrupacións obtidas empréganse a visualización, o reconto de elementos e métricas específicas:

-   **Soma de cadrados intra-clúster (WSS, *Within-cluster Sum of Squares*):** Mide a dispersión interna:

    $$
    WSS = \sum_{i=1}^{k} \sum_{x \in C_i} \lVert x - \mu_i \rVert^2
    $$

-   **Silhouette:** Avalía a distancia aos elementos do clúster máis próximo fronte á distancia aos elementos do mesmo clúster (toma valores entre $$-1$$ e $$1$$, e canto máis altos, mellor).

-   **Índice de Calinski-Harabasz:** Relaciona a dispersión entre clústeres coa dispersión intra-clúster (os valores máis altos son mellores).

-   **Índice de Davies-Bouldin:** Emprega a distancia entre clústeres e a variación intra-clúster (os valores máis pequenos indican mellores agrupacións).

## Redución dimensional

A redución dimensional é o proceso de diminuír o número de variables de entrada ou características nun conxunto de datos preservando a maior cantidade de información posible. Representar os datos empregando menos dimensións achega vantaxes significativas, tales como facilitar a aprendizaxe ao manexar un menor número de parámetros, descubrir a dimensionalidade intrínseca subxacente nos datos cando estes aparentan alta dimensionalidade pero son realmente de baixa dimensión, e realizar unha efectiva redución do ruído. Para acadar isto, existen fundamentalmente dous enfoques diferentes de redución de características. Por un lado, a selección de características, consiste en escoller o mellor subconxunto de entre todas as características dispoñibles mediante a expresión $$[x_1, x_2, \dots, x_N] \rightarrow [x_{i_1}, x_{i_2}, \dots, x_{i_r}]$$, onde $$r \ll N$$. Por outro lado, a extracción ou compresión de características constrúe novas características combinando algunhas ou todas as xa existentes mediante proxeccións lineais do tipo $$x_{\text{new}} = 0.5x_1 + 0.2x_3 + 0.5x_6 + \dots$$, representada formalmente como $$F([x_1, x_2, \dots, x_N]) = [y_1, y_2, \dots, y_r]$$ con $$r \ll N$$.

Dentro destas técnicas, a Análise de Compoñentes Principais (PCA) destaca como a proxección ortogonal estándar que proxecta datos de $$n$$ dimensións a un espazo de menor dimensión ($$k$$-dimensional, por exemplo de 2D a 1D). Baséase, de forma equivalente, na maximización da varianza, buscando a proxección onde os puntos presentan unha maior dispersión e un menor solapamento segundo a expresión matricial:

$$
\frac{1}{m} \sum_{i=1}^{m} ({x^{(i)}}^T u)^2 = u^T \left( \frac{1}{m} \sum_{i=1}^{m} x^{(i)} {x^{(i)}}^T \right) u
$$

e na minimización do erro de reconstrución atopando a liña que ofrece os menores erros de proxección no sentido dos mínimos cadrados.

## Modelado de tópicos

Os modelos de tópicos son marcos matemáticos deseñados para descubrir a estrutura semántica latente nun conxunto de documentos. Estes métodos baséanse estritamente nos tres supostos fundamentais formulados por Wallach no ano 2009: o primeiro suposto establece que os documentos posúen unha estrutura semántica latente coñecida como “tópicos”; o segundo suposto indica que ditos tópicos se poden inferir directamente a partir das co-ocorrencias entre palabras e documentos, e o terceiro suposto sinala que as palabras gardan relación cos tópicos mentres que os tópicos gardan á súa vez relación cos documentos.

Para implementar estes principios e extraer esta información, empréganse principalmente dous tipos de marcos matemáticos e algorítmicos con aproximacións ben diferenciadas. A primeira aproximación é o LSA (*Latent Semantic Analysis*), que consiste nun modelo de tópicos baseado en álxebra lineal e que actúa como unha extensión do modelo de espazo vectorial. O LSA reduce o espazo vectorial de alta dimensión a un conxunto máis pequeno de dimensións latentes ou tópicos que agrupan palabras e documentos con vectores de contexto similares, apoiándose fundamentalmente na descomposición en valores singulares (SVD) para factorizalo na estrutura matricial $$U \times \Sigma \times V^T$$ (onde $$U$$ representa a relación entre termos e dimensións, $$\Sigma$$ contén os valores singulares e $$V^T$$ a relación entre documentos e dimensións), complementado con ponderacións de termos baseadas en entropía.

A segunda aproximación é o LDA (*Latent Dirichlet Allocation*), que constitúe un modelo de tópicos de carácter puramente probabilístico onde os documentos se representan como mesturas aleatorias sobre tópicos latentes e os tópicos se caracterizan como unha distribución de probabilidade sobre o conxunto de palabras. No modelo LDA as palabras poden pertencer a múltiples tópicos (sendo $$z$$ o tópico dunha palabra e $$\beta$$ a distribución de palabras de cada tópico) e un mesmo documento pode conter múltiples tópicos (sendo $$\theta$$ a distribución de tópicos do documento e $$\alpha$$ o hiperparámetro que rexe esas distribucións de tópicos), analizándose formalmente mediante notación de placas (*plate notation*) que conecta os niveis de documentos $$M$$ e palabras $$N$$ a través dos devanditos parámetros.

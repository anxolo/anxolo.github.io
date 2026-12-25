---
layout: new_apuntamentos
title: "Desenvolvemento e avaliación de modelos"
subject: "Aprendizaxe Automática I"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/desenvolvemento-avaliacion.pdf"
---

## CRISP-DM

**CRISP-DM** (*Cross-Industry Standard Process for Data Mining*) é un proceso estándar, independente da industria, para levar a cabo proxectos de minaría de datos. É un proceso **iterativo e cíclico**, é dicir, non remata no despregamento, senón que os resultados da avaliación realimentan a comprensión do negocio.

### Fases e tarefas

Consta de seis fases, e cada unha divídese en tarefas:

<div class="table-scroll" markdown="1">

| Fase                       | Tarefas                                                                                                                               |
|:---------------------------|:--------------------------------------------------------------------------------------------------------------------------------------|
| 1\. Business Understanding | Determinar os obxectivos de negocio, avaliar a situación, determinar os obxectivos de minaría de datos e elaborar o plan do proxecto. |
| 2\. Data Understanding     | Recolección dos datos iniciais, descrición dos datos, exploración dos datos e verificación da calidade dos datos.                     |
| 3\. Data Preparation       | Seleccionar datos, limpar datos, construír datos (novas características), integrar datos e formatar datos.                            |
| 4\. Modelling              | Seleccionar a técnica de modelado, xerar o deseño de test, construír o modelo e avaliar o modelo.                                     |
| 5\. Evaluation             | Avaliar resultados; revisar o proceso; determinar os seguintes pasos.                                                                 |
| 6\. Deployment             | Planificar o despregamento, planificar a monitorización e mantemento, elaborar o informe final e revisar o proxecto.                  |

</div>
<figure>
  <img src="img/desenvolvemento-avaliacion-1.png" alt="Diagrama de fases" width="960" height="962" loading="lazy">
  <figcaption>Diagrama de fases</figcaption>
</figure>

## CRISP-ML(Q)

**CRISP-ML(Q)** (*Cross-Industry Standard Process for the development of Machine Learning applications with Quality assurance methodology*) é a adaptación de CRISP-DM ao ciclo de vida de **Machine Learning**, engadindo a **Q** de **calidade**.

<figure>
  <img src="img/desenvolvemento-avaliacion-2.jpg" alt="Diagrama CRISP-ML(Q)" width="1400" height="777" loading="lazy">
  <figcaption>Diagrama CRISP-ML(Q)</figcaption>
</figure>

Os tres bloques son cíclicos, e o último (operacións) non remata: o modelo en produción hai que monitorizalo e mantelo.

## Fases dun proxecto de Machine Learning

### Fase 1. Comprensión do negocio e dos datos

A fase de comprensión do negocio (Business Understanding) consiste en definir os obxectivos do proxecto, analizar a situación inicial e establecer un plan de traballo. É necesario concretar a pregunta e o obxectivo de negocio, determinar que debe predicir o modelo, identificar a variable obxectivo (target), definir o tipo de problema, localizar as fontes de datos e establecer criterios de éxito medibles que permitan avaliar os resultados.

A continuación, a fase de comprensión dos datos (Data Understanding) céntrase en recoller, describir, explorar e comprobar a calidade da información dispoñible. Para iso, cómpre coñecer como se xeraron os datos, consultar os seus usuarios ou creadores e aplicar principios éticos desde o inicio. Tamén se analizan os datos mediante táboas, estatísticas e gráficos, estúdanse as correlacións entre variables e selecciónanse as características máis relevantes para o modelo.

É fundamental identificar o desbalanceo de clases, que se produce cando unha categoría aparece moito menos ca outra. Nestes casos, a accuracy pode resultar enganosa, xa que un modelo pode acadar unha porcentaxe elevada de acertos sen detectar correctamente a clase minoritaria.

### Fase 2. Preparación dos datos

A preparación (Data Preparation) é unha das fases que máis tempo require nun proxecto de Machine Learning. Inclúe a selección dos datos relevantes, a eliminación de duplicados, o tratamento dos valores perdidos e das inconsistencias, e a integración de información procedente de distintas fontes.

Ademais, os datos deben adaptarse aos requisitos do algoritmo mediante a codificación de variables categóricas, a creación de novas características (feature engineering) e a normalización das variables cando sexa necesario. Finalmente, o conxunto de datos divídese en adestramento, validación e test para permitir a construción e avaliación correcta do modelo.

### Fase 3. Modelado

O modelado consiste en seleccionar, construír e avaliar modelos de forma iterativa. Primeiro escóllense as técnicas máis axeitadas e defínense as probas e as métricas de avaliación. Despois, o modelo adéstrase cos datos dispoñibles e analízanse os resultados para melloralo.

Recoméndase comezar con modelos sinxelos, adaptar a preparación dos datos ás necesidades de cada algoritmo e prestar atención á creación de boas características, ao desbalanceo das clases e á función de erro. O proceso repítese ata conseguir un comportamento satisfactorio e unha estabilización do adestramento.

#### Adestramento, validación e test

Os datos divídense en tres conxuntos con funcións diferentes. O conxunto de adestramento úsase para axustar os parámetros do modelo, o de validación permite seleccionar o modelo e axustar os hiperparámetros e o de test emprégase para realizar a avaliación final con datos que o modelo non utilizou durante o desenvolvemento.

Unha distribución habitual consiste en reservar o 70% dos datos para adestramento e o 30% para test, utilizando unha parte dos datos de adestramento para a validación. Outra opción é repartir os datos nun 70% para adestramento, un 15% para validación e un 15% para test. Cando o conxunto de datos é pequeno, pode utilizarse a validación cruzada k-fold.

É importante analizar os erros, comprobar que o adestramento se estabiliza e evitar o sobreaxuste. A avaliación final debe realizarse exclusivamente co conxunto de test, que non debe utilizarse para tomar decisións durante o desenvolvemento.

#### Xeneralización e sobreaxuste (overfitting)

Na clasificación búscase unha función que estableza a mellor fronteira posible entre as distintas clases. Esta fronteira pode ter diferentes niveis de complexidade, pero debe adaptarse aos datos sen aprender en exceso os erros ou o ruído presentes neles.

Unha boa xeneralización conséguese cando o modelo aprende os patróns relevantes e funciona correctamente con datos novos. Pola contra, o sobreaxuste prodúcese cando o modelo se adapta demasiado aos datos de adestramento, incluídos os seus erros e particularidades, e perde capacidade para predicir correctamente en situacións que non viu anteriormente.

### Fase 4. Avaliación do modelo

A fase de avaliación (Evaluation) serve para seleccionar os mellores modelos, analizar os erros, comprobar que as métricas son axeitadas, revisar o proceso para garantir a súa auditabilidade e decidir se é necesario repetir algunha fase.

A avaliación **non debe basearse unicamente na accuracy**, senón que debe considerar distintas dimensións de calidade. A **performance** mide se o modelo detecta o que debe detectar, a **robustness** indica se funciona ante diferentes patróns de datos e a análise do **overfitting** permite comprobar se xeneraliza correctamente. Tamén deben estudarse o bias, a capacidade de explicar as predicións (explainability), a seguridade, a reproducibilidade dos resultados e a calidade dos datos de entrada.

#### Matriz de confusión

A matriz de confusión permite comparar as clases reais coas predicións do modelo. Nos problemas de clasificación binaria distingue catro resultados:

-   **Verdadeiros positivos (TP):** Cando se detecta correctamente a clase positiva

-   **Falsos positivos (FP):** Cando se predí como positiva unha observación que non o é

-   **Falsos negativos (FN):** Cando non se detecta unha observación positiva

-   **Verdadeiros negativos (TN):** Cando se identifica correctamente a clase negativa

Nos problemas multiclase, a matriz inclúe unha fila por clase real e unha columna por clase predita, e a diagonal representa os acertos.

#### Métricas de clasificación

A **accuracy** mide a proporción total de predicións correctas e calcúlase como:

$$
\text{Accuracy} = \frac{TP + TN}{N}
$$

onde $$N$$ representa o número total de observacións.

A **precision** indica que proporción das predicións positivas son correctas e calcúlase como:

$$
\text{Precision} = \frac{TP}{TP + FP}
$$

O **recall** ou sensibilidade mide que proporción dos positivos reais consegue detectar o modelo e calcúlase como:

$$
\text{Recall} = \frac{TP}{TP + FN}
$$

O **F1-score** combina a precision e o recall mediante a súa media harmónica, polo que permite valorar o equilibrio entre ambas as métricas. A súa fórmula é:

$$
F_1 = 2 \cdot
\frac{\text{Precision} \cdot \text{Recall}}
{\text{Precision} + \text{Recall}}
$$

Cando as clases están desbalanceadas, estas métricas adoitan ofrecer unha visión máis útil ca a accuracy por si soa.

#### Curva ROC e AUC

A curva ROC (*Receiver Operating Characteristic*) representa o rendemento dun clasificador binario para diferentes limiares de decisión. Compara a taxa de verdadeiros positivos (TPR) coa taxa de falsos positivos (FPR).

A taxa de verdadeiros positivos calcúlase como:

$$
\text{TPR} = \frac{TP}{TP + FN}
$$

A taxa de falsos positivos calcúlase como:

$$
\text{FPR} = \frac{FP}{FP + TN}
$$

A **AUC** (*Area Under the Curve*) mide a área baixo a curva ROC e permite valorar a capacidade do modelo para distinguir entre as dúas clases. Un valor de $$0{,}5$$ corresponde a unha capacidade de discriminación equivalente á dunha clasificación aleatoria, mentres que os valores máis próximos a $$1$$ indican unha mellor capacidade discriminativa.

#### Macro-F1 e probas de hipótese

En problemas multiclase, o Macro-F1 calcúlase obtendo o F1 de cada clase e facendo a media aritmética entre todas elas. Deste xeito, cada clase ten o mesmo peso, independentemente do seu número de observacións.

As probas de hipótese permiten comprobar se as diferenzas de rendemento entre modelos son estatisticamente significativas ou se poderían deber ao azar. Para iso pódense utilizar probas como o t-test, os intervalos de confianza do 95% ou o test de rangos asinados de Wilcoxon.

#### Avaliación de modelos de regresión

Nos problemas de regresión, o erro calcúlase comparando as predicións cos valores reais. O Mean Squared Error (MSE) é a media dos erros ao cadrado, polo que penaliza especialmente os erros grandes. O Mean Absolute Error (MAE) é a media dos valores absolutos dos erros e ofrece unha medida directa do seu tamaño medio. Pola súa banda, o Root Mean Squared Error (RMSE) é a raíz cadrada do MSE e exprésase nas mesmas unidades que a variable que se pretende predicir.

#### Análise do proceso e reproducibilidade

A **ceiling analysis** permite identificar que partes dun proceso composto por varias etapas contribúen máis ao erro. Para iso, avalíase cada etapa utilizando unha saída perfecta nas etapas anteriores, co obxectivo de medir as posibles melloras e determinar onde resulta máis útil actuar.

Cando un algoritmo inclúe **procesos pseudoaleatorios**, é recomendable **repetir** os experimentos máis de 30 veces para comprobar que os **resultados** **non dependen dunha execución concreta**. Tamén convén gardar as sementes de inicialización para facilitar a reproducibilidade e presentar a media e a desviación estándar dos resultados.

### Fase 5. Despregamento e mantemento

A fase de despregamento e mantemento (Deployment and Maintenance) consiste en integrar o modelo no sistema real, planificar a súa monitorización, documentar os resultados e avaliar periodicamente o seu rendemento. Tamén pode ser necesario probar novas características e substituír o modelo existente, sempre despois de realizar as probas correspondentes.

Unha arquitectura habitual integra o modelo mediante unha API, de maneira que o sistema en produción envía os datos e recibe unha predición ou decisión. Paralelamente, establécese un proceso de actualización que permite preparar novos datos, adestrar o modelo e despregalo cando se comprobe que ofrece resultados satisfactorios.

O proxecto non remata cando o modelo entra en produción, xa que as características dos datos e as condicións do contorno poden cambiar co tempo. Por iso, é necesario supervisar o seu funcionamento e detectar posibles variacións que afecten á calidade das predicións.

#### Tipos de cambios en produción

O concept drift prodúcese cando cambia a relación entre as variables de entrada e a variable obxectivo, é dicir, cando cambia:

$$
P(y \mid X)
$$

O data drift, pola súa banda, aparece cando cambia a distribución das variables de entrada, é dicir:

$$
P(X)
$$

aínda que a relación coa variable obxectivo poida manterse. Finalmente, o training-serving skew ocorre cando os datos utilizados durante o adestramento se procesan ou se distribúen de forma distinta aos datos que recibe o modelo en produción.

Detectar estes cambios é esencial para manter a fiabilidade do modelo, decidir cando debe actualizarse e garantir que continúa cumprindo os obxectivos establecidos.

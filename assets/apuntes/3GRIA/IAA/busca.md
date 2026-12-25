---
layout: new_apuntamentos
title: "Algoritmos de busca"
subject: "Aprendizaxe Automática I"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/busca.pdf"
---

## Espazos de busca

Un **algoritmo de busca** consiste nos pasos necesarios para atopar unha solución con propiedades específicas entre unha colección ou conxunto de solucións. Dado un conxunto de solucións (espazo), debemos atopar a mellor (ou unha razoable) de acordo con varios criterios.

Os **espazos de busca** poden ser ordenados (por exemplo, dicionarios), desordenados (*onde está Wally?*) ou de grandes dimensións. O problema de busca máis coñecido é o *problema do viaxante* (*Traveling Salesperson Problem*).

## Espazos de solución

Nun problema de optimización e busca, o obxectivo adoita ser atopar unha solución óptima (mínimo custo ou máximo beneficio) dentro dun **espazo de solucións**.

<figure id="fig-local_min">
  <img src="img/busca-1.png" alt="Representación dun espazo de solucións e unha ruta de baixo custo" width="482" height="239" loading="lazy">
  <figcaption>Representación dun espazo de solucións e unha ruta de baixo custo</figcaption>
</figure>

### Trampas nos espazos de busca

Durante o proceso de busca, os algoritmos poden atopar diversas dificultades ou “trampas” dependendo da forma da función obxectivo (*objective function*):

<figure id="fig-traps">
  <img src="img/busca-2.png" alt="Función obxectivo mostrando máximo global, máximos locais, mesetas (shoulders) e o estado actual" width="591" height="332" loading="lazy">
  <figcaption>Función obxectivo mostrando máximo global, máximos locais, mesetas
(<em>shoulders</em>) e o estado actual</figcaption>
</figure>

Entre os elementos críticos dunha paisaxe de busca atopamos:

-   **Estado actual (*current state*):** O punto de partida ou posición actual do algoritmo no espazo de estados.

-   **Máximo/Mínimo global:** O punto óptimo absoluto de toda a función.

-   **Máximo/Mínimo local:** Cimas ou vales que son mellores que os seus veciños inmediatos, pero peores que o óptimo global. Os algoritmos poden quedar atrapados aquí.

-   **Meseta (*shoulder*):** Unha zona chaira onde a pendente é cero, o que dificulta que o algoritmo saiba cara a onde avanzar.

## Métodos de busca

As estratexias e métodos empregados para a resolución de problemas de busca clasifícanse principalmente nos seguintes grupos:

-   **Exhaustiva:** Proba todas as combinacións posibles e xeralmente é inviable para espazos grandes.

-   **Ramificación e acoutamento:** Divide o problema, atopa límites superiores e inferiores para o erro ou a calidade (programación lineal). Require moito tempo e non todos os problemas poden ser acoutados.

-   **Aleatoria:** Xera exemplos aleatorios e escolle o mellor. Unha variante (busca local *greedy* ou *hill climbing* estocástico) xera cambios aleatorios a partir do mellor estado e actualízao se o novo é mellor.

-   **Mellora iterativa (*Iterative Improvement*):**

    -   *Gradient Descent* (baseado en gradiente, require derivadas).

    -   *Tabu Search* (baseado en memoria).

    -   *Simulated Annealing* (temple simulado, baseado en temperatura).

    -   *Evolutionary Algorithm* (algoritmos evolutivos, baseados en poboacións).

### Gradient descent (descenso polo gradiente)

Refírese aos métodos de aprendizaxe que buscan minimizar unha función obxectivo coa que se mide o rendemento do sistema. En cada punto no tempo, a política consiste en **elixir o seguinte paso que produza o menor valor** da función obxectivo. O parámetro de **taxa de aprendizaxe** refírese ao tamaño do paso tomado en cada momento. Cada paso calcúlase unicamente sobre a base da información local, o cal é extremadamente eficiente, pero introduce a posibilidade de quedar atrapado en mínimos locais. De forma análoga acontece co **hill climbing**, no que o obxectivo é maximizar a función obxectivo en vez de minimizala.

### Busca tabú

A busca tabú baséase en explorar a veciñanza da última solución para superar os mínimos locais mediante o uso de memoria. Trátase dunha exploración semialeatoria sustentada nun historial selectivo dos estados atopados durante a busca. Os novos estados (veciños) considéranse movementos viables só se non se atopan na lista tabú (regra tabú), facendo uso de memoria a curto e longo prazo. Ademais, a veciñanza dun estado non é un conxunto estático, senón que evoluciona e cambia segundo o historial da propia busca.

O proceso iterativo da busca tabú componse dun ciclo no cal o xestor de movementos xera os movementos, a función obxectivo avalíaos, elíxese o mellor movemento que non sexa tabú, e este aplícase sobre a solución actual para xerar un novo estado actual.

<figure>
  <img src="img/busca-3.png" alt="Ciclo da busca tabú" width="615" height="371" loading="lazy">
  <figcaption>Ciclo da busca tabú</figcaption>
</figure>

#### Exemplo práctico: o problema das 4 raíñas

Para entender mellor como funciona a busca tabú, o mellor exemplo é o problema de colocar 4 raíñas nun taboleiro de $$4\times4$$ de forma que ningunha ataque a outra (compartindo fila, columna ou diagonal). Cada columna ten exactamente unha raíña. Un estado descríbese coa fila de cada raíña (por exemplo, $$[1, 1, 1, 1]$$ significa que as catro están na primeira fila). O obxectivo é minimizar o número de conflitos (pares de raíñas que se atacan entre si) só podendo cambiar unha raíña de fila. Unha raíña que se mude non se pode volver mover durante as seguintes 2 iteracións para evitar bucles (**memoria tabú**).

**Execución paso a paso:**

1.  **Estado inicial: $$[1, 1, 1, 1]$$** (todas na mesma fila) $$\rightarrow$$ Ten **6 conflitos** e a lista tabú está baleira ($$\text{Tabú: } []$$).

2.  **Iteración 1:** O algoritmo proba todos os movementos posibles. O mellor movemento atopado é mover a segunda raíña á fila 4, obtendo o estado **$$[1, 4, 1, 1]$$** con **3 conflitos**. Engadimos a raíña 2 á lista tabú ($$\text{Tabú: } [Q_2]$$).

3.  **Iteración 2:** Desde $$[1, 4, 1, 1]$$, evítase mover a raíña 2 (porque é tabú). O mellor movemento permitido é mover a cuarta raíña á fila 3, chegando ao estado **$$[1, 4, 1, 3]$$** con só **1 conflito**. Actualízase a lista tabú ($$\text{Tabú: } [Q_2, Q_4]$$).

4.  **Iteración 3:** O algoritmo busca o seguinte mellor movemento evitando as pezas restrinxidas. O movemento óptimo é mover a primeira raíña á fila 2, acadando o estado **$$[2, 4, 1, 3]$$** con **0 conflitos**!

**Resultado:** Solución atopada con éxito. Ningunha raíña ataca a outra e o sistema atopa o óptimo global de 0 conflitos de forma eficiente grazas ao uso da memoria tabú.

### Simulated annealing (temple simulado)

Este método inspírase na simulación do arrefriamento dun material quentado. Un material sólido quéntase por riba do seu punto de fusión e logo arrefríase lentamente ata recuperar un estado sólido. A estrutura final depende do arrefriamento, formándose cristais grandes con baixa enerxía (óptimo) en arrefriamento lento e producíndose imperfeccións e alta enerxía en arrefriamento rápido. O **algoritmo de Metropolis** emprégase para simular o cambio de enerxía do sistema cando este se somete ao proceso de arrefriamento, conseguindo converxer cara a un estado final de baixa enerxía.

#### Funcionamento do algoritmo

O proceso realiza unha exploración aleatoria polas veciñanzas e avalía os novos estados baixo as seguintes regras:

-   Unha nova solución é aceptada directamente se **ten un custo menor** ca a anterior.

-   Se o custo é maior, a nova solución **pode aceptarse cunha certa probabilidade** baseada na diferenza de custos e nun parámetro denominado **“temperatura”**. Isto permítelle ao algoritmo escapar de mínimos locais.

#### Parámetros clave

Para implementar correctamente o algoritmo, débense definir aspectos como a temperatura máxima e mínima, o esquema de decrecemento da temperatura, a duración da temperatura (número de iteracións en cada nivel térmico), a función de avaliación ou custo e a inicialización do sistema.

### Algoritmos evolutivos

Inspirados na teoría da evolución natural das especies de Charles Darwin (1859) e formalizados por Holland en 1975, son heurísticas de busca que imitan este proceso mediante mecanismos de **selección natural** e **herdanza xenética**. O obxectivo é atopar as solucións mellor adaptadas (*best fitted*) seguindo un fluxo de xeración dunha poboación inicial de solucións, avaliación de todas elas mediante unha función de adecuación (*fitness function*) e recombinación e mutación dos mellores individuos para crear unha nova xeración. O proceso (ciclo xeracional e operadores xenéticos) repítese de forma cíclica aplicando os seguintes operadores:

-   **Selección:** Escolle os individuos máis aptos da poboación actual para que sexan os “nais” da seguinte xeración.

-   **Recombinación (*Crossover*):** Intercambia partes xenéticas entre os proxenitores para xerar descendentes que combinen as mellores características.

-   **Mutación:** Introduce pequenos cambios aleatorios no material xenético para manter a diversidade e evitar mínimos locais.

<figure>
  <img src="img/busca-4.png" alt="Diagrama do algoritmo" width="451" height="556" loading="lazy">
  <figcaption>Diagrama do algoritmo</figcaption>
</figure>

Respecto á **evolución**, mentres que na **Xeración 0** os individuos están distribuídos de forma aleatoria polo espazo de busca, nas sucesivas xeracións (**Xeración N**) os grupos concéntranse arredor dos máximos ou óptimos da función.

<figure>
  <img src="img/busca-5.png" alt="Ciclo de xeración e operadores xenéticos" width="1338" height="662" loading="lazy">
  <figcaption>Ciclo de xeración e operadores xenéticos</figcaption>
</figure>

Para implementar correctamente un algoritmo evolutivo débese escoller unha boa representación do problema, definir o tamaño da poboación e a taxa de mutación, determinar os criterios de selección, eliminación e os mellores operadores de cruzamento e mutación e establecer criterios de terminación claros (rendemento, escalabilidade e unha función de avaliación adecuada).

<figure>
  <img src="img/busca-6.png" alt="Distribución dos individuos na xeración 0 e na xeración N" width="244" height="207" loading="lazy">
  <figcaption>Distribución dos individuos na xeración 0 e na xeración N</figcaption>
</figure>

As súas **vantaxes principais** son que son doados de entender, soportan optimización multiobxectivo, funcionan ben en contornos con ruído, as respostas melloran co tempo e son inherentemente paralelos (sinxelos de distribuír).

### NEAT (Neuroevolution of Augmenting Topologies)

Desenvolvido por Stanley e Miikkulainen (2002), é un enfoque avanzado que non só optimiza os pesos dunha rede neuronal, senón tamén a súa propia **forma e topoloxía**:

1.  **Paso 1 (Iniciar ao mínimo):** As entradas conéctanse directamente ás saídas, sen nodos ocultos ao principio.

2.  **Paso 2 (Mutar estrutura):** Divídese unha ligazón para engadir un nodo ou engádense novas conexións; os pesos tamén mutan.

3.  **Paso 3 (Cruzar por historial):** Empréganse números de innovación para aliñar xenes coincidentes durante o cruzamento.

4.  **Paso 4 (Protexer con especies):** As redes similares agrúpanse en “especies” e compiten principalmente entre elas, dándolles tempo ás novas estruturas para axustarse e mellorar.

<figure>
  <img src="img/busca-7.png" alt="Infografía explicativa dos distintos pasos" width="1400" height="512" loading="lazy">
  <figcaption>Infografía explicativa dos distintos pasos</figcaption>
</figure>

---
layout: new_apuntamentos
title: "Aprendizaxe supervisada"
subject: "Aprendizaxe Automática I"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/aprendizaxe-supervisada.pdf"
---

## Introdución

### Aprendizaxe supervisada e regresión

Na **aprendizaxe supervisada** dispoñemos dun conxunto de exemplos nos que cada un ten un conxunto de características e un valor para cada unha delas. Todos os exemplos teñen as mesmas características e, para cada exemplo de adestramento, coñecemos un valor obxectivo (*target*). O obxectivo é atopar unha función que realice o mapeo entre as características e o valor obxectivo co menor erro posible e cunha boa xeneralización, ou en outras palabras, que funcione ben tamén con exemplos que non viu durante o adestramento, que non "memorice". No caso da **regresión**, o valor obxectivo é numérico.

### Modelos lineais e non lineais

Atopar a función correcta consiste en facer que unha curva se axuste aos puntos observados. Segundo a natureza dos datos, esa función pode ser **lineal** (unha recta que pasa polo medio da nube de puntos, con puntos que se distribúen arredor dela) ou **non lineal** (unha curva, por exemplo en forma de parábola ou «U», que describe mellor datos que baixan e logo soben).

### Infraxuste e sobreaxuste

Cando un modelo ten que axustarse aos datos poden producirse principalmente dous tipos de erros derivados dunha mala elección da súa complexidade. Se o modelo resulta demasiado complexo, a curva resultante acaba por non reflectir correctamente a tendencia real dos puntos. Pola contra, se o modelo é demasiado simple tampouco logra representar a realidade, xa que unha liña recta non é quen de capturar comportamentos complexos como uns datos que baixan e logo volven subir.

O extremo crítico dun modelo excesivamente complexo coñécese como **sobreaxuste ou overfit**. Neste escenario, a función matemática pasa exactamente por todos os puntos de adestramento debuxando curvas e oscilacións moi pronunciadas entre eles. Como consecuencia directa diso, o modelo limítase a memorizar os exemplos e o ruído que conteñen, perdendo por completo a súa capacidade para xeneralizar e funcionar correctamente ante datos novos.

### Clasificación: aprender unha clase a partir de exemplos

Na clasificación o problema estrutúrase igual que na regresión pero o valor obxectivo é unha clase en vez dun número. Todos os exemplos comparten as mesmas características e contan cunha clase asignada; búscase atopar unha función que separe os positivos dos negativos ou unha clase das demais no caso multiclase. Segundo como se distribúan os exemplos no espazo, a separación pode ser lineal mediante unha recta ou plano ou non lineal se fai falla unha fronteira curva.

<figure>
  <img src="img/aprendizaxe-supervisada-1.png" alt="Tipos de separación" width="647" height="296" loading="lazy">
  <figcaption>Tipos de separación</figcaption>
</figure>

### Equilibrio nesgo-varianza

O compromiso entre o nesgo e a varianza describe o equilibrio necesario entre un modelo demasiado simple e outro excesivamente complexo. Un modelo simple pode pasar por alto patróns importantes debido a un nesgo alto, mentres que un modelo moi complexo acaba aprendendo o propio ruído dos datos de adestramento por mor dunha varianza alta. O obxectivo principal é atopar o punto medio para que o modelo funcione con precisión ante datos novos.

Neste contexto distínguense dous tipos de erro. Por unha banda o erro de nesgo xorde cando o modelo non consegue representar correctamente o concepto. Por outra banda o erro de varianza aparece cando o modelo se especializa en exceso no conxunto de adestramento caendo no sobreaxuste. Para mitigar este erro de varianza utilízase a regularización, unha técnica que consiste en favorecer funcións máis suaves e menos complexas nas que a saída varía de forma gradual coa entrada.

<figure>
  <img src="img/aprendizaxe-supervisada-2.png" alt="Dilema nesgo-varianza (bias-variance)" width="799" height="484" loading="lazy">
  <figcaption>Dilema nesgo-varianza (bias-variance)</figcaption>
</figure>

## Aproximacións lineais

### Estimación por mínimos cadrados

A aproximación lineal é a forma máis sinxela de abordar a regresión. No modelo de regresión lineal simple a saída exprésase como

$$
y = w_0 + w_1 x + \varepsilon,
$$

onde $$w_0$$ e $$w_1$$ son os parámetros e $$\varepsilon$$ é o termo de erro. A estimación da saída para o exemplo $$i$$ é

$$
\hat{y}_i \approx \hat{w}_0 + \hat{w}_1 x_i .
$$

A diferenza entre o valor real e o estimado, $$y_i - \hat{y}_i$$, é o residuo, e o método de mínimos cadrados escolle os parámetros que minimizan a suma dos cadrados dos residuos, $$\sum_i (y_i - \hat{y}_i)^2$$.

Os estimadores de mínimos cadrados son

$$
\hat{w}_1 = \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sum_i (x_i - \bar{x})^2},
\qquad
\hat{w}_0 = \bar{y} - \hat{w}_1 \bar{x}.
$$

### Regresión lineal múltiple

Cando hai varias características o modelo xeneralízase a

$$
y = w_0 + w_1 x_1 + w_2 x_2 + \dots + w_n x_n + \varepsilon .
$$

Este método ten unhas hipóteses: a relación entre as variables $$x$$ e a saída $$y$$ é lineal, os residuos $$y_i - \hat{y}_i$$ son independentes, seguen unha distribución normal de media cero e teñen varianza constante (homocedasticidade), e as variables de entrada non son combinación lineal unhas doutras.

A estimación de mínimos cadrados escríbese en forma matricial como

$$
\hat{W} = (X^T X)^{-1} (X^T Y).
$$

O inconveniente práctico é que a inversión de matrices ten un custo aproximado de $$O(n^3)$$ no número de características $$n$$, polo que non escala ben cando o número de características é grande.

### Clasificación linealmente separable

O caso máis sinxelo de clasificación é aquel no que as clases son linealmente separables. Con dúas características, a función discriminante é

$$
f(\mathbf{x}) = w_0 + w_1 x_1 + w_2 x_2 .
$$

A ecuación $$f(x) = 0$$ define o hiperplano (neste caso unha recta) de separación. Os elementos dunha clase cumpren $$f(x) < 0$$ e os da outra clase cumpren $$f(x) > 0$$. Na gráfica, no espazo $$X_1$$–$$X_2$$, os círculos quedan do lado $$f(\mathbf{x}) < 0$$ e os triángulos do lado $$f(\mathbf{x}) > 0$$.

<figure>
  <img src="img/separable.svg" alt="Dúas clases linealmente separables pola recta f(x)=0" width="430" height="330" loading="lazy">
  <figcaption>Dúas clases linealmente separables pola recta <span
class="math inline">\(f(\mathbf{x})=0\)</span></figcaption>
</figure>

## Perceptrón e regra delta

### O perceptrón

O perceptrón representa o punto de partida fundamental no estudo das redes neuronais artificiais e da aprendizaxe automática, xa que constitúe o modelo máis sinxelo de neurona artificial capaz de realizar unha separación lineal dos datos. Nunha rede de tipo feedforward cada neurona artificial recibe un conxunto de entradas que poden proceder ben doutras neuronas da capa anterior ou ben de fontes externas e xera unha única saída. Esta saída obtense mediante unha combinación sinxela dos valores recibidos e transmítese despois a todas as neuronas da capa seguinte ou ben forma parte ou a totalidade da saída final de toda a rede.

A función $$f$$ é a función de activación, que se emprega para xerar a saída $$y$$ da neurona a partir das súas entradas. Ten que cumprirse $$y = f(z)$$, onde $$z$$ é unha combinación das entradas,

$$
z = \sum_{i=1}^{n} w_i x_i = w_1 x_1 + w_2 x_2 + \dots + w_n x_n .
$$

Na versión clásica a función de activación é un limiar (función escalón) en $$0{,}5$$:

$$
f(z) =
\begin{cases}
0, & \text{se } z < 0{,}5 \\
1, & \text{se } z \geq 0{,}5
\end{cases}
$$

As activacións deberían estar no intervalo entre 0 e 1.

### Perceptrón e operacións booleanas

Cos pesos axeitados un perceptrón pode implementar operacións booleanas.

##### AND.

Con dúas entradas $$X_1, X_2$$, a táboa de verdade da AND só dá 1 cando ambas valen 1. Probando $$W_1 = W_2 = 0{,}1$$, o resultado para $$(1,1)$$ é $$f(0{,}1 + 0{,}1) = f(0{,}2) = 0$$, que é incorrecto, polo que eses pesos non serven. Con $$W_1 = W_2 = 0{,}3$$ obtense $$f(0)=0$$, $$f(0{,}3)=0$$, $$f(0{,}3)=0$$ e $$f(0{,}6)=1$$, que é correcto nos catro casos. Xeometricamente, unha recta separa o punto $$(1,1)$$ dos outros tres.

<div class="table-scroll" markdown="1">

| $$X_1$$ | $$X_2$$ | AND |
|:-------:|:-------:|:---:|
|    0    |    0    |  0  |
|    0    |    1    |  0  |
|    1    |    0    |  0  |
|    1    |    1    |  1  |

</div>

##### OR.

A OR dá 1 se polo menos unha entrada vale 1. Con $$W_1 = W_2 = 0{,}6$$ obtense $$f(0)=0$$, $$f(0{,}6)=1$$, $$f(0{,}6)=1$$ e $$f(1{,}2)=1$$, correcto en todos os casos. Unha recta separa o punto $$(0,0)$$ dos outros tres.

<div class="table-scroll" markdown="1">

| $$X_1$$ | $$X_2$$ | OR  |
|:-------:|:-------:|:---:|
|    0    |    0    |  0  |
|    0    |    1    |  1  |
|    1    |    0    |  1  |
|    1    |    1    |  1  |

</div>

##### NOT e necesidade do nesgo.

A NOT ten unha única entrada $$x$$ e unha saída que debe ser a inversa: se $$x=1$$ entón $$y=0$$, e se $$x=0$$ entón $$y=1$$.

<div class="table-scroll" markdown="1">

| $$X$$ | NOT |
|:-----:|:---:|
|   0   |  1  |
|   1   |  0  |

</div>

Con só un peso $$w$$, para $$x=0$$ o resultado é sempre $$f(w \cdot 0) = f(0) = 0$$, sexa cal sexa o valor do peso $$w$$. Polo tanto este perceptrón non pode implementar a NOT: fai falta algo máis, o valor de nesgo (*bias*).

O nesgo $$b$$ é un termo que se engade á suma e que se pode ver como unha entrada constante de valor 1 co peso $$b$$. A expresión xeral da saída é

$$
y = f(z), \qquad z = b + \sum_{i=1}^{n} w_i x_i .
$$

Con $$W = -0{,}5$$ e $$b = 0{,}5$$ a NOT funciona: para $$X=0$$, $$f(-0{,}5\cdot 0 + 0{,}5) = f(0{,}5) = 1$$, e para $$X=1$$, $$f(-0{,}5\cdot 1 + 0{,}5) = f(0) = 0$$.

##### NAND.

Con distintos parámetros de rede (pesos e nesgos) é posible implementar relacións diferentes entre entrada e saída. A NAND dá 0 só cando ambas as entradas valen 1.

<div class="table-scroll" markdown="1">

| $$X_1$$ | $$X_2$$ | NAND |
|:-------:|:-------:|:----:|
|    0    |    0    |  1   |
|    0    |    1    |  1   |
|    1    |    0    |  1   |
|    1    |    1    |  0   |

</div>

Con $$B = 0{,}75$$ e $$W_1 = W_2 = -0{,}25$$, a saída é $$Y = f(0{,}75 - 0{,}25 (X_1 + X_2))$$, o que dá $$f(0{,}75)=1$$ para $$(0,0)$$, $$f(0{,}5)=1$$ para $$(0,1)$$ e $$(1,0)$$, e $$f(0{,}25)=0$$ para $$(1,1)$$.

### Regra delta

Para que unha rede aprenda hai que axustar os seus pesos, e a regra delta (regra de actualización) é a que o fai. Coa función de activación limiar xa vista, a neurona devolve 1 se a combinación das entradas supera o limiar $$0{,}5$$ e 0 noutro caso.

A regra funciona por épocas. Para todos os exemplos dun conxunto de exemplos clasificados (unha época) acumúlase

$$
\Delta w_i = \Delta w_i + \alpha \,(d - f(x))\, x_i ,
$$

onde $$d$$ é o valor desexado e $$\alpha$$ é a taxa de aprendizaxe. Despois de cada época actualízanse os pesos segundo

$$
w_i = w_i + \Delta w_i .
$$

Co signo $$d - f(x)$$ os pesos móvense no sentido que reduce o erro.

### Aprendizaxe como cambio de parámetros e límites do perceptrón

Cambiando os parámetros da rede (pesos das conexións e nesgos das neuronas) é posible implementar diferentes relacións entre entrada e saída. Por tanto, se queremos que unha rede aprenda a relación entrada/saída implícita nun conxunto de adestramento, o algoritmo de aprendizaxe só ten que modificar eses parámetros.

Con todo, certas relacións entrada/saída requiren redes máis complexas que unha soa neurona (ademais da capa de entrada). O perceptrón non serve para todos os problemas, e o exemplo clásico é a XOR (Minsky & Papert, 1969).

<figure>
  <img src="img/xor.svg" alt="A XOR: ningunha recta separa os puntos con saída 1 dos puntos con saída 0" width="420" height="330" loading="lazy">
  <figcaption>A XOR: ningunha recta separa os puntos con saída 1 dos puntos con saída
0</figcaption>
</figure>

## Redes neuronais

### Redes de perceptróns - XOR

O problema da XOR resólvese combinando perceptróns en capas. A XOR pode expresarse como

$$
\mathrm{XOR}(x_1,x_2) = \mathrm{AND}\big(\mathrm{OR}(x_1,x_2),\ \mathrm{NAND}(x_1,x_2)\big),
$$

é dicir, $$(x_1 \lor x_2) \land \lnot (x_1 \land x_2)$$. A rede ten unha neurona $$N1$$ que implementa a OR das dúas entradas $$x_1$$ e $$x_2$$, unha neurona $$N2$$ que implementa a NAND das mesmas entradas, e unha neurona de saída $$O$$ que implementa a AND das saídas de $$N1$$ e $$N2$$ ($$y_1$$ e $$y_2$$). Cada neurona ten o seu nesgo ($$B_1$$, $$B_2$$ e $$B_O$$) e os pesos denomínanse $$W_{1,1}$$, $$W_{1,2}$$, $$W_{2,1}$$, $$W_{2,2}$$, $$W_{1,O}$$ e $$W_{2,O}$$.

Por exemplo, calculando con $$Y_1 = f(0{,}6X_1 + 0{,}6X_2)$$ (OR), $$Y_2 = f(0{,}75 - 0{,}25 (X_1+X_2))$$ (NAND) e $$Y_O = f(0{,}3Y_1 + 0{,}3Y_2)$$ (AND), obtense:

<div class="table-scroll" markdown="1">

| $$X_1$$ | $$X_2$$ |  $$Y_1$$ (OR)  | $$Y_2$$ (NAND)  | $$Y_O$$ (AND)  | XOR |
|:-------:|:-------:|:--------------:|:---------------:|:--------------:|:---:|
|    0    |    0    |   $$f(0)=0$$   | $$f(0{,}75)=1$$ | $$f(0{,}3)=0$$ |  0  |
|    0    |    1    | $$f(0{,}6)=1$$ | $$f(0{,}5)=1$$  | $$f(0{,}6)=1$$ |  1  |
|    1    |    0    | $$f(0{,}6)=1$$ | $$f(0{,}5)=1$$  | $$f(0{,}6)=1$$ |  1  |
|    1    |    1    | $$f(1{,}2)=1$$ | $$f(0{,}25)=0$$ | $$f(0{,}3)=0$$ |  0  |

</div>

### Perceptrón multicapa

O perceptrón multicapa amplía o modelo básico introducindo un conxunto de entradas, varias capas de neuronas interconectadas mediante pesos e unhas saídas finais. Para dotar o sistema de capacidade de aprendizaxe complexa, as neuronas empregan funcións de activación non lineais como a típica función sigmoide en forma de S.

A capacidade de separación medra coa complexidade da estrutura: mentres que unha soa neurona realiza unha separación lineal simple de dúas clases, unha capa con varias neuronas en paralelo permite trazar múltiples rectas para separar varias clases. Por último, unha rede provista dunha capa oculta e varias saídas combina todas estas rectas para delimitar rexións complexas, chegando mesmo a illar clases que quedan completamente rodeadas por outras.

<figure>
  <img src="img/aprendizaxe-supervisada-5.png" alt="Perceptrón multicapa" width="656" height="272" loading="lazy">
  <figcaption>Perceptrón multicapa</figcaption>
</figure>
<figure>
  <img src="img/aprendizaxe-supervisada-6.png" alt="Tipos de arquitecturas" width="656" height="272" loading="lazy">
  <figcaption>Tipos de arquitecturas</figcaption>
</figure>

### Retropropagación para clasificación e para regresión

Na arquitectura con capa de entrada, capas ocultas (da capa 1 á capa $$K$$) e capa de saída, o uso da rede depende do tipo de problema. Para clasificación, cada nodo da saída representa unha clase, e a clase de saída é a que corresponde ao nodo co valor de saída máis alto. Para regresión, hai un único nodo de saída e o valor predicho para a variable numérica de saída é a saída dese nodo.

O proceso de aprendizaxe comeza comprobando se a saída é o resultado esperado. Se non o é, calcúlase o erro, que despois se propaga cara atrás pola rede.

### Descenso do gradiente

A forma de reducir o erro é o descenso do gradiente (*gradient descent*). A idea é mover cada parámetro na dirección en que o erro $$E$$ diminúe, usando a derivada parcial do erro respecto ao parámetro. A regra de actualización é

$$
\Delta w = -\left(\alpha \, \frac{\partial E}{\partial w}\right),
$$

onde $$w$$ son os parámetros, $$\Delta w$$ as actualizacións dos parámetros, $$E$$ é o erro (ou perda) e $$\alpha$$ é a taxa de aprendizaxe.

### O algoritmo de retropropagación

A retropropagación (*backpropagation*) aplica o descenso do gradiente ás capas dunha rede. Na rede do exemplo hai tres entradas $$I_1, I_2, I_3$$, dúas neuronas na capa 1 ($$N_1$$, $$N_2$$), dúas na capa 2 ($$N_3$$, $$N_4$$) e tres saídas ($$O_1, O_2, O_3$$), cos pesos $$W_{k,j}$$ de cada capa $$k$$ e os nesgos $$b$$ de cada neurona.

Para os parámetros da última capa (capa 3), por exemplo,

$$
W_{3.1} = W_{3.1} + \Delta_{w3.1}, \qquad
\Delta_{w3.1} = -\left(\eta \times \frac{\partial E}{\partial w_{3.1}}\right),
$$

e a derivada $$\partial E / \partial w_{3.1}$$ depende das saídas da rede.

Para a capa 2, igualmente $$W_{2.1} = W_{2.1} + \Delta_{w2.1}$$ con $$\Delta_{w2.1} = -(\eta \times \partial E/\partial w_{2.1})$$, pero agora a derivada depende das saídas da rede e das derivadas do erro respecto aos parámetros da capa 3, que xa están calculadas.

Para a capa 1 ocorre o mesmo, como se ve co nesgo $$b_{1.1}$$: $$b_{1.1} = b_{1.1} + \Delta_{b1.1}$$, con $$\Delta_{b1.1} = -(\eta \times \partial E/\partial b_{1.1})$$, e a derivada depende das saídas e das derivadas respecto aos parámetros da capa 2 (xa calculadas). Esta é a razón do nome: o erro propágase cara atrás, reutilizando os cálculos da capa posterior.

### Orixes e pasos da retropropagación

A retropropagación nútrese de varios fitos históricos clave: a regra da cadea de Leibniz en 1676, o método do estado adxunto de Pontryagin en 1950, a corrección de erros de Rosenblatt en 1962, o descenso do gradiente estocástico de Amari en 1967, a diferenciación automática inversa de Linnainmaa en 1970, a formulación inicial da retropropagación por Werbos en 1982 e a súa popularización definitiva por Rumelhart et al. en 1986.

O procedemento operativo consta de cinco fases:

1.  Presentar cada exemplo de adestramento $$(x^{(i)}, d^{(i)})$$.

2.  Calcular a resposta obtida pola rede $$f(x^{(i)})$$.

3.  Propagar o erro cara atrás para construír de forma iterativa a derivada do erro en cada capa.

4.  Gardar as derivadas parciais resultantes.

5.  Actualizar os pesos unha vez procesados todos os exemplos.

### Arquitecturas de redes neuronais

Distínguense dous tipos de arquitectura segundo a forma da rede. Na compresión, a rede estreita no medio (por exemplo cinco neuronas de entrada, dúas na capa oculta e cinco na saída), de xeito que obriga a comprimir a información nunha representación máis pequena. Na xeración de características, a capa oculta é máis ancha que a entrada (por exemplo tres entradas, cinco neuronas ocultas e dúas saídas), de maneira que a rede xera novas características a partir das orixinais.

<figure>
  <img src="img/aprendizaxe-supervisada-7.png" alt="Compresión e xeración de características" width="512" height="229" loading="lazy">
  <figcaption>Compresión e xeración de características</figcaption>
</figure>

### Funcións de activación

A función de activación determina o tipo de separación que a rede pode facer. Unha función de activación lineal só permite unha separación lineal, mentres que unha función de activación non lineal permite separacións complexas.

Tres funcións de activación comúns, coas súas derivadas, son:

$$
\begin{aligned}
\mathrm{sigm}(z) &= \frac{1}{1+e^{-z}}, &
\mathrm{sigm}'(z) &= \mathrm{sigm}(z)\,\big(1-\mathrm{sigm}(z)\big), \\
\tanh(z) &= \frac{e^{z}-e^{-z}}{e^{z}+e^{-z}}, &
\tanh'(z) &= 1-\tanh(z)^2, \\
\mathrm{ReLU}(z) &= \begin{cases} z, & z>0 \\ 0, & z \leq 0 \end{cases}, &
\mathrm{ReLU}'(z) &= \begin{cases} 1, & z>0 \\ 0, & z \leq 0 \end{cases}
\end{aligned}
$$

A sigmoide, a tanxente hiperbólica e a ReLU (*Rectified Linear Unit*) represéntanse nas gráficas ao final deste apartado.

Hai que comprobar que os valores desexados son compatibles co rango da función de saída, especialmente nas regresións.

<figure>
  <img src="img/aprendizaxe-supervisada-8.png" alt="Separación lineal e non lineal" width="512" height="229" loading="lazy">
  <figcaption>Separación lineal e non lineal</figcaption>
</figure>
<figure>
  <img src="img/aprendizaxe-supervisada-9.png" alt="Gráficas das funcións de activación" width="1194" height="306" loading="lazy">
  <figcaption>Gráficas das funcións de activación</figcaption>
</figure>

### Vantaxes da retropropagación

Os métodos analíticos de clasificación e regresión manexan mal o ruído e son sensibles ás aproximacións numéricas. As redes neuronais artificiais (ANN), en cambio:

-   Son robustas ao ruído e ás aproximacións.

-   Baséanse nun modelo simplificado dunha neurona.

-   Admiten adestramento incremental.

-   Comprimen a información de moitos exemplos nun modelo pequeno.

## Algoritmos clásicos

### K-NN

O algoritmo consiste en atopar os $$k$$ patróns do conxunto máis semellantes ao que se quere clasificar e, despois, seleccionar unha clase entre as dos patróns coñecidos. Os problemas do método son definir a distancia, definir a selección da clase e os problemas non lineais.

### Naïve Bayes

O clasificador Naïve Bayes parte do teorema de Bayes,

$$
P(A \mid B) = \frac{P(B \mid A)\, P(A)}{P(B)},
$$

no que $$P(A \mid B)$$ é a probabilidade a posteriori, $$P(A)$$ é a probabilidade a priori, e o cociente $$P(B \mid A)/P(B)$$ é o apoio (*support*) que a evidencia $$B$$ dá á hipótese $$A$$.

Aplicado á clasificación, escóllese a clase $$y$$ que maximiza a probabilidade condicionada ao exemplo $$x$$:

$$
\begin{aligned}
\hat{y} &= \arg\max_{y \in Y} P(y \mid x) \\
        &= \arg\max_{y \in Y} \frac{P(x \mid y)\, P(y)}{P(x)} \\
        &= \arg\max_{y \in Y} P(x \mid y)\, P(y) \\
        &= \arg\max_{y \in Y} P(x \mid y).
\end{aligned}
$$

Elimínase $$P(x)$$ porque é constante para todas as clases, e a última liña supón clases equiprobables, de modo que tamén se pode omitir $$P(y)$$. Coa hipótese de independencia entre as características (de aí o «naïve»), a probabilidade conxunta factorízase:

$$
\begin{aligned}
\arg\max_{y \in Y} P(x \mid y)\, P(y)
 &= \arg\max_{y \in Y} P(x_1, x_2, x_3, \dots, x_n \mid y)\, P(y) \\
 &= \arg\max_{y \in Y} P(x_1 \mid y)\, P(x_2 \mid y) \cdots P(x_n \mid y)\, P(y) \\
 &= \arg\max_{y \in Y} P(y) \prod_{i=1}^{n} P(x_i \mid y).
\end{aligned}
$$

### Árbores de decisión

Unha árbore de decisión crea decisións encadeadas segundo os valores das características. Cada nodo está asociado aos exemplos do conxunto de adestramento que clasifica.

#### Entropía

A entropía dun conxunto é a medida da diversidade dos seus elementos. Un conxunto ten a maior entropía se cada un dos seus elementos pertence a unha clase diferente. Canto maior é a entropía, maior é a heteroxeneidade (diversidade) e menor a homoxeneidade. A fórmula é

$$
\mathrm{entropy}(S) = -\sum_{i=1}^{n} P(x_i)\,\log_2 P(x_i),
$$

onde $$P(x_i)$$ é a probabilidade de escoller un elemento da clase $$x_i$$.

#### Ganancia de información

A mellor división (*split*) é a que produce a maior redución de entropía, é dicir, a maior ganancia de información (IG). Para un atributo $$A$$ que divide $$S$$ en subconxuntos ($$A=a_1$$, $$A=a_2$$, …), a ganancia é a entropía do conxunto menos a media ponderada das entropías dos subconxuntos:

$$
IG(S,A) = \mathrm{entropy}(S) - \sum_{v} \frac{|S_v|}{|S|}\,\mathrm{entropy}(S_v).
$$

#### Algoritmo ID3 e C4.5/C5.0

O algoritmo ID3 segue estes pasos:

1.  Crear a raíz. Se $$p_+ = 1$$, a raíz é «+». Se $$p_- = 1$$, a raíz é «$$-$$». Se $$\text{Attributes} = \emptyset$$, a raíz é o valor obxectivo máis común nos exemplos.

2.  Tomar como $$A$$ o atributo con mellor ganancia de información.

3.  Asignar $$A$$ á raíz.

4.  Para cada valor posible $$v$$ de $$A$$, engadir unha rama $$A = v$$. Sexa $$\text{Examples}_v$$ o conxunto de exemplos nos que $$A = v$$. Se $$\text{Examples}_v = \emptyset$$, engadir unha rama co valor obxectivo máis común en *Examples*. Se non, chamar a $$\text{ID3}(\text{Examples}_v, \text{Target}, \text{Attributes} \setminus \{A\})$$.

O C4.5/C5.0 (Quinlan, 1996) é semellante a ID3, pero admite atributos continuos (que discretiza), permite valores ausentes (os exemplos non se usan no cálculo da entropía), permite custos diferentes para os atributos e incorpora poda (*pruning*).

### Ensembles de aprendizaxe

Os *ensembles* combinan varios modelos débiles para obter un modelo máis forte.

O *boosting* nace da pregunta de se un conxunto de aprendices débiles pode crear un único aprendiz forte. A clasificación combina os resultados de todos os modelos, os exemplos mal clasificados gañan importancia no erro en cada iteración, e adéstranse novas árbores para axustar o erro residual.

O *bagging*, de *bootstrap aggregating*, selecciona aleatoriamente os subconxuntos de datos, adestra varios aprendices, e combina as súas saídas, por votación na clasificación e por media na regresión.

### XGBoost (eXtreme Gradient Boosting)

XGBoost é unha máquina de *gradient boosting* optimizada. Usa moitas árbores pequenas, clasifica un exemplo sumando as puntuacións de cada unha das árbores, adestra engadindo árbores que melloran o resultado (ou podando), e cada árbore axústase para predicir o erro residual.

## Tendencias recentes

### Aprendizaxe profunda (deep learning)

A aprendizaxe profunda alterna capas de predición con capas de detección de características e decorrelación. As técnicas empregadas ideáronse nos anos 70 e 80, e agora benefícianse da enorme potencia de cálculo dispoñible.

Nas redes convolucionais, os detectores de características son os núcleos de convolución (*convolution kernels*), pequenas matrices que se deslizan sobre a imaxe buscando patróns.

Unha arquitectura típica componse de:

-   Capas convolucionais, que aplican convolucións para obter mapas de características.

-   Capas de *pooling* (submostraxe), que reducen as dimensións dos mapas de características (combinan características e/ou decorrelan).

-   Capas densas, semellantes ás capas «ocultas» dunha rede neuronal clásica.

<figure>
  <img src="img/aprendizaxe-supervisada-10.png" alt="Arquitectura convolucional completa" width="691" height="256" loading="lazy">
  <figcaption>Arquitectura convolucional completa</figcaption>
</figure>

Os detectores de características aprendidos son xerárquicos. Nas primeiras capas detectan elementos simples como bordos e liñas con distintas orientacións, nas capas intermedias partes de obxectos (por exemplo, ollos, narices ou bocas) e nas últimas capas obxectos completos (caras).

<figure>
  <img src="img/aprendizaxe-supervisada-11.png" alt="Exemplo de detección" width="683" height="179" loading="lazy">
  <figcaption>Exemplo de detección</figcaption>
</figure>

### Memoria a curto e longo prazo (LSTM)

As LSTM (*Long Short-Term Memory*) son un tipo de capa pensada para datos secuenciais. Cada capa $$l$$ recibe a saída da capa anterior e mantén un estado de cela $$c_t^{(l)}$$ e un estado oculto $$h_t^{(l)}$$ que pasan dun instante ao seguinte. A cela contén catro bloques: a porta de esquecemento (*forget gate*, sigmoide, con nesgo $$b_f$$, que controla canta información do estado anterior se mantén), a memoria candidata (*memory cell*, tanh, con nesgo $$b_c$$), a porta de entrada (*input gate*, sigmoide, con nesgo $$b_i$$, que decide canta información nova se engade) e a porta de saída (*output gate*, sigmoide, con nesgo $$b_o$$, que controla o estado oculto que sae). O estado de cela actualízase multiplicando polo esquecemento e sumando a nova información, e a saída $$h_t^{(l)}$$ obtense multiplicando a porta de saída pola tanh do estado de cela. A entrada é $$x_t^{(l)}$$. (Na figura, as etiquetas da porta de entrada e da memoria aparecen intercambiadas respecto a esta notación, que é a habitual.)

<figure>
  <img src="img/aprendizaxe-supervisada-12.png" alt="Cela LSTM" width="656" height="269" loading="lazy">
  <figcaption>Cela LSTM</figcaption>
</figure>

### Transformers e mecanismo de atención

A arquitectura *Transformer* divídese en codificador (*encoder*) e decodificador (*decoder*). O codificador recibe unha entrada e constrúe unha representación numérica dela (as súas características), o que significa que o modelo está optimizado para adquirir comprensión da entrada. O decodificador usa a representación do codificador xunto con outras entradas para xerar unha secuencia obxectivo, polo que o modelo está optimizado para xerar saídas.

O fluxo é o seguinte. A secuencia de entrada, unha secuencia de palabras ou *tokens* que o modelo procesará, pasa por unha capa de *embedding* (e unha codificación posicional). No codificador, a auto-atención (*self-attention*) fai que os *tokens* se miren entre si, calculándose as consultas, chaves e valores (*queries, keys, values*) a partir dos estados do codificador. Despois vén a rede *feed-forward*, que procesa a información tomada doutros *tokens*. Hai conexións residuais e normalización de capas (*Add & Norm*) en cada paso, e o bloque repítese $$N$$ veces. No decodificador, a auto-atención enmascarada (*masked*) fai que cada *token* só vexa os anteriores, con consultas, chaves e valores calculados a partir dos estados do decodificador. A atención decodificador-codificador fai que o *token* obxectivo mire á fonte, con consultas dos estados do decodificador e chaves e valores dos estados do codificador. Remata cunha capa lineal e unha *softmax* que dá as probabilidades de saída. As saídas entran desprazadas á dereita.

<figure>
  <img src="img/aprendizaxe-supervisada-13.png" alt="Diagrama do Transformer e do mecanismo de atención" width="899" height="538" loading="lazy">
  <figcaption>Diagrama do Transformer e do mecanismo de atención</figcaption>
</figure>

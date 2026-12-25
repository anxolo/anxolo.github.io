---
layout: new_apuntamentos
title: "Aprendizaxe por reforzo"
subject: "Aprendizaxe Automática I"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/aprendizaxe-reforzo.pdf"
---

## Aprendizaxe por reforzo

### Tipos de problemas

Os problemas de **secuencias de accións** (*action sequences*) caracterízanse por estaren formados precisamente por sucesións de accións nas que existe unha **interacción cunha contorna** (*environment*) e onde a **calidade dunha acción a miúdo só se coñece ao final do episodio**, sendo a **robótica** un dos seus campos típicos de aplicación.

### Definición

A aprendizaxe por reforzo consiste en **aprender que facer (como asociar situacións a accións) para maximizar un sinal numérico de recompensa** (*reward*), sendo as dúas características máis importantes e distintivas desta definición a **busca por proba e erro** (*trial-and-error search*) e a **recompensa diferida** (*delayed reward*).

### Aprendizaxe por interacción

O axente (*agent*) aprende interactuando coa contorna ao **tomar accións** cuxo valor só pode avaliar **pasado un tempo**, xa que estas teñen consecuencias a medio e longo prazo. Durante este proceso, o axente pode observar (quizais **parcialmente**) a contorna e o seu propio estado, ademais de avaliar cando se acada un obxectivo (*goal*). Isto implica unha **toma de decisións secuencial** na que selecciona accións para maximizar a recompensa futura total. Deste xeito, despois dun conxunto de execucións de proba, debería aprender —mediante **explotación** ou **exploración**— a mellor **política** (*policy*), entendida como o valor dos distintos estados do problema ou dos pares estado/acción, para finalmente ser quen de escoller a secuencia de accións máis axeitada que lle permita acadar o obxectivo desde **calquera punto de partida**.

<figure>
  <img src="img/ciclo-axente.svg" alt="Ciclo de interacción axente–contorna" width="660" height="310" loading="lazy">
  <figcaption>Ciclo de interacción axente–contorna</figcaption>
</figure>

En cada paso $$t$$:

-   **O axente**: recibe a observación $$o_t$$, executa a acción $$a_t$$ e recibe a recompensa $$r_t$$.

-   **A contorna**: recibe a acción $$a_t$$, emite a observación $$o_{t+1}$$ e emite a recompensa $$r_{t+1}$$.

### Contorna totalmente observable

O axente ve todo o estado da contorna: a observación coincide co estado do axente ($$s_t^a$$) e co estado da contorna ($$s_t^e$$):

$$
\text{observación} = s_t^a = s_t^e = \text{estado}
$$

### Contorna parcialmente observable

O axente só ve unha parte do estado da contorna:

$$
\text{observación} = s_t^a \neq s_t^e = \text{estado}
$$

### Contorna determinista

Dado o mesmo estado e a mesma acción, o resultado é sempre o mesmo:

$$
\text{se } s_t = s'_t \text{ e } a = a', \text{ entón } s_{t+1} = s'_{t+1}
$$

### Contorna non determinista

A mesma acción, realizada no mesmo estado, **non sempre ten o mesmo resultado**.

### Proceso de decisión de Markov (MDP)

No instante $$t$$, o axente ten un **estado** ($$s_t$$), escolle unha **acción** ($$a_t$$) e obtén unha **recompensa** ($$r_t$$), que pode ser positiva, negativa ou nula. A secuencia de interacción é:

$$
s_0 \xrightarrow[r_0]{a_0} s_1 \xrightarrow[r_1]{a_1} s_2 \xrightarrow[r_2]{a_2} \cdots
$$

Ademais, a **transición depende só do estado e da acción actuais** (propiedade de Markov):

$$
P(s_{t+1} \mid s_0,a_0,\dots,s_t,a_t) = P(s_{t+1} \mid s_t,a_t)
$$

### Tarefa de aprendizaxe

**Executar accións na contorna e observar os resultados.** O obxectivo é aprender unha política de acción $$\pi: S \rightarrow A$$ que maximice a recompensa futura (acumulada), esperada e descontada, onde $$0 \leq \gamma < 1$$ é o **factor de desconto** das recompensas futuras (as recompensas presentes son máis importantes ca as futuras — decaemento exponencial):

$$
E[r_0 + \gamma r_1 + \gamma^2 r_2 + \cdots]
$$

**Valor dunha política** $$\pi$$ no estado $$s$$:

$$
V^{\pi}(s) = E[r_0 + \gamma r_1 + \gamma^2 r_2 + \cdots]
$$

A **política** ($$\pi$$) é unha aplicación de estados en accións (a mellor acción nos casos deterministas ou a probabilidade de escoller cada acción nos casos estocásticos). A tarefa é aprender a **política óptima**:

$$
\pi^{*} \equiv \arg\max_{\pi} V^{\pi}(s)
$$

O exemplo que acompaña esta parte do tema é un labirinto onde un rato debe chegar ao queixo ([figura do labirinto](#fig-labirinto)); en cada casa pode moverse en catro direccións (arriba, abaixo, esquerda e dereita), e a política indica cal escoller.

### Métodos de gradiente de política (*Policy-Gradient / Ascent*)

Versión simple:

$$
\theta = \theta + \alpha\, G_t\, \nabla_\theta \log \pi_\theta(a_t|s_t)
$$

Cada actualización procesa un **episodio completo**. Onde:

-   $$G_t$$: recompensa **desde o instante $$t$$ ata o final do episodio**.

-   $$\theta$$: estimación actual dos mellores parámetros da política.

-   $$\alpha$$: taxa de aprendizaxe (*learning rate*).

-   $$\pi_\theta(a_t\mid s_t)$$: probabilidade de tomar a acción $$a$$ no estado $$s$$.

-   $$\nabla_\theta$$: gradiente dos parámetros da política.

**Funcionamento**:

-   A saída da política (en último termo unha matriz de valores indexada por $$s,a$$ ou unha función equivalente) convértese nunha **distribución de probabilidade**.

-   O axente **toma mostras** desta distribución para escoller unha acción.

-   O método axusta os parámetros da política para que o valor da política sexa maior nas accións con maiores recompensas.

-   As accións que levan a maiores recompensas teñen **máis probabilidade** de seren escollidas.

Os **problemas** que presenta son os mínimos locais, lentitude e alta varianza.

Na [figura do labirinto](#fig-labirinto) o camiño marcado é un episodio completo: cada casa mostra un valor negativo que mellora ao achegarse ao queixo (de $$-7$$ a $$-1$$), e é a ese tipo de recompensa acumulada ata o final ($$G_t$$) á que se refire o método.

<figure id="fig-labirinto">
  <img src="img/aprendizaxe-reforzo-2.png" alt="Labirinto do rato e o queixo: camiño marcado e valores de cada casa (-7 a -1)" width="514" height="352" loading="lazy">
  <figcaption>Labirinto do rato e o queixo: camiño marcado e valores de cada casa
(\(-7\) a <span
class="math inline">\(-1\)</span>)</figcaption>
</figure>

### Valores de estado e modelo do sistema

**Ecuación de optimalidade de Bellman**:

$$
V^{*}(s) = \max_a \left( r_s^a + \gamma \sum_{s'} P(s,a,s')\, V^{*}(s') \right)
$$

Pode aplicarse **en canto se coñece $$s'$$** (actualizacións máis frecuentes, converxencia máis rápida). Onde:

-   $$r_s^a$$: recompensa de escoller a acción $$a$$ no estado $$s$$.

-   $$V^{*}(s')$$: estimación actual do valor óptimo do estado $$s'$$.

-   $$s'$$: estado que segue a $$s$$ despois de tomar a acción $$a$$.

-   $$P(s,a,s')$$: probabilidade de pasar do estado $$s$$ a $$s'$$ despois de tomar a acción $$a$$.

Na [figura do labirinto](#fig-labirinto), o valor dunha casa actualízase a partir do valor da casa á que leva a acción escollida.

### Estimación iterativa de valores

$$V(s)$$ pode actualizarse despois de cada paso, con $$0 < \alpha_t < 1$$:

$$
V(s) = (1-\alpha_t)\,V(s) + \alpha_t\left(r + \gamma V(s')\right)
$$

…pero **só se pode decidir a mellor acción se se coñece o modelo** $$P(s,a,s')$$ (ou se estima):

$$
a^{*} = \arg\max_a \left( r_s^a + \gamma \sum_{s'} P(s,a,s')\, V^{*}(s') \right)
$$

Por exemplo, nun labirinto non determinista a mesma acción podería levar á casa desexada cun 90 % de probabilidade e a outra distinta cun 10 %.

### Actor-Critic

Combina un avaliador da mellor política (gradiente de política, o **Actor**) e un avaliador baseado en valores (estimador de valor, o **Critic**): a avaliación da política (actor) está relacionada cos valores de estado (critic), que á súa vez están relacionados coa recompensa.

**Actor**: aprende a seleccionar a mellor política / acción e actúa:

$$
\pi^{*}(s) = \arg\max_a Q(s,a)
$$

**Critic**: avalía o resultado e actualiza os valores de estado:

$$
V(s) = \max_a \left( r_s^a + \gamma \sum_{s'} P(s,a,s')\, V^{*}(s') \right)
$$

Cos mesmos significados que na ecuación de Bellman: $$r_s^a$$ (recompensa de escoller $$a$$ en $$s$$), $$V^{*}(s')$$ (estimación actual do valor óptimo), $$s'$$ (estado seguinte) e $$P(s,a,s')$$ (probabilidade de transición).

## Q-Learning (Watkins, 1989)

Estima a **calidade de cada acción** para un estado dado (como un *Critic* que considera cada acción tomada por separado). Para iso, comeza con estimacións aleatorias de $$Q(s,a)$$ ou poñendo todos os $$Q(s,a)$$ a cero, tendo en conta que **non é necesario ningún modelo do mundo**. A actualización (con $$0 < \alpha_t < 1$$) realízase do seguinte xeito:

$$
Q(s,a) = (1-\alpha_t)\,Q(s,a) + \alpha_t\left( r_{s,a} + \gamma \max_{a'} Q(s',a') \right)
$$

No exemplo do labirinto, cada casa divídese en catro zonas (unha por acción), onde se almacena o valor $$Q(s,a)$$ correspondente ([figura da casa](#fig-cela-q)).

<figure id="fig-cela-q">
  <img src="img/cela-q.svg" alt="Unha casa do labirinto cos seus catro valores Q(s,a), un por acción" width="320" height="320" loading="lazy">
  <figcaption>Unha casa do labirinto cos seus catro valores <span
class="math inline">\(Q(s,a)\)</span>, un por acción</figcaption>
</figure>

**Funcionamento**:

-   Comézase asignando a todos os valores estado-acción estimacións iniciais (ou cero).

-   Explórase o espazo estado-acción: despois de probar unha acción nun estado, avalíase o estado ao que levou. Se o resultado é:

    -   **Indesexable**: redúcese $$Q(s,a)$$.

    -   **Desexable**: auméntase $$Q(s,a)$$.

-   A actualización de $$Q$$ faise para o par estado-acción **anterior**: só se pode actualizar $$Q$$ despois de ver o que ocorre a continuación.

-   Normalmente é necesario algún método de aceleración.

## Elección de acción: exploración vs. explotación

Na toma de decisións distínguese entre a **exploración** (*explore*), que consiste en escoller unha acción de resultado descoñecido, e a **explotación** (*exploit*), que consiste en escoller a mellor acción coñecida. Entre as abordaxes habituais atópase a **exploración de Boltzmann** (baseada no *Simulated Annealing*), onde cunha temperatura alta (fase inicial) se toman accións aleatorias e cunha temperatura baixa (fase final) se escolle a mellor acción. Outra estratexia habitual é **$$\varepsilon$$-greedy**, na que se escolle unha acción aleatoria con probabilidade $$\varepsilon$$ e a mellor acción coñecida con probabilidade $$1-\varepsilon$$, reducindo o valor de $$\varepsilon$$ ao longo do adestramento.

## Temas avanzados

### Redes neuronais como estimadores de Q

Entre os principais **retos da aprendizaxe por reforzo** atópanse a necesidade de realizar enxeñaría manual de características (*features*) ou usar táboas de consulta (*lookup tables*), o manexo de entradas de alta dimensión (como imaxes ou datos en bruto de sensores) e a limitación a espazos de estados e accións pequenos e discretos. Porén, as redes neuronais profundas, ou calquera outro modelo de regresión, poden adestrarse para estimar $$Q$$ usando o valor desexado:

$$
Q(s,a) = r_{s,a} + \gamma \max_{a'} Q(s',a')
$$

A rede recibe o estado $$s$$ (observación) e ten como saídas $$Q(s,a_1)$$, $$Q(s,a_2)$$, $$Q(s,a_3)$$, é dicir, $$Q(s,a;\theta)$$. O axente escolle a acción $$a$$ e a contorna devolve a recompensa $$r$$ e o estado $$s'$$. O obxectivo de adestramento (*training target*) é $$r + \gamma \cdot \max Q(s',a')$$ ([figura da rede](#fig-dqn)).

<figure id="fig-dqn">
  <img src="img/aprendizaxe-reforzo-4.png" alt="Rede neuronal Q(s,a;) co bucle contorna–axente" width="696" height="497" loading="lazy">
  <figcaption>Rede neuronal \(Q(s,a;\theta)\) co
bucle contorna–axente</figcaption>
</figure>

Un exemplo destacado desta aproximación é a **Deep Q-Network (DQN)**, que aprendeu a xogar a xogos de ATARI a nivel humano a partir de imaxes.

### RL para adestrar LLMs

No adestramento de modelos de linguaxe existen dúas aproximacións principais. Por unha banda, o **Reinforcement Learning from Human Feedback (RLHF)** (Ouyang et al., 2022) baséase en respostas ordenadas por expertos, onde a avaliación humana (*thumbs up/down*) actúa como recompensa. Por outra banda, o **Reinforcement Learning with Verifiable Rewards (RLVR)** (Lambert, 2024, Guo, 2025, Yang, 2025) amplía o ciclo estándar de RL con sinais de recompensa obxectivos e automaticamente verificables, como comprobacións programáticas ou probas de corrección sobre a saída do modelo.

#### Proximal Policy Optimization (PPO, OpenAI / Schulman, 2017)

A súa idea central consiste en «dar un paso cara a unha maior recompensa, pero non tan grande que caias por un precipicio». Trátase dun algoritmo de gradiente de política deseñado para simplificar a *Trust Region Policy Optimization* (TRPO) que incorpora varias melloras: é máis rápido de calcular ao evitar inversións de matrices, emprega un método sinxelo de obxectivo recortado (*clipped objective*) para evitar a diverxencia da política, utiliza unha taxa de aprendizaxe dinámica, realiza unha comprobación de mellora antes de actualizar e usa a *Generalized Advantage Estimation* (GAE) para combinar estimacións de horizonte curto e longo.

#### Group Relative Policy Optimization (GRPO, DeepSeek, 2024)

Funciona como un «PPO sen o critic», avaliando o estado en relación cos resultados doutras accións posibles en lugar de empregar un avaliador «completo» para todos os estados posibles.

#### Direct Preference Optimization (DPO, Rafailov et al., 2023)

Substitúe o módulo completo de RLHF achegando unha menor complexidade, unha maior estabilidade ao ter menos parámetros críticos e un menor custo computacional, aínda que ofrece menos flexibilidade no adestramento e traballa de xeito *offline*, o que pode supor unha desvantaxe nalgúns casos.

### RL na *pipeline* de adestramento dos LLMs

Aínda que existe investigación sobre o uso de RL en varias etapas, emprégase sobre todo no *post-training* mediante **RLHF**, baseado en RL a partir de feedback humano con PPO, e mediante **RLVR**, baseado en RL con recompensas verificables con PPO ou GRPO.

<div class="table-scroll" markdown="1">

| Datos                                       | Etapa de adestramento                             | Modelo resultante                                  |
|:--------------------------------------------|:--------------------------------------------------|:---------------------------------------------------|
| *Web-scale text* (libros, código, web)      | *Pre-training*: predición do seguinte *token*     | *Base model*: coñecemento amplo                    |
| *Human demos* (pares P&R seleccionados)     | *Supervised fine-tuning*: imitar boas respostas   | *SFT model*: segue *prompts*                       |
| ***Preference data* (respostas ordenadas)** | **RLHF / DPO: optimizar para as preferencias**    | ***Aligned model*: útil e seguro**                 |
| *Held-out tests* (*prompts* adversarios)    | *Evaluation and safety*: *red-team* e *benchmark* | *Release candidate*: supera o listón de seguridade |
| *Live traffic* (feedback de usuarios)       | *Deployment*: servir, monitorizar, actualizar     | *Deployed model*: dando servizo a usuarios         |

</div>

A monitorización e o feedback informan o seguinte ciclo de adestramento, destacando especialmente a etapa de RLHF / DPO.

##### O ciclo completo.

O proceso comeza coa **recollida e curación de datos**, que consiste en reunir, limpar e organizar datos diversos e de alta calidade procedentes de sitios web, libros, artigos e código, aplicándolles deduplicación, filtrado e comprobacións de calidade para obter un conxunto de datos limpo e curado que logo pasa por un proceso de balanceo e mostraxe. A continuación realízase o **pre-adestramento con corpus de texto masivos** co fin de aprender patróns xerais da linguaxe e coñecemento do mundo mediante aprendizaxe autosupervisada (predición do seguinte *token*), o que dá lugar a un modelo fundacional (LLM pre-adestrado) con capacidades emerxentes e xeneralización. Na seguinte fase, o **axuste fino supervisado (SFT)** adapta o modelo para seguir instrucións e aliñarse cos comportamentos desexados empregando datos de instrucións de alta calidade mediante *teacher forcing*, producindo un modelo SFT cun mellor seguimento de instrucións. Posteriormente, na etapa de **RLHF e avaliación**, alíñase aínda máis o modelo coas preferencias humanas e asegúrase a súa seguridade e utilidade: a partir do feedback humano (comparacións e valoracións) adéstrase un modelo de recompensa e optimízase por RL (PPO) antes de realizar unha avaliación de seguridade, utilidade e veracidade que entrega un modelo aliñado, seguro e útil, existindo un bucle de volta desde a avaliación ata o feedback humano. Finalmente, o ciclo péchase co **despregamento, monitorización e mellora continua** na nube, API ou *edge* para ofrecer valor aos usuarios, combinando a monitorización e observabilidade (rendemento, latencia e custo) coa monitorización de seguridade e detección de anomalías nun bucle de feedback e recollida de datos que permite o readestramento e as actualizacións constantes.

### RL para usar LLMs

A RL pode axustar os modelos para mellorar capacidades cognitivas como o **razoamento en cadea de pensamento** (*chain-of-thought*, Wei et al., 2022b), o **uso de ferramentas** (*tool usage*, Li et al., 2025e) e a **autorreflexión** na escala en tempo de proba (*test-time scaling*, OpenAI, 2024, Guo et al., 2025, Li et al., 2026), seguindo o mesmo ciclo de observación, acción e recompensa co propio LLM como axente.

### Onde se usa RL no «*harness*»

O *harness* é o sistema que rodea o modelo e está composto por diversas pezas interconectadas. Por unha banda, **Memory**, **Retrieval** e **Guardrails** alimentan a **Prompt construction**. Por outra, o **Orchestration loop** recibe a nova petición do usuario (*User*) e contén o fluxo de *Context management* cara ao **Model** e o posterior *Output parsing*, interactuando ademais con **Tools** e **Subagents**. O bucle realiméntase mediante **Verification and safety**, **State management** e **Error handling**, ata xerar a **Final response to user**. Na [figura do harness](#fig-harness), as iconas de robot (axentes de RL) sitúanse ao carón das ferramentas e subaxentes, así como do bucle de verificación e xestión de erros.

<figure id="fig-harness">
  <img src="img/aprendizaxe-reforzo-5.png" alt="Diagrama do harness co modelo e os puntos onde se usa RL" width="1233" height="714" loading="lazy">
  <figcaption>Diagrama do <em>harness</em> co modelo e os puntos onde se usa RL</figcaption>
</figure>

### Problemas da RL para adestrar LLMs

O uso de RL no adestramento de LLMs presenta diversos desafíos, como a **mala especificación da recompensa** (*reward misspecification*), que ocorre cando a recompensa non captura o obxectivo real, e a **inestabilidade do adestramento**, dado que algúns algoritmos son moi sensibles á elección de hiperparámetros e á calidade dos datos. A isto súmanse os **colos de botella do feedback humano**, xa que o RLHF depende de datos de preferencias de anotadores humanos cualificados (un proceso caro, lento e difícil de escalar), as **brechas nos *benchmarks***, onde mellorar nos tests non sempre demostra utilidade no mundo real, e os **compromisos de aliñamento** (*alignment tradeoffs*), nos que optimizar un modelo para un obxectivo pode debilitar outro.

### RL xerárquica (HRL)

As tarefas complexas resultan difíciles de aprender porque presentan horizontes longos con recompensas escasas, o que provoca unha aprendizaxe lenta, así como espazos de estados e accións grandes que dan lugar á maldición da dimensionalidade. A **solución** consiste en descompoñer as tarefas complexas en subtarefas xerárquicas detectando automaticamente os subobxectivos (*sub-goals*) e illando a solución dun subobxectivo para exportala a casos similares. Un bo **exemplo é a navegación dun robot**, onde o **nivel alto** secuencia metas como «Ir á cociña», «Coller café» e «Volver á mesa», mentres que o **nivel baixo** executa accións concretas como avanzar, xirar á esquerda, evitar obstáculos ou agarrar a cunca.

#### Vantaxes da HRL

A definición de subobxectivos permite mellorar a exploración, facilitar a distribución das recompensas, facer a solución máis fácil de interpretar, estruturar as solucións de xeito modular e combinar módulos pre-adestrados en novas tarefas.

#### Formalismos

Dentro da HRL existen diversos formalismos, como as opcións (*options*), as habilidades (*skills*), as abstraccións temporais, as políticas condicionadas a obxectivos, a RL feudal e a transferencia de coñecemento. As **opcións** baséanse nos procesos de decisión semi-Markov (SMDP), nos que os estados poden formar parte de subproblemas («opcións» ou «habilidades») cuxa entrada e saída está regulada por unha función de probabilidade. Pola súa banda, na **RL condicionada a obxectivos** (*goal-conditioned RL*), algúns estados defínense como subobxectivos e contan con políticas específicas para chegar a eles, sendo posible asocialos a «opcións» con condicións de entrada e saída ligadas aos estados. Finalmente, na **RL feudal**, os modelos dos niveis superiores establecen obxectivos para os niveis inferiores, aínda que cómpre destacar que o modelo formal **non define como se crean as opcións**.

#### Algoritmos de HRL

A táboa de Klissarov et al. (2025) mostra o foco das distintas metodoloxías en catro beneficios clave (*Credit Assignment*, *Exploration*, *Transferability* e *Interpretability*), onde $$\bullet$$ indica foco e $$\bullet\bullet$$ foco maior.

<div class="table-scroll" markdown="1">

| Método (ref.)                                 |       Credit       |      Explor.       |      Transf.       |   Interp.   |
|:----------------------------------------------|:------------------:|:------------------:|:------------------:|:-----------:|
| ***Discovery from Online Experience***        |                    |                    |                    |             |
| Bottleneck Principle (4.1)                    |    $$\bullet$$     |    $$\bullet$$     |    $$\bullet$$     | $$\bullet$$ |
| Spectral Methods (4.2)                        |    $$\bullet$$     | $$\bullet\bullet$$ |    $$\bullet$$     |             |
| Skill Chaining (4.3)                          | $$\bullet\bullet$$ | $$\bullet\bullet$$ |    $$\bullet$$     | $$\bullet$$ |
| Empowerment Maximization (4.4)                |    $$\bullet$$     | $$\bullet\bullet$$ |    $$\bullet$$     |             |
| Via Environmental Reward (4.5)                | $$\bullet\bullet$$ |                    |    $$\bullet$$     | $$\bullet$$ |
| Directly Optimizing the Benefits of HRL (4.6) |    $$\bullet$$     |    $$\bullet$$     |                    |             |
| Meta-Learning (4.7)                           |                    |    $$\bullet$$     | $$\bullet\bullet$$ |             |
| Curriculum Learning (4.8)                     |                    | $$\bullet\bullet$$ |    $$\bullet$$     |             |
| Intrinsic Motivation (4.9)                    |                    | $$\bullet\bullet$$ |    $$\bullet$$     |             |
| ***Discovery through Offline Datasets***      |                    |                    |                    |             |
| Variational Inference (5.1)                   | $$\bullet\bullet$$ |    $$\bullet$$     |    $$\bullet$$     |             |
| Hindsight Sub-goal Relabelling (5.2)          | $$\bullet\bullet$$ |                    |                    | $$\bullet$$ |
| ***Discovery with Foundation Models***        |                    |                    |                    |             |
| Embedding Similarity (6.1)                    |                    | $$\bullet\bullet$$ |    $$\bullet$$     | $$\bullet$$ |
| Providing Feedback (6.2)                      |    $$\bullet$$     | $$\bullet\bullet$$ |    $$\bullet$$     | $$\bullet$$ |
| Reward as Code (6.3)                          |                    |                    | $$\bullet\bullet$$ | $$\bullet$$ |
| Directly Modeling the Policy (6.4)            |                    |    $$\bullet$$     | $$\bullet\bullet$$ | $$\bullet$$ |

</div>

#### *Bottleneck* atopado por «centralidade»

A **centralidade** (*betweenness centrality*) defínese como a probabilidade de que un estado estea no camiño máis curto entre outros dous estados (Klissarov et al., 2025). Na [figura das catro salas](#fig-fourrooms) (*Four Rooms*, catro salas), os estados con maior centralidade (con valores arredor de 0,25) corresponden ás portas entre salas, que actúan como *bottlenecks* e, polo tanto, como candidatos naturais a subobxectivos.

<figure id="fig-fourrooms">
  <img src="img/aprendizaxe-reforzo-6.png" alt="Four Rooms – Betweenness Centrality (Klissarov et al., 2025)" width="605" height="569" loading="lazy">
  <figcaption>Four Rooms – Betweenness Centrality (Klissarov et al., 2025)</figcaption>
</figure>

## Ideas principais

En síntese, a **aprendizaxe por reforzo** aborda como aprender a «sobrevivir» nunha contorna, empregando algoritmos como o **Q-learning** para aprender a mellor secuencia de accións a partir da experiencia. Para facelo viable, pártese de supostos simplificadores nos que o estado do mundo só depende do último estado e acción (**suposto de Markov**) e o problema se formula como un **proceso de decisión de Markov (MDP)**. Finalmente, para abordar problemas máis complexos recórrese á **HRL**, aínda que aprender subobxectivos segue sen estar resolto de forma axeitada.

## Aplicacións

As aplicacións prácticas abranguen eidos moi diversos, como o voo autónomo de helicópteros, a locomoción de robots con patas, o encamiñamento en redes de telefonía móbil, a selección de estratexias de márketing ou o control de fábricas.

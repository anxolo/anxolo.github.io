---
layout: new_apuntamentos
title: "Introdución á Aprendizaxe Automática"
subject: "Aprendizaxe Automática I"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/introducion.pdf"
---

<figure>
  <img src="img/introducion-1.png" alt="Intersección da IA e o Machine Learning con outras áreas" width="727" height="384" loading="lazy">
  <figcaption>Intersección da IA e o Machine Learning con outras áreas</figcaption>
</figure>

A Intelixencia Artificial é unha disciplina que conecta con moitas áreas doutras ciencias, disciplinas ou teorías: desde o Machine Learning (que inclúe o Deep Learning), o Procesamento da Linguaxe Natural (onde hoxe destacan os LLMs), a minaría de datos ou as solucións e algoritmos bioinspirados ata outras como o procesamento de sinais, a teoría de grafos ou a estatística.

En concreto, o **Machine Learning** é o estudo de algoritmos computacionais que melloran automaticamente mediante a experiencia e teñen como obxectivo procesar datos, realizar predicións ou axudar na toma de decisións. É unha rama da IA baseada en matemáticas (lóxica e estatística), bioloxía e enxeñaría. Moito do que actualmente chamamos IA, foi chamado Machine Learning en décadas pasadas.

## Historia da IA

Para entender a **IA** actual temos que retomar un pouco o seu **pasado**. Desde antecedentes como o artigo “As We May Think”, publicado en The Atlantic por Vannevar Bush en 1945, destacan traballos pioneiros como os de Alan Turing en 1950 sobre maquinaria computacional e intelixencia, así como os primeiros desenvolvementos de xogadores automáticos para xadrez e damas na década de 1950 por parte de Arthur Samuel e outros. En 1951 desenvólvese a SNARC, unha das primeiras redes neuronais artificiais, empregando tubos de baleiro, e en 1956 créase “Logic Theorist”, o primeiro programa de IA, no marco do proxecto de investigación de verán de Dartmouth impulsado por John McCarthy.

Nunha segunda fase temos fitos como o Perceptrón de Frank Rosenblatt en 1957 e o desenvolvemento de DENDRAL en 1965 por Edward Feigenbaum, cualificado como o primeiro Sistema Experto. O Procesamento da Linguaxe Natural tamén ten aquí os seus inicios con ELIZA, creado por Joseph Weizenbaum en 1966 para o estudo da comunicación entre o ser humano e a máquina. Ademais, consolídanse bases do Machine Learning moderno con fitos como a introdución do Q-learning, un dos algoritmos centrais do Reinforcement Learning, por Christopher Watkins en 1989 e traballos sobre o Perceptron multicapa.

Máis recentemente chegan fitos nos que a IA supera os humanos, como a vitoria de Deep Blue de IBM sobre o campión de xadrez Garry Kasparov en 1997, o triunfo de IBM Watson no Jeopardy! en 2011, e a vitoria de AlphaGo (de DeepMind) sobre o mestre de Go en 2016. Finalmente chegamos aos nosos días coa aparición de ChatGPT de OpenAI no ano 2022.

## Historia do Machine Learning

Se nos centramos no **Machine Learning**, a cronoloxía comeza na década de 1960 co conexionismo e as primeiras redes neuronais, como o Perceptron de Frank Rosenblatt. Con todo, este progreso inicial sufriu un importante freo en 1969, cando a publicación do libro "Perceptrons" de Marvin Minsky paralizou a investigación en redes neuronais durante toda unha década.

Nos 80 produciuse unha segunda onda de interese centrada nas árbores de decisión e nas redes neuronais, con contribucións como as de Rumelhart co MLP. Esta evolución continuou de xeito constante na década dos 90 coa introdución de axentes, o desenvolvemento do Reinforcement Learning, as máquinas de vectores de soporte e outros sistemas clasificadores. Posteriormente, a chegada dos anos 2000 trouxo consigo un novo enfoque centrado na minería de datos, os sistemas de recomendación e a detección de anomalías. Finalmente, a época actual do Machine Learning sitúase baixo o dominio do Big Data, o Deep Learning e os Grandes Modelos de Linguaxe (LLMs).

Como culminación a toda esta evolución, a investigación teórica foise transformando en aplicacións prácticas, destacando tres áreas: os coches autónomos, os xogos e o Procesamento da Linguaxe Natural (NLP). Na condución autónoma, os primeiros experimentos sen asistencia da década dos 90 e os grandes avances do vehículo Stanley no 2005 abriron paso á chegada do primeiro servizo comercial de coches sen condutor da man de Waymo no ano 2020. Á súa vez, os xogos funcionaron como o campo de probas perfecto; tras resolver o xogo das damas en 2007, a IA logrou derrotar os humanos en contornas cada vez máis complexas, acadando fitos históricos no Jeopardy! (2011), no xogo do Go (2016) e chegando ata o nivel de Gran Mestre no videoxogo StarCraft II con AlphaStar no 2019.

## Historia do Procesamento da Linguaxe Natural

No Procesamento da Linguaxe Natural, pasouse da simple síntese de voz nos anos 80 ata a súa integración total na nosa rutina diaria. O desenvolvemento dos modelos neuronais de linguaxe (desde 2003) e os mecanismos de atención (2014) permitiron un gran salto en ferramentas masivas como Google Translate (2006) e nos asistentes de voz Siri (2011) e Alexa (2014). Estes fitos sentaron a base tecnolóxica estrutural, con modelos fundamentais como BERT ou T5, para a actual revolución dos Grandes Modelos de Linguaxe.

## Tipos de problemas no Machine Learning

Para aterrar toda esta evolución teórica, é importante entender que tipos de problemas resolve o **Machine Learning** na práctica e como se clasifican as súas solucións, partindo da coñecida premisa de George Box: "todos os modelos están equivocados, pero algúns son útiles". Na nosa rutina, o ML aborda cuestións moi diversas: desde predicir se un cliente pagará un préstamo ou facer unha triaxe, ata planificar a ruta máis curta entre cidades. Para dar resposta a estes retos, as solucións organízanse fundamentalmente en catro grandes aproximacións:

-   **Aprendizaxe Supervisada (Supervised Learning):** Utilízase para clasificar datos ou predicir comportamentos baseándose en exemplos previos.

-   **Aprendizaxe Non Supervisada (Unsupervised Learning):** Emprégase para agrupar instancias e descubrir similitudes ocultas entre os datos.

-   **Aprendizaxe por Reforzo (Reinforcement Learning):** Céntrase en planificar a mellor acción ou secuencia de accións para acadar un obxectivo concreto.

-   **Algoritmos de Busca:** Deseñados para atopar a mellor solución posible dentro dun grupo xeralmente moi amplo de opcións.

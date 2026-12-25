---
layout: new_apuntamentos
title: "Axentes, LLMs e inferencia"
subject: "Sistemas baseados en axentes"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/agentes-llms-inferencia.pdf"
---

## Axentes baseados en regras

Os axentes baseados en regras son axentes que, como o seu nome indica, se limitan a actuar baseándose nunha serie de feitos declarados anteriormente. Este foi o significado da IA durante moitos anos: a intelixencia que amosaban os axentes era a intelixencia dunha persoa transferida a unha máquina. Isto é moi útil, pero non deixa de ser limitante, xa que a máquina non ten capacidade de aprender desa información ou "razoar" máis alá do programado, tendo que introducir exactamente os termos que están gardados no sistema para obter unha resposta.

Para ter un sistema baseado en regras funcional, habería que anticiparse a todos os casos posibles e, aínda así, debido á súa fraxilidade ou á falta de xeneralización, moitas veces non se obterían respostas. No caso de ELIZA, un dos primeiros axentes deste tipo, o que facía era identificar palabras clave, asocialas a un patrón, cambiar os pronomes (por exemplo, "eu" por "ti") e encher un modelo de resposta predefinido. En caso de non atopar ningún patrón, devolvía unha resposta xenérica.

## Axentes e agent harness (marco)

Un axente é calquera cousa que percibe o seu contorno a través de sensores e actúa sobre el mediante actuadores. Un axente pode ter máis ou menos autonomía: pode ser desde un simple script sen autonomía ata un LLM que actúa sen supervisión humana. Non obstante, debemos ter en conta que, aínda que faga o axente máis avanzado, unha gran autonomía pode conlevar numerosos riscos.

Para construír un axente intelixente utilízase un marco de traballo ou "agent harness" que estrutura o fluxo de datos desde a entrada e o preprocesamento ata a xeración da resposta e a saída. Tradicionalmente, o núcleo decisional deste sistema baseábase en táboas de regras ríxidas (tipo if-else). Porén, a evolución actual substitúe esta lógica estática por un modelo de linguaxe grande (LLM), dotando ao axente dunha verdadeira capacidade de razoamento e flexibilidade para xestionar contornos complexos. Un dos máis coñecidos é LangChain.

## LLMs

Un LLM é un motor de completado de texto adestrado para predicir o seguinte **token** e, posteriormente, modelado para comportarse coma un asistente. Un token é a unidade básica de medida dun LLM. A cantidade de tokens procesados depende do idioma e da lonxitude do texto. Por exemplo, os textos en inglés adoitan ser máis eficientes en tokens en comparación con outros idiomas debido aos datos de adestramento, repercutindo directamente no custo, a latencia e a xestión do contexto.

Cando un LLM procesa unha entrada, non produce unha resposta pechada, senón unha distribución de probabilidade sobre cal debe ser o seguinte token. O modelo propón as opcións candidatas asociadas a probabilidades matemáticas e logo un mecanismo de selección ou sampler elixe un deles. Por exemplo, se poñemos "The capital of Portugal is \_\_", sairán opcións como *Lisbon*, *Lisboa* ou *the* (por exemplo, *the most beautiful city of the country*). Se escollemos sempre a opción máis probable, neste caso será *Lisbon*.

Este proceso de xeración baséase na autoregresión, o que significa que cada saída xerada pasa a formar parte da seguinte entrada do modelo. O sistema avanza paso a paso de forma secuencial: se se xeran cincocentos tokens, realízanse cincocentos pases cara adiante de maneira encadeada, o que implica que un erro temperán nun token se propagará e condicionará todo o resultado posterior.

Desde un enfoque práctico, non é necesario coñecer en detalle a física ou as matemáticas subxacentes para construír un bo axente. No interior da caixa negra, o funcionamento estrutural baséase en transformar os tokens en representacións vectoriais ou embeddings, procesalos a través de múltiples capas de atención onde cada token avalía a súa relevancia respecto aos demais, e finalmente proxectalos nunha distribución de probabilidade de saída.

Para acadar que un modelo de linguaxe cumpra instrucións e funcione como un asistente, este pasa por varias etapas de adestramento. Primeiro realízase o preadestramento, para predicir o seguinte token nun enorme corpus e achegar coñecemento e gramática, despois o axuste de instrucións con pares de instrución e resposta, e finalmente o adestramento de preferencias mediante o uso de retroalimentación humana para optimizar o ton e a utilidade.

Con todo, os modelos non teñen memoria propia e cada interacción ou quenda de conversa require reenviar toda a historia anterior, o que fai que os custos crezan e que cando se excede a xanela de contexto se perda a parte inicial da conversa. Ademais, os modelos non dispoñen dun token específico para indicar que non saben algo, senón que están optimizados para xerar respostas plausibles e non necesariamente verdadeiras, o que provoca que ante información descoñecida non se deteña a xeración e se dean alucinacións como consecuencia directa de traballar con distribucións probabilísticas.

## Inferencia

Durante o proceso de inferencia realízase unha secuencia que abrangue desde a organización das mensaxes e a tokenización ata a obtención de probabilidades e a selección do seguinte token nun bucle continuo. Este proceso está fortemente influenciado por parámetros de configuración como a temperatura, que regula a aleatoriedade e a diversidade das respostas xeradas.

### Parámetros

Os nomes e os valores por defecto da táboa corresponden aos de Ollama e poden variar segundo a versión e o modelo.

<div class="table-scroll" markdown="1">

| Parámetro        | Rango               | Defecto | Función                                                                                                                          | Cando modificalo                                                                                         |
|:-----------------|:--------------------|:--------|:---------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------|
| `temperature`    | 0–2                 | 0.8     | Modifica a distribución de probabilidades. Valores baixos favorecen respostas máis deterministas; valores altos, máis variedade. | Reducilo para obter consistencia; aumentalo para favorecer a diversidade.                                |
| `top_k`          | 1–N                 | 40      | Limita os candidatos aos $$k$$ tokens máis probables.                                                                            | Reducilo para restrinxir as opcións e obter saídas máis previsibles.                                     |
| `top_p`          | 0–1                 | 0.9     | Conserva os tokens máis probables ata alcanzar a probabilidade acumulada indicada.                                               | Reducilo para restrinxir os candidatos. En combinación con `top_k`, ambos os filtros poden actuar á vez. |
| `min_p`          | 0–1                 | 0.0     | Descarta tokens cunha probabilidade inferior á fracción indicada da probabilidade do token máis probable.                        | Aumentalo para descartar candidatos pouco probables.                                                     |
| `repeat_penalty` | 1.0–1.5             | 1.1     | Penaliza os tokens xa aparecidos. $$1.0$$ é neutro.                                                                              | Aumentalo se aparecen repeticións frecuentes; valores excesivos poden reducir a coherencia.              |
| `repeat_last_n`  | Enteiros            | 64      | Define cantos tokens anteriores se consideran para penalizar repeticións.                                                        | Axustalo se as repeticións aparecen nun contexto máis amplo.                                             |
| `num_ctx`        | Depende do modelo   | 2048    | Limita o contexto dispoñible en tokens, incluíndo entrada e xeración.                                                            | Aumentalo para procesar entradas máis longas, se hai memoria suficiente.                                 |
| `num_predict`    | Enteiros            | $$-1$$  | Limita o número de tokens xerados; tamén se pode deter a xeración por outros criterios.                                          | Reducilo para controlar a lonxitude, o custo e a latencia.                                               |
| `seed`           | Enteiros            | 0       | Define a semente aleatoria e facilita repetir experimentos.                                                                      | Fixala ao depurar ou comparar configuracións.                                                            |
| `stop`           | Secuencias de texto | Non     | Interrompe a xeración ao recoñecer unha secuencia de parada configurada.                                                         | Definilo se a saída debe rematar nun marcador concreto.                                                  |

</div>

*Parámetros que inflúen na inferencia dos modelos de linguaxe.*

### Xanela de contexto

A xanela de contexto representa o búfer interno do motor de inferencia e agrupa elementos clave como as ordes do sistema, as definicións de ferramentas, o historial da conversa e os documentos recuperados que deixan espazo para a resposta. Con todo, os contextos moi longos tenden a degradarse, de modo que os modelos poden perder información situada na parte central da xanela aínda que tecnicamente caiba no límite, o que fai fundamental recuperar e achegar exclusivamente a información precisa en lugar de encher o sistema con datos innecesarios.

## Prompts e guardrails

Os modelos reciben as mensaxes organizadas en tres roles principais:

-   O sistema: define a identidade, o alcance, as regras e o ton por parte do programador.

-   O usuario: formula a solicitude ou petición.

-   O asistente: rexistra as respostas do modelo.

Unha vez que toda esta información chega ao modelo, trátase dunha única secuencia plana de tokens.

O prompt do sistema actúa como a constitución do axente ao detallar a súa identidade, o alcance, o ton, as regras de comportamento e o contexto necesario mediante linguaxe natural. Con todo, dado que un prompt é unha directriz e non un mecanismo de control ríxido, non se debe confiar exclusivamente nel para solucionar problemas de seguridade. Para dotar o sistema de mecanismos seguros, empréganse barreiras de protección ou guardrails distribuídas en diferentes capas do axente:

-   Nas instrucións a través do prompt do sistema.

-   Na entrada mediante filtros de lonxitude ou detección de inxeccións.

-   Na saída mediante validacións de esquemas e formatos.

-   No rexistro de ferramentas restrinxindo o acceso só ás estritamente necesarias.

-   No fluxo de traballo mediante a supervisión humana para accións irreversibles.

A seguridade nestas aplicacións tamén se enfronta aos riscos recollidos no OWASP Top 10 para LLMs, que inclúen vulnerabilidades como a inxección de prompts, a divulgación de información sensible, a axencia excesiva (o outorgamento de capacidades excesivas ás ferramentas), problemas na cadea de subministración, a contaminación de datos e modelos, o consumo desmedido de recursos, a desinformación por respostas erróneas presentadas con seguridade, a exposición de contextos ocultos, debilidades nos vectores e embeddings, e unha manipulación inadecuada das saídas sen a debida validación.

---
layout: new_apuntamentos
title: "Cloud computing, bases NoSQL e blockchain"
subject: "Almacenamento de Datos en Ambientes Descentralizados (Bases de Datos NoSQL)"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/cloud-nosql-blockchain.pdf"
---

## Cloud computing

O *Cloud Computing* (computación na nube) refírese á posta a disposición de recursos informáticos de forma remota desde servidores conectados a internet (como servidores de aplicacións, almacenamento, bases de datos ou software). A infraestrutura física subxacente é xestionada polas entidades que ofrecen estes servizos, permitindo aos usuarios pagar polo seu uso sen teren que se preocupar polo mantemento físico.

### Everything as a Service (XaaS)

O modelo de prestación baseado en servizos *Everything as a Service* (XaaS) substitúe a adquisición de hardware físico ou licenzas por pagos recorrentes (subscricións ou modelos de pago por uso) aloxados na nube. Dentro deste paradigma distínguense tres niveis principais:

-   **Software as a Service (SaaS):** Subministración de aplicacións de software a través de internet mediante subscrición (p. ex., Google Workspace, Microsoft 365, Dropbox, Zoom, Salesforce).

-   **Platform as a Service (PaaS):** Contornos baseados na nube para o desenvolvemento, execución e xestión de aplicacións (p. ex., MongoDB Atlas, AWS Elastic Beanstalk, Heroku).

-   **Infrastructure as a Service (IaaS):** Recursos informáticos virtualizados como servidores, redes e almacenamento (p. ex., AWS EC2, AWS S3, Azure Virtual Machines).

### Beneficios e desvantaxes de XaaS

Como **beneficios** da implementación de XaaS temos un aforro de custos (elimina grandes gastos de capital iniciais ou CapEx e reduce o mantemento continuado), gran escalabilidade e flexibilidade, accesibilidade remota a calquera hora e desde calquera lugar con conexión a internet, e focalización do equipo interno en iniciativas estratéxicas en vez de na xestión de infraestruturas.

Non obstante, as principais **desvantaxes** son a dependencia do provedor (*vendor lock-in*), preocupacións de seguridade e privacidade debido á dependencia de terceiros, vulnerabilidade ante problemas de conectividade a internet ou tempos de inactividade, custos operativos máis elevados a longo prazo (OpEx), menor visibilidade interna, posibles custos ocultos, desafíos de integración e limitacións de personalización ou control directo sobre a infraestrutura.

## SGBD non relacionais

As bases de datos NoSQL caracterízanse por un **esquema de datos dinámico** e flexible que permite manexar datos estruturados e non estruturados, de forma desnormalizada e agregada. Baseándose no **Teorema CAP**, estes sistemas seleccionan dúas das tres propiedades (asegurando sempre a tolerancia ao particionamento fronte á consistencia ou á dispoñibilidade), renunciando ás consultas complexas (*joins*) e á consistencia instantánea.

Ademais, ofrecen un alto rendemento grazas á **escalabilidade horizontal** en múltiples servidores, aínda que como contrapartida **non soportan doadamente restricións de integridade complexas**, as cales si que son habituais en SQL. Dentro deste paradigma, cada fabricante escolle a súa estratexia; por exemplo, Cassandra prioriza a dispoñibilidade mentres que HBase prioriza a consistencia.

### Os principios BASE nas bases de datos NoSQL

Os Sistemas de Xestión de Bases de Datos (SGBD) non relacionais NoSQL respectan os principios **BASE** en substitución do modelo tradicional ACID:

-   **Basically Available (Dispoñibilidade básica):** As operacións de lectura e escrita están dispoñibles tanto como é posible (empregando todos os nós dun *cluster* de BD), mais sen ningún tipo de garantía de consistencia inmediata. A gravación pode non persistir de forma inmediata e a lectura pode non obter a escrita máis recente.

-   **Soft-state (Estado brando):** O estado do sistema continúa a evolucionar para acadar un estado final no que todos os nós ven os mesmos datos. Non hai garantías de consistencia instantánea; despois dun certo tempo, só temos certa probabilidade de coñecer o estado, xa que pode non ter converxido aínda.

-   **Eventually consistent (Consistencia eventual):** Refírese á consistencia a longo prazo. Se o sistema está a funcionar e agardamos o tempo suficiente após un conxunto de operacións, seremos quen de coñecer o estado da BD. Nun momento determinado os nós non ven necesariamente a mesma información, mais a longo prazo o sistema estabilízase e todos os nós verán exactamente os mesmos datos, relaxando a coherencia para acadar unha mellor dispoñibilidade.

### Clasificación das bases de datos non relacionais

As bases de datos non relacionais (NoSQL) clasifícanse principalmente atendendo a diferentes criterios:

-   **Segundo as propiedades CAP**: Clasificación baseada no cumprimento e priorización das propiedades de Consistencia, Dispoñibilidade e Tolerancia ao particionamento.

-   **Segundo as propiedades funcionais**: Atendendo ás características, capacidades operativas e propósitos específicos de cada sistema.

#### Bases de datos orientadas a chave-valor (*key-value*)

O modelo chave-valor constitúe a opción máis sinxela dentro das bases de datos NoSQL, onde cada rexistro se organiza mediante unha chave única que actúa como un identificador directo que apunta a un valor determinado. Este enfoque resulta altamente axeitado para lograr un acceso rápido e directo ao nó onde se aloxan os datos. Con todo, presenta a gran limitación de ser ineficiente cando se precisa realizar buscas baseadas no contido; aínda que se pode recorrer ao uso de índices para solucionar este problema, isto provoca como contrapartida que o rendemento do sistema se volva máis lento.

Nunha implementación mínima, este modelo debe fornecer polo menos as funcións básicas de operación como *value = get(key)*, *Insert(key, value)* e *Delete(key)*. Atendendo á súa arquitectura e ámbito de despregamento, os Sistemas de Xestión de Bases de Datos (SGBD) deste tipo clasifícanse en servidores do tipo *standalone* como Redis, sistemas distribuídos como Dynamo, Riak e Voldemort, e solucións optimizadas en memoria como Memcached. Exemplos: Redis, Dynamo, Voldemort...

#### Bases de datos orientadas a columnas

O modelo orientado a columnas (Column Family) concíbese como unha solución do tipo *key-value* onde o valor está composto por unha ou múltiples columnas. Estas columnas agrúpanse en familias de columnas, o que resulta semellante a un modelo relacional "invertido" onde as columnas conteñen as filas, sendo esta unha representación abstracta xa que internamente continúan a ser pares *key-value*. Esta estrutura de almacenamento destaca porque evita o desperdicio de espazo provocado polos valores nulos e polas columnas fantasma.

No que respecta á súa arquitectura, cada columna almacena o seu nome xunto co valor asociado, mentres que a agregación permite que unha supercolumna conteña varias columnas e que unha familia de columnas almacene un conxunto de columnas ou supercolumnas. Debido a este deseño, a lectura dos datos faise por columna e non por fila. Entre os Sistemas de Xestión de Bases de Datos (SGBD) máis destacados que empregan este modelo atópanse BigTable (Google), Cassandra, HBase e Hypertable. Exemplos: Cassandra, Microsoft Azure Table Storage...

#### Bases de datos orientadas a grafos

O modelo orientado a grafos emprega estruturas de grafos para conectar nós ou entidades que conteñen propiedades en formato chave-valor. Estes nós dispoñen de etiquetas (*tags*) indexables para definir o seu rol, mentres que os arcos que os unen son dirixidos e poden ser etiquetados.

Entre as súas vantaxes figuran a análise de patróns emerxentes, o cálculo do camiño máis curto, a flexibilidade de representación e a súa idoneidade para redes sociais, aínda que presentan como inconvenientes a complexidade, a ineficiencia e maiores tempos de lectura. Como principais sistemas destas bases de datos destacan Neo4j (con transaccións ACID), AllegroGraph e Virtuoso. Exemplos: Neo4j, JanusGraph, TigerGraph...

#### Bases de datos orientadas a documentos

As bases de datos orientadas a documentos baséanse nunha colección de documentos semiestruturados onde cada un deles está identificado de forma única por unha chave (*Key -&gt; document*). A diferenza dos modelos tradicionais, o esquema non ten por que estar predefinido antes de inserir os datos, o que permite que dúas instancias dun mesmo modelo de documento conten con campos diferentes e facilita enormemente a evolución do esquema e a busca de documentos polo seu contido.

No que respecta á súa equivalencia co modelo relacional, unha colección de documentos equivale a unha táboa, mentres que un documento representa unha fila ou rexistro. Entre os principais sistemas destas características destacan CouchDB, que emprega documentos JSON e consultas en JavaScript, e MongoDB, baseado en obxectos BSON (*Binary JSON*) e tamén consultas en JavaScript. En MongoDB, cada documento dispón dun identificador obrigatorio (*\_id*) ao que se lle asocia un valor que pode adoptar estruturas complexas como listas, conxuntos ou outros subdocumentos encaixados (*nested*), permitindo ademais novos tipos de datos como as datas.

O formato JSON (*JavaScript Object Notation*), derivado de JavaScript e especificado por Douglas Crockford a comezos dos anos 2000, constitúe un estándar aberto, compacto e lexible por humanos baseado en pares atributo-valor. É amplamente utilizado en servizos web mediante o protocolo REST para a transmisión rápida de datos, substituíndo o uso de XML. Permite estruturar a información mediante obxectos, arrays ou listas e separadores.

A gran flexibilidade deste modelo permite a coexistencia de diferentes formas de representación segundo as necesidades de consulta (por exemplo, privilexiar o acceso por autor ou por libro), aceptando certa redundancia para garantir un rendemento superior e consultas pouco complexas en comparación con múltiples táboas relacionais. As relacións entre documentos de diferentes coleccións pódense resolver mediante referencia —utilizando o *\_id* como valor nun atributo doutro documento, o cal se achega ao modelo relacional mais require consultas adicionais— ou mediante inclusión (*embedded* ou encaixado), onde se emprega un subdocumento como valor para evitar os *joins* e acadar un rendemento óptimo. Exemplos: MongoDB, Amazon DocumentDB...

## Blockchain

### Introdución á tecnoloxía Blockchain e DLT

A tecnoloxía *Blockchain* defínese como un rexistro colaborativo e resistente ás falsificacións que mantén os datos das transaccións, destacando pola súa inmutabilidade, descentralización, pseudonimato, trazabilidade, fiabilidade, auditabilidade e capacidade para a transferencia de valor entre usuarios. Esta tecnoloxía forma parte das denominadas Tecnoloxías de Rexistro Distribuído (*Distributed Ledger Technologies - DLT*), un conxunto de ferramentas (funcións *hash*, redes P2P, compartición de datos) que permiten crear e transferir activos dixitais garantindo a súa autenticidade, evitando manipulacións e sen necesidade de confiar nunha terceira parte para xestionar as contas.

As redes de rexistros distribuídos poden ser públicas ou privadas, variando na súa estrutura e tamaño:

-   **Blockchains públicas**: Requiren potencia de procesamento informático para confirmar transaccións (*minaría*), os usuarios son anónimos e cada un posúe unha copia exacta do rexistro, participando de forma independente na validación.

-   **Blockchains privadas**: Os usuarios non son anónimos e exíxese unha autorización previa (*permission*) para poder dispoñer dunha copia do rexistro e participar na confirmación.

### Funcionamento, características e algoritmos de consenso

A estrutura dunha cadea de bloques está composta por bloques encadeados desde un bloque xénese (*block 0*) mediante funcións *hash*. É fundamental sinalar que unha *blockchain* non é unha base de datos convencional: non está deseñada para soportar operacións de actualización (*Update*) ou borrado (*Delete*) propias do modelo CRUD tradicional, senón que opera exclusivamente mediante adicións (*append-only*).

<figure>
  <img src="img/cloud-nosql-blockchain-1.png" alt="Estrutura dunha cadea de bloques e conexión mediante funcións hash." width="666" height="318" loading="lazy">
  <figcaption>Estrutura dunha cadea de bloques e conexión mediante funcións hash.</figcaption>
</figure>

Os propósitos principais polos que se emprega a *blockchain* son:

-   **Coordinación**: Entre moitas partes cando non existe unha única autoridade de confianza.

-   **Procedencia**: Para rexistrar de forma fehaciente a orixe e as transaccións.

-   **Consenso**: Garantindo que todos os participantes honestos posúan exactamente os mesmos datos.

Trátase dun sistema altamente resiliente grazas á replicación e aos mecanismos criptográficos. Para alcanzar este consenso, utilízanse algoritmos como **Proof of Work (PoW)** en Bitcoin, **Proof of Stake (PoS)** en Ethereum, e **Byzantine Fault Tolerant (BFT)** en Hyperledger Fabric.

### Tokens non fungibles (NFT)

Un *Non-Fungible Token* (NFT) constitúe unha unidade de datos única e non intercambiable almacenada nunha *blockchain*. As súas características esenciais son:

-   **Unicidade**: Representa un obxecto único (dixital ou físico) asociado de forma unívoca a un usuario ou moedeiro virtual.

-   **Indivisibilidade**: Non se pode dividir en partes fraccionarias.

-   **Non fungibilidade / Non intercambiabilidade**: Os NFT non son intercambiables nin replicables entre si.

Os NFT utilízanse para ofrecer probas tokenizadas de propiedade e autenticidade sobre activos dixitais (imaxes, vídeos) ou físicos (pinturas, esculturas), abranguendo novas formas de orixinalidade e propiedade provada.

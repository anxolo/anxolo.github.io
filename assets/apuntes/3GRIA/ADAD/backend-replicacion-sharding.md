---
layout: new_apuntamentos
title: "Backend, API, replicación e sharding"
subject: "Almacenamento de Datos en Ambientes Descentralizados (Bases de Datos NoSQL)"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/backend-replicacion-sharding.pdf"
---

## API e HTTP

### API

Unha API é un conxunto de regras e definicións (comandos, funcións ou métodos) para acceder a unha aplicación. É unha interface que permite a comunicación entre diferentes sistemas de software e facilita o envío de datos entre os sistemas mediando entre o cliente e o servidor. O **Representational State Transfer (REST)** é o estilo arquitectónico que utiliza métodos HTTP para realizar operacións sobre recursos. Xeralmente usa formato JSON e define URIs para identificar recursos. O **endpoint** é o punto de acceso a un recurso específico da API. A través deste punto de acceso o cliente pode interactuar coa API para enviar ou recibir datos. Cada endpoint está asociado a unha URL única que corresponde a unha función específica, como `POST /users` para crear usuarios, `GET /users/<id>` para solicitar información dun usuario ou `PUT /users/<id>` para actualizala.

### HTTP

O protocolo HTTP (Hypertext Transfer Protocol, Protocolo de Transferencia de Hipertexto) constitúe un protocolo fundamental de comunicación deseñado para permitir a interacción entre un navegador web e un servidor web, facilitando a transmisión de documentos hipermedia na rede. Operando baixo un modelo de arquitectura cliente-servidor, a comunicación estrutúrase de tal forma que o cliente formula unha solicitude (request) e agarda pola resposta correspondente emitida polo servidor. Deste xeito, o protocolo define con precisión tanto o mecanismo polo cal os clientes web solicitan páxinas e recursos aos servidores como o procedemento mediante o cal estes últimos executan a transferencia da información.

No marco do funcionamento do protocolo, as interaccións de datos desenvólvense a través de diferentes tipos de peticións ou solicitudes HTTP que especifican a natureza da operación a realizar. O método **GET** emprégase co propósito de obter ou solicitar un recurso ou datos concretos do servidor. Pola súa banda, o método **POST** utilízase para crear un novo recurso ou rexistrar datos no servidor. Para as operacións de actualización, o método **PUT** substitúe por completo un recurso do servidor, mentres que o método **PATCH** actualiza só unha parte del. Finalmente, o método **DELETE** ten como única función a eliminación de datos ou recursos aloxados no servidor.

No que respecta á estrutura dunha dirección web, cada parte da URL ten unha función concreta na comunicación co servidor, como se indica no seguinte exemplo:

<figure>
  <img src="img/backend-replicacion-sharding-1.png" alt="Estrutura dunha petición HTTP" width="987" height="190" loading="lazy">
  <figcaption>Estrutura dunha petición HTTP</figcaption>
</figure>

## Desenvolvemento Backend con Node.js e Express.js

### Introdución a Node.js e Express.js

No actual contexto do desenvolvemento de software, a evolución das tecnoloxías web levou á necesidade de expandir o uso de linguaxes tradicionais máis alá da contorna do cliente. É neste escenario onde cobra relevancia Node.js, un contorno de execución de JavaScript deseñado especificamente para permitir o desenvolvemento de aplicacións no servidor, fóra do navegador web. A nivel funcional, esta tecnoloxía destaca pola súa idoneidade para desenvolver aplicacións web en tempo real e pola vantaxe de empregar JavaScript, tanto para o desenvolvemento do frontend coma do backend. Esta versatilidade converteuno nun estándar adoptado por grandes infraestruturas dixitais de alto rendemento.

Para complementar e estruturar este tipo de proxectos no ámbito do servidor, emprégase habitualmente Express.js como marco de traballo ou framework web para Node.js. Esta ferramenta simplifica de forma notable a construción de aplicacións web e APIs grazas a facilidades como a definición sinxela de rutas para a manipulación de diferentes URLs e métodos HTTP, xunto cun manexo eficaz das solicitudes e respostas (request and response handling).

### Configuración do servidor, xestión de rutas e recollida de datos

O proceso inicial arranca coa configuración básica dunha aplicación, a cal se establece definindo unha instancia do framework e asociándoa a un porto específico para que poida escoitar e responder ás peticións entrantes. A sintaxe fundamental desta estrutura apóiase na fórmula `app.METHOD(PATH, HANDLER)`, onde `app` representa a propia instancia de Express, o método correspóndese coas operacións HTTP dispoñibles (como GET, POST, PUT ou DELETE), o camiño (path) determina a URL de acceso e o handler é a función encargada de executar a lóxica cando se activa dita ruta.

A medida que o proxecto medra en complexidade e número de endpoints, faise indispensable organizar e xestionar as rutas de forma estruturada facendo uso de **Express Router**. Este compoñente actúa como un subcontrolador modular que manexa grupos específicos de rutas, os cales deben ser posteriormente integrados e anexados á instancia principal da aplicación. Nun escenario real de bases de datos, estas rutas combínanse habitualmente con xestores como MongoDB, implementando **funcións asíncronas** (async) que permiten executar operacións complexas ou prolongadas no tempo sen bloquear o fluxo da aplicación, mentres os obxectos de petición (req) e resposta (res) xestionan o envío de datos e o peche do ciclo de solicitude.

Finalmente, para que a comunicación entre o cliente e o servidor sexa flexible e interactiva, Express.js dispón de mecanismos avanzados para a recollida de datos. Por un lado, pódense extraer parámetros directamente integrados na URL **mediante os parámetros de ruta** (route parameters con `req.params`) ou **recoller** a **información** estruturada enviada no **corpo da solicitude** a través de `req.body`. Así mesmo, establécese unha **diferenza funcional clave entre os parámetros de consulta** (query parameters enviados na URL mediante `?`) e os parámetros de ruta fixos, completando a lóxica de recuperación de datos con métodos de optimización en bases de datos como `skip()` en MongoDB, moi útiles en sistemas con paginación para ignorar un número determinado de rexistros antes de devolver a consulta.

### Implementación práctica en Express.js e integración con MongoDB

No contexto da arquitectura moderna, **Node.js** é un contorno de execución de JavaScript baseado no motor V8 de Chrome, que ofrece alto rendemento, escalabilidade e execución asíncrona. Permite desenvolver aplicacións web en tempo real empregando JavaScript tanto no frontend coma no backend. Utilízano plataformas como Uber, PayPal, Netflix e LinkedIn.

**Express.js** é un framework de Node.js empregado para desenvolver aplicacións web e APIs. A súa configuración consiste en importar Express, crear a aplicación con `express()`, establecer un porto (ex. 3000) e definir rutas mediante `app.METHOD(PATH, HANDLER)`, onde `METHOD` é o método HTTP (GET, POST, PUT, DELETE), `PATH` a URL e `HANDLER` a función que procesa a petición e resposta (`req`, `res`). Un exemplo é unha ruta GET `/` que devolve `"Hello World!"`.

Para organizar aplicacións complexas, **Express Router** permite modularizar as rutas en ficheiros específicos (ex. `movies.js`). Estas defínense con `router.get('/')` ou `router.post('/add/')` e intégranse na aplicación mediante `app.use('/movies', movies)`.

A manipulación dos datos enviados polo cliente realízase mediante tres mecanismos: `req.params` recolle parámetros incluídos na ruta (ex. `/users/:userId/books/:bookId`); `req.body` accede aos datos do corpo das peticións POST, normalmente en formato JSON (ex. `_id`, `age`, `name`); e `req.query` obtén os parámetros de consulta da URL (ex. `?ano=2000&author=JohnDoe`).

A integración con **MongoDB** permite realizar consultas asíncronas mediante funcións `async`, evitando bloquear o fluxo principal. Por exemplo, `.find({}).limit(50).toArray()` recupera os primeiros 50 documentos, mentres que `res.status(200).send(results)` envía os resultados ao cliente. Para implementar a paginación empréganse `.skip()` (saltar documentos) e `.limit()` (limitar resultados).

## Replicación e sharding

### Replicación en MongoDB

MongoDB utiliza a **replicación mediante clústeres** para garantir a alta dispoñibilidade, tolerancia a fallos e escalabilidade. Varios servidores comparten os mesmos datos, proporcionando redundancia, balanceo de carga, copias de seguridade, recuperación ante desastres e auditorías.

<figure>
  <img src="img/backend-replicacion-sharding-2.png" alt="Esquema da arquitectura do clúster con aplicación cliente, driver, nó primario e nós secundarios" width="490" height="422" loading="lazy">
  <figcaption>Esquema da arquitectura do clúster con aplicación cliente, driver, nó
primario e nós secundarios</figcaption>
</figure>

O clúster está formado por un **nó primario (Primary)**, que recibe todas as operacións de escritura e garda cada modificación nun rexistro chamado *oplog*, e varios **nós secundarios (Secondary)**, que replican continuamente ese rexistro para manter os datos sincronizados. Os secundarios tamén permiten realizar lecturas (*read scaling*), reducindo a carga do primario.

Se o primario falla por problemas de hardware, rede ou conectividade, realízase automaticamente unha **elección (Election for New Primary)** entre os secundarios dispoñibles para seleccionar un novo primario e manter o funcionamento do clúster.

<figure>
  <img src="img/backend-replicacion-sharding-3.png" alt="Esquema do proceso de elección dun novo nó primario tras un fallo" width="490" height="422" loading="lazy">
  <figcaption>Esquema do proceso de elección dun novo nó primario tras un fallo</figcaption>
</figure>

MongoDB utiliza **Write Concern** para controlar a confirmación das escrituras mediante os parámetros `{ w, j, wtimeout }`:

-   **w:** número de instancias que deben confirmar a escritura:

    -   `w: 0`: non agarda confirmación.

    -   `w: 1`: agarda a confirmación do primario, sen garantir a replicación inmediata.

    -   `w: "majority"`: agarda a confirmación do primario e da maioría das réplicas.

-   **j (journal):** activa o rexistro das escrituras no diario (*journal*) antes de almacenalas definitivamente, aumentando a durabilidade ante fallos.

-   **wtimeout:** tempo máximo en milisegundos de espera pola confirmación (ex. `5000`).

Exemplo: `writeConcern: { w: "majority", wtimeout: 5000 }`.

<figure>
  <img src="img/backend-replicacion-sharding-4.png" alt="Diagrama de fluxo do mecanismo de Write Concern e interacción entre Driver, Primary e Secondaries" width="429" height="433" loading="lazy">
  <figcaption>Diagrama de fluxo do mecanismo de Write Concern e interacción entre
Driver, Primary e Secondaries</figcaption>
</figure>

As operacións de lectura (*Read Operations*) configúranse mediante cinco **Read Preferences**, que determinan a que nós se dirixen:

-   **Primary:** todas as lecturas van ao primario. É a opción predeterminada.

-   **Primary Preferred:** prioriza o primario, pero utiliza secundarios se non está dispoñible.

-   **Secondary:** realiza as lecturas exclusivamente nos secundarios, liberando o primario.

-   **Secondary Preferred:** prioriza os secundarios, pero recorre ao primario se non están dispoñibles.

-   **Nearest:** selecciona o nó máis próximo segundo a latencia para reducir o tempo de resposta.

<figure>
  <img src="img/backend-replicacion-sharding-5.png" alt="Esquema de distribución de operacións de lectura e preferencias do cliente" width="450" height="365" loading="lazy">
  <figcaption>Esquema de distribución de operacións de lectura e preferencias do
cliente</figcaption>
</figure>

### Sharding e escalabilidade horizontal

Cando os sistemas informáticos crecen en datos e tráfico, o **escalamento vertical** (aumentar CPU, RAM ou disco dun único servidor) deixa de ser suficiente, polo que se recorre ao **escalamento horizontal**, que distribúe a carga entre varios servidores.

MongoDB utiliza o **sharding** para dividir horizontalmente os datos en particións chamadas *shards*, distribuídas entre múltiples máquinas. Cada shard pode empregar replicación para manter varias copias dos datos, repartindo as coleccións e as solicitudes e evitando a saturación dun único servidor.

<figure>
  <img src="img/backend-replicacion-sharding-6.png" alt="Esquema de transición entre o escalamento vertical e a distribución horizontal en shards con nós primarios e secundarios" width="1029" height="365" loading="lazy">
  <figcaption>Esquema de transición entre o escalamento vertical e a distribución
horizontal en shards con nós primarios e secundarios</figcaption>
</figure>

As principais vantaxes do sharding son a xestión de grandes volumes de datos (Big Data), a execución de consultas en paralelo, a alta dispoñibilidade e a tolerancia a fallos mediante a redirección automática do tráfico cando falla un nó. Tamén permite distribuír xeograficamente os servidores. O acceso e encamiñamento das solicitudes xestiónase mediante o **router mongos**.

A distribución dos datos baséase nunha **Shard Key**, campo dos documentos utilizado para dividilos en *chunks* que abarcan todo o espazo de chaves (*Key Space*). Existen dúas estratexias principais:

-   **Ranged Sharding:** agrupa os documentos en chunks segundo os valores próximos da shard key, mantendo xuntos os datos con chaves similares.

-   **Hashed Sharding:** aplica unha función hash á shard key para distribuír os datos de maneira máis uniforme, evitando puntos quentes (*hot spots*) e desequilibrios na carga.

## Optimización de consultas e xestión de erros

### Índices en MongoDB e arquitectura de clúster fragmentado

Para dar continuidade á optimización do rendemento e á xestión avanzada de bases de datos, un dos elementos fundamentais para acelerar as consultas e evitar a revisión ineficiente de todos os documentos dunha colección —como sucedería ao buscar rexistros sen optimizacións— é o uso de índices. Un índice almacena unha parte dos datos de forma estruturada e optimizada para limitar rigorosamente o número de documentos que o sistema debe examinar. Mediante o uso de ferramentas de diagnóstico como `.explain('executionStats')`, é posible comprobar o rendemento antes e despois de crear un índice específico mediante `db.users.createIndex()`, logrando reducir drasticamente tanto os documentos examinados como o tempo de execución (por exemplo, pasando de miles de documentos e 39 milisegundos a valores reducidos de 210 documentos e 1 ms). Con todo, advírtese que non é necesario nin eficiente usar índices para todas as consultas, xa que estes deben actualizarse cada vez que se engaden novos documentos.

Profundando na arquitectura global dun clúster con fragmentación, esta estrutura intégrase mediante compoñentes especializados que traballan de maneira coordinada. O `mongos` actúa como o router do clúster e serve como o punto de entrada (entry point) principal para a aplicación. Pola súa banda, o Config Server mantén toda a información de configuración do clúster e o mapeo dos fragmentos, mentres que cada Shard representa unha instancia de MongoDB que contén unha parte dos datos distribuída segundo o campo escollido como Shard Key.

<figure>
  <img src="img/backend-replicacion-sharding-7.png" alt="Esquema de arquitectura do clúster con mongos, Config Server, Shards e Shard Key" width="515" height="452" loading="lazy">
  <figcaption>Esquema de arquitectura do clúster con mongos, Config Server, Shards e
Shard Key</figcaption>
</figure>

### Xestión de erros (error handling)

Finalmente, no seo do desenvolvemento backend e da comunicación HTTP, resulta imprescindible implementar un sistema rigoroso de xestión de erros para xestionar de forma adecuada as respostas e os fallos do servidor. O protocolo HTTP define códigos de estado estandarizados:

<div class="table-scroll" markdown="1">

| Código | Estado                | Descrición                               |
|:------:|:----------------------|:-----------------------------------------|
|  200   | OK                    | Petición correcta                        |
|  201   | Created               | Recurso creado                           |
|  400   | Bad Request           | Datos malformados ou falta de parámetros |
|  401   | Unauthorized          | Fallos de autenticación                  |
|  403   | Forbidden             | Falta de permisos                        |
|  404   | Not Found             | O recurso non existe                     |
|  500   | Internal Server Error | Erro xenérico no servidor                |

</div>

*Códigos de estado HTTP estandarizados*

A nivel de código en Express.js, esta lóxica impleméntase mediante bloques `try...catch` e validacións condicionais. Por exemplo, comprobando se os parámetros obrigatorios como x e y están presentes para devolver un estado 400, ou capturando excepcións para emitir un erro 500 acompañado da mensaxe correspondente.

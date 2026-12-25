---
layout: new_apuntamentos
title: "Introdución ao almacenamento de datos en ambientes descentralizados"
subject: "Almacenamento de Datos en Ambientes Descentralizados (Bases de Datos NoSQL)"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/introducion.pdf"
---

## A historia do almacenamento de datos

A evolución histórica do almacenamento e a xestión de datos esténdese desde a década de 1950 ata a actualidade. Nos seus inicios (1950-1970), pasouse do uso de cintas magnéticas, tarxetas perforadas e lectura secuencial á introdución dos discos duros e os modelos de datos xerárquicos.

As décadas de 1970 e 1980 marcaron un fito coas propostas do modelo relacional de Edgar Frank Codd e o modelo Entidade-Relación de Peter Chen, o que propiciou a aparición dos primeiros Sistemas de Xestión de Bases de Datos Relacionais (SGBDR). Coa chegada dos ordenadores persoais, consolidouse a linguaxe SQL e, durante os anos 90, produciuse unha gran expansión de bases de datos comerciais como MS Access, Postgres e MySQL.

Finalmente, entre 2000 e 2020 emerxeron as bases de datos non relacionais (NoSQL) e ferramentas de procesamento masivo como Hadoop, Cassandra, MongoDB, HBase e Dynamo. Así mesmo, neste último tramo popularizáronse os rexistros distribuídos baseados en *blockchain* (con Bitcoin, a partir de 2008), cuxos primeiros conceptos xa propuxeran Stuart Haber e Scott Stornetta en 1991.

## Modelo Relacional

O modelo relacional privilexia a consistencia e a dispoñibilidade, baseándose en conceptos como táboas, relacións e atributos, e utilizando linguaxes de definición (DDL) e manipulación (DML). Son exemplos de Sistemas Xestores de Bases de Datos (SGBD) ferramentas como Oracle, PostgreSQL ou MySQL, as cales traballan con entidades relacionadas como escritor e libro. A creación e xestión estrutural realízase mediante:

-   A Data Definition Language (DDL), que permite definir e crear as táboas mediante a sentenza `CREATE TABLE`.

-   A Data Manipulation Language (DML), utilizada para encher as táboas con datos mediante instrucións como `INSERT INTO`, respectando sempre os tipos de datos establecidos.

Por outra banda, a integridade referencial garántese mediante as chaves foráneas (`FOREIGN KEY`), campos que apuntan á chave primaria doutra táboa ou da propia. A diferenza das chaves primarias, as chaves foráneas permiten valores nulos e repetidos, e controlan a consistencia ante eliminacións ou modificacións estruturais mediante regras específicas como `ON DELETE CASCADE` ou `ON UPDATE RESTRICT`.

### Propiedades ACID

As propiedades ACID desempeñan un papel vital no mantemento da consistencia e dispoñibilidade dos datos nunha BD Relacional:

-   **Atomicidade:** Se unha parte da operación falla, falla toda a operación, para evitar accións a medias.

-   **Consistencia:** A información é consistente tanto antes coma despois das transaccións para evitar erros de lectura.

-   **Isolamento:** Cada transacción execútase coma se fose a única na base de datos, sen interferir coas demais.

-   **Durabilidade:** Os datos gárdanse na propia BD, non só en colas ou en memoria, polo que son permanentes e poden lerse posteriormente.

Para poder cumprir as propiedades, nun modelo relacional descentralizado, cada nó só pode ver a información doutros unha vez remate a escrita.

## BD relacionais vs. non relacionais

O modelo relacional dominou e domina o sector desde o ano 1970. Porén, desde o ano 2000, coa aparición das redes sociais e dos datos da Internet das Cousas (IoT), produciuse unha explosión no volume de datos a almacenar e tratar debido ao manexo de millóns de usuarios e grandes cantidades de información, o que impulsou a necesidade de pasar dun sistema de escalamento vertical a un escalamento horizontal. Este aumento na cantidade de produtores e de datos conduce ao xurdimento de novas solucións de almacenamento e á necesidade de incorporar de forma rápida e automática nas bases de datos estruturas de información que non estaban previamente definidas, permitindo que novas estruturas de datos sexan creadas ou modificadas en tempo real.

### Tipos de escalamento

Para xestionar este crecemento, distínguense dous tipos principais de escalamento: o escalamento vertical (vertical scaling ou scaling up), que está vinculado ao SGBD relacional tradicional e baséase en ampliar os recursos dun único servidor, e o escalamento horizontal (horizontal scaling ou scaling out), que está asociado aos SGBD non relacionais e consiste en engadir múltiples servidores ou nós interconectados.

<div class="table-scroll" markdown="1">

|                            | Vantaxes                                                                        | Desvantaxes                                                    |
|:---------------------------|:--------------------------------------------------------------------------------|:---------------------------------------------------------------|
| **Escalamento vertical**   | Consistencia dos datos                                                          | Punto único de fallo                                           |
|                            | Comunicación máis rápida dentro da máquina                                      | Demora na resposta ante moitos accesos simultáneos             |
|                            | Xestión de tan só 1 máquina                                                     | Límite de actualización material e de custos                   |
| **Escalamento horizontal** | Maior resiliencia en caso de fallo, distribución da carga / replicación dos nós | Posible inconsistencia temporal dos datos entre os nós da rede |
|                            | Resposta máis rápida ante moitos accesos simultáneos                            | Necesidade de xestión da rede                                  |

</div>

## O Big Data

O motivo polo que temos datos non estruturados é o Big Data ou datos masivos. A **ciencia de datos** é a encargada do estudo da modelización, almacenamento e tratamento ou análise de conxuntos de datos masivos, crecentes ou heteroxéneos. Axúdanos á hora de tomar decisións, atopar nova información e analizar tendencias. Este auxe foi posible grazas á diminución do custo de almacenamento e procesamento e á gran dispoñibilidade actual de datos.

Na práctica pode facilitar tarefas como o tratamento flexible de datos voluminosos e heteroxéneos, análise de opinións políticas, detección de fraude...

Non obstante, para isto é preciso ter **sistemas adecuados** que permitan flexibilidade á hora de engadir datos, que estean descentralizados e próximos ás fontes de datos para ter unha maior dispoñibilidade, e que sexan tolerantes a fallos. Estes sistemas teñen que ter esquemas de BD dinámicos e permitir unha gran cantidade de lecturas e escrituras de datos en simultáneo.

Debido á pouca adaptabilidade dos SGBD relacionais (como MySQL, SQLite...) a estas necesidades, xorden as BD non relacionais (MongoDB, Cassandra...) e as linguaxes NoSQL.

## NoSQL

O termo NoSQL engloba sistemas de xestión de bases de datos deseñados para superar as limitacións do modelo relacional priorizando a flexibilidade, o escalamento horizontal e a alta dispoñibilidade ante volumes masivos de datos. Para xestionar esta información en infraestruturas distribuídas emprégase o particionamento e a replicación xeográfica, asumindo que unha resposta demorada e parcial resulta preferible á ausencia total de resposta ante fallos de rede.

O gran desafío técnico radica no conflito directo entre a consistencia e a eficiencia operacional. A consistencia estrita ou distribuída esixe que todos os nós posúan os mesmos datos case de forma simultánea para que calquera consulta devolva idéntica resposta sen importar o lugar. Con todo, esta esixencia impón unha enorme sobrecarga de tráfico de control de transaccións que provoca bloqueos, o que fai que os mecanismos de replicación inmediata sexan pouco eficientes.

Fronte a este modelo, a dispoñibilidade do sistema establece como requisito que os accesos nunca devolvan erros de conexión nin bloqueos, garantindo que plataformas complexas non se atopen nunca fóra de liña. Por este motivo, nas bases de datos NoSQL renúnciase á consistencia global inmediata para priorizar a tolerancia a particións. O sistema asume que poden existir fallos de comunicación onde os nós queden illados temporalmente pero o procesamento continúa de forma autónoma nas partes dispoñibles, permitindo que a información se sincronice de maneira gradual posteriormente e aceptando unha consistencia non global que prioriza ofrecer datos parciais de xeito ininterrompido.

## O Teorema CAP

O teorema CAP tamén coñecido como teorema de Brewer establece que nun sistema distribuído tolerante a particións resulta imposible manter de maneira simultánea a consistencia e a dispoñibilidade. Ante unha interrupción na rede o sistema vese na obriga de elixir entre priorizar a dispoñibilidade continuando a responder aínda con información globalmente incoherente ou a consistencia deixando de responder.

<figure>
  <img src="img/introducion-1.png" alt="Diagrama CAP" width="517" height="495" loading="lazy">
  <figcaption>Diagrama CAP</figcaption>
</figure>

O diagrama do triángulo CAP clasifica os sistemas segundo a combinación de propiedades que escollen manter. A categoría CA agrupa os sistemas relacionais tradicionais onde un problema de rede pode deter o sistema e comprometer a dispoñibilidade. A categoría CP prioriza a consistencia e a tolerancia a particións arriscándose a que parte dos datos non estean dispoñibles temporalmente integrando xestores como MongoDB ou HBase. A categoría AP prioriza a dispoñibilidade e a tolerancia a particións permitindo que os clientes lean datos inconsistentes de maneira temporal con exemplos como Cassandra ou CouchDB.

<figure>
  <img src="img/introducion-2.png" alt="Triángulo CAP" width="853" height="532" loading="lazy">
  <figcaption>Triángulo CAP</figcaption>
</figure>

Como síntese xeral as bases de datos NoSQL prescinden das consultas complexas con xuncións e das propiedades ACID en favor dunha escalabilidade horizontal e dunha consistencia eventual baseada na sincronización *offline* de copias locais que converxen co tempo. Ademais os fabricantes adoptan estratexias diversas adaptadas aos seus fins pois mentres Cassandra opta pola dispoñibilidade HBase outorga prioridade á consistencia.

## Os principios BASE

En contraste cos sistemas relacionais tradicionais, os xestores NoSQL rexen os seus principios operativos baixo o paradigma BASE para maximizar a dispoñibilidade e o rendemento en redes distribuídas.

-   **Basically Available (Dispoñibilidade básica):** As operacións de lectura e escritura están dispoñibles o máximo posible en todos os nós dun clúster. Non ofrece garantías estritas de consistencia inmediata, polo que unha gravación pode non persistir ao instante.

-   **Soft-state (Estado brando):** O estado do sistema evoluciona de forma continuada ata acadar un punto final. Non existen garantías síncronas previas mentres os nós van procesando a información de maneira autónoma.

-   **Eventually consistent (Consistencia eventual):** Garántese a consistencia a longo prazo. Tras agardar o tempo suficiente, o sistema estabilízase e todos os nós converxen exactamente na mesma información, relaxando a coerencia instantánea.

## Popularidade e tendencias dos SGBD

A análise da popularidade dos sistemas de xestión de bases de datos segundo o ranking de DB-Engines reflicte a posición actual das tecnoloxías relacionais e non relacionais no mercado.

-   **Sistemas relacionais:** No cumio da clasificación mantéñense os sistemas tradicionais relacionais e multimodelo como Oracle, MySQL, SQL Server e PostgreSQL.

-   **Solucións NoSQL e plataformas especializadas:** As bases de datos orientadas a documentos como MongoDB ou a chaves e valores como Redis ocupan postos moi destacados, xunto con ferramentas de analítica e almacenamento distribuído como Snowflake, Databricks ou Cassandra.

-   **Evolución do mercado:** A perspectiva histórica amosa un crecemento sostido destas tecnoloxías a medida que medran as necesidades de manexo de grandes volumes de datos en arquitecturas distribuídas.

---
layout: new_apuntamentos
title: "Sistemas de ficheros"
subject: "Introducción a los computadores"
lang: es
use_math: false
pdf: "pdf/sistemas-de-ficheros.pdf"
---

## Fichero y sistema de ficheros

Un **fichero** es un conjunto de información con cierta entidad y cuya finalidad es la conservación y utilización en un entorno informático. Este conjunto puede ser referenciado y diferenciado mediante un nombre.

El **sistema de ficheros** es la parte del S.O. encargada de gestionar los datos almacenados en el almacenamiento secundario. Este sistema debe permitir:

- Crear, borrar y modificar sus ficheros.

- Referenciar sus ficheros mediante nombres simbólicos.

- Estructurar sus ficheros.

- Ordenar la transferencia de información entre ficheros.

- Efectuar las operaciones sobre los datos de forma independiente al dispositivo.

- Compartir ficheros de una forma controlada.

Además de:

- Ofrecer al usuario una interfaz amable, con una vista lógica de los datos y de las funciones.

- Ofrecer varios tipos de acceso controlado a la hora de la compartición.

- Proporcionar recursos para realizar respaldos y recuperaciones de información.

- Proporcionar posibilidades de cifrado y descifrado para conseguir seguridad y privacidad.

- Gestionar la memoria secundaria.

## Organización de los ficheros

Es la manera en que se disponen los registros en el almacenamiento secundario para realizar un acceso a nivel lógico. Organizaciones comunes:

- **Acceso secuencial:** la información se procesa en orden consecutivo. Una operación de lectura leerá el siguiente registro y una de escritura añadirá el registro al final del fichero.

- **Acceso directo:** se accede a los registros sin seguir un orden particular, sino usando una clave. Si la clave es única, existen dos métodos de búsqueda.

## Estructura del sistema

¡Ojo!

- El nombre simbólico puede estar formado por una raíz y una extensión y debe ser único en el directorio.

- Un **directorio** es una estructura que permite organizar los ficheros de un sistema.

- Para identificar un fichero o un directorio es necesario dar su dirección completa partiendo del directorio raíz.

**Directorio de trabajo actual.** Se puede dar la dirección de un fichero o un directorio a partir del directorio de trabajo (ruta de acceso relativa).

**Lista de búsqueda.** A cada proceso se le asigna una lista de direcciones de directorios. Si el proceso hace referencia a un fichero y este no está en su directorio de trabajo, se busca en los directorios que indica dicha lista.

**Enlace (*link*).** Permite que un fichero se vea en dos puntos distintos de la estructura (acceso directo).

## Organización del espacio

Un disco está organizado en una serie de elementos, siendo el **sector** el de menor nivel, con un tamaño preestablecido, mientras que la longitud de un fichero no es determinada.

<figure>
<img src="img/estructura-disco.svg" alt="Estructura de un disco duro: pista (A), sector (B), sector de una pista (C) y clúster (D)" width="499" height="282" loading="lazy">
</figure>

## Asignación contigua y no contigua

<div class="table-scroll">
<table>
<thead>
<tr><th>Criterio</th><th>Asignación contigua</th><th>Asignación no contigua</th></tr>
</thead>
<tbody>
<tr><td><strong>Definición</strong></td><td>Asigna áreas continuas del almacenamiento secundario a un fichero.</td><td>Divide los ficheros en bloques separados, que no necesariamente están contiguos en el almacenamiento.</td></tr>
<tr><td><strong>Tamaño</strong></td><td>El usuario debe definir el área necesaria previamente. Si el espacio contiguo no está disponible, no se crea.</td><td><ul><li>El tamaño del bloque depende del equilibrio entre el aprovechamiento de la memoria y la velocidad de acceso.</li><li>Bloques grandes desperdician memoria, especialmente con archivos pequeños, y se asemejan a la asignación contigua.</li><li>Bloques pequeños reducen el desperdicio, pero aumentan el tiempo de acceso para archivos grandes.</li></ul></td></tr>
<tr><td><strong>Ventajas</strong></td><td><ul><li>Minimiza el tiempo de acceso (menos desplazamientos de la cabeza del disco).</li><li>Implementación sencilla de directorios (solo necesita la dirección de inicio y la longitud del fichero).</li></ul></td><td><ul><li>Flexible ante el crecimiento o reducción del fichero.</li><li>Reduce problemas de fragmentación externa.</li></ul></td></tr>
<tr><td><strong>Desventajas</strong></td><td><ul><li>Fragmentación externa: dificulta encontrar bloques contiguos libres.</li><li>Requiere compactaciones periódicas y combinación de huecos adyacentes.</li><li>Difícil manejo si el fichero crece más allá del espacio asignado.</li></ul></td><td><ul><li>Mayor complejidad en la gestión y acceso a bloques dispersos.</li><li>Acceso más lento debido al desplazamiento entre bloques no contiguos.</li><li>Puede desperdiciar espacio según el tamaño del bloque.</li></ul></td></tr>
<tr><td><strong>Uso recomendado</strong></td><td>Sistemas con pocas operaciones de creación, destrucción o cambio de tamaño de ficheros, donde no importe que se desperdicie espacio.</td><td>Sistemas donde los ficheros tienden a cambiar de tamaño frecuentemente.</td></tr>
<tr><td><strong>Estrategias de asignación</strong></td><td>Busca sectores consecutivos hasta completar el espacio requerido.</td><td><ul><li>Ver la tabla 2.</li><li><strong>Tabla FAT:</strong> los apuntadores están en una tabla global para todos los bloques.</li><li><strong>Indexada:</strong> cada fichero tiene una tabla que guarda las direcciones de sus bloques.</li></ul></td></tr>
<tr><td><strong>Acceso</strong></td><td><ul><li>Muy eficiente para accesos secuenciales.</li><li>Acceso directo difícil si no se conoce el inicio y la longitud del fichero.</li></ul></td><td><ul><li><strong>Encadenada:</strong> únicamente acceso secuencial.</li><li><strong>Tabla FAT e indexada:</strong> permiten cierto nivel de acceso directo.</li></ul></td></tr>
<tr><td><strong>Fragmentación</strong></td><td>Sufre de fragmentación externa.</td><td>Sufre fragmentación interna, dependiendo del tamaño del bloque y los datos del fichero.</td></tr>
<tr><td><strong>Crecimiento del fichero</strong></td><td>Limitado: si el fichero crece y no cabe en el espacio asignado, debe reubicarse en un área contigua.</td><td>Flexible: puede asignar bloques adicionales en cualquier lugar del disco.</td></tr>
<tr><td><strong>Ejemplo de uso</strong></td><td>Ideal para ficheros con tamaño conocido y estable.</td><td>Ideal para ficheros de tamaño variable o sistemas con muchas operaciones dinámicas.</td></tr>
<tr><td><strong>Gestión del espacio libre</strong></td><td>Similar a la gestión de particiones dinámicas en memoria principal.</td><td>Mediante mapas de bits, tabla FAT o listas de bloques libres.</td></tr>
</tbody>
</table>
</div>

### Estrategias de asignación no contigua (tabla 2)

<div class="table-scroll">
<table>
<thead>
<tr><th>Estrategia</th><th>Descripción</th><th>Ventajas</th><th>Desventajas</th></tr>
</thead>
<tbody>
<tr><td><strong>Asignación encadenada</strong></td><td>Los ficheros se dividen en bloques no contiguos. Cada bloque incluye un puntero al siguiente.</td><td><ul><li>Fácil de implementar.</li><li>No necesita espacio contiguo en disco.</li></ul></td><td><ul><li>Acceso directo no eficiente.</li><li>Vulnerabilidad si se corrompe un bloque (pérdida del fichero).</li></ul></td></tr>
<tr><td><strong>Asignación con FAT</strong></td><td>Variante de la asignación encadenada: los punteros entre bloques se almacenan en una tabla separada (FAT).</td><td><ul><li>Permite cierto acceso directo.</li><li>Mejor manejo en memoria si la FAT es pequeña.</li></ul></td><td><ul><li>Mayor uso de memoria principal para la FAT en discos grandes.</li><li>Más compleja de gestionar.</li></ul></td></tr>
<tr><td><strong>Asignación indexada</strong></td><td>Cada fichero tiene un índice que apunta a sus bloques. Puede ser de un nivel o multinivel para soportar archivos más grandes.</td><td><ul><li>Acceso directo eficiente.</li><li>Posibilidad de manejar ficheros de cualquier tamaño (si es multinivel).</li></ul></td><td><ul><li>Más complejidad en la estructura.</li><li>Pérdida de datos si falla el índice.</li></ul></td></tr>
<tr><td><strong>Mapa del disco</strong></td><td>Se usa un vector de bits donde cada bit representa un bloque: 1 para libre, 0 para ocupado (o viceversa).</td><td>Adecuado para discos pequeños (todo el mapa en memoria).</td><td>Poco práctico en discos grandes, requiere más espacio en memoria para la gestión.</td></tr>
<tr><td><strong>Lista de bloques libres</strong></td><td>Lista enlazada con direcciones de bloques disponibles.</td><td>Gestión sencilla para localizar bloques libres rápidamente.</td><td>Consume más espacio que el mapa del disco debido a direcciones más grandes.</td></tr>
</tbody>
</table>
</div>

## Gestión del espacio libre

Depende del tipo de asignación empleado:

- En **contigua**, es necesario mantener información sobre los huecos y los tramos ocupados existentes.

- En **no contigua**, existen varios procedimientos que se pueden usar para conocer y almacenar el espacio libre. Entre ellos:

<div class="table-scroll">
<table>
<thead>
<tr><th>Método</th><th>Descripción</th><th>Ventajas</th><th>Desventajas</th></tr>
</thead>
<tbody>
<tr><td><strong>Mapa del disco</strong></td><td>Vector de bits con el tamaño total de bloques del disco. Cada bit indica si un bloque está libre (1) u ocupado (0).</td><td><ul><li>Fácil de implementar.</li><li>Ideal para discos pequeños con mapas que caben en memoria principal.</li></ul></td><td>En discos grandes, el mapa puede ser demasiado grande para caber en memoria principal.</td></tr>
<tr><td><strong>Tabla FAT</strong></td><td>Usa la misma tabla de asignación encadenada para rastrear bloques libres. Los bloques no asignados se marcan distintivamente.</td><td>Permite usar un solo mecanismo para asignación y rastreo de espacio libre.</td><td>Puede ser ineficiente si la tabla FAT es demasiado grande y no cabe en memoria principal.</td></tr>
<tr><td><strong>Lista de bloques libres</strong></td><td>Lista enlazada con direcciones de bloques disponibles. Cada entrada apunta al siguiente bloque libre.</td><td><ul><li>Permite gestionar bloques libres como una cola.</li><li>Fácil de localizar y asignar bloques libres.</li></ul></td><td>Ocupa más espacio en disco debido al tamaño de las direcciones en comparación con un mapa de bits.</td></tr>
</tbody>
</table>
</div>

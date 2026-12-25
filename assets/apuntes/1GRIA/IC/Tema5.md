---
layout: new_apuntamentos
title: "T5 - Procesos en Linux"
subject: "Introducción a los computadores"
lang: es
use_math: false
pdf: "pdf/T5-procesos-en-linux.pdf"
chuleta: "chuletas/IC_T5_amano.pdf"
---

¡Ojo! En este tema se parte de la explicación de software del [Tema 1 (Introducción a las computadoras)](Tema1). Es necesario leerlo previamente.

## Software de sistema

A los tipos de software vistos anteriormente añadimos el **software de sistema**: tipo de software encargado de gestionar y coordinar el hardware de la computadora y de proporcionar una base sobre la cual se ejecutan los programas. Es el intermediario entre el hardware de la computadora y el software de aplicación.

### Sistema operativo

El **sistema operativo (S.O.)** es un programa que siempre se está ejecutando y que facilita el trabajo al resto de programas. Puede leer y escribir información tanto de entrada como de salida del sistema, permite que varios programas se ejecuten a la vez, permite que varios programas usen la RAM del dispositivo y trabaja con modelos de hardware que permiten la abstracción del software.

Por lo tanto: ¿existe hardware sin S.O.? ¿Existe software sin S.O.? ¿El ascensor de la ESEI tendrá S.O.?

## UNIX, Linux y otras distribuciones

Son S.O. que comparten principios de diseño y arquitectura, pero que tienen diferencias en su implementación y/o distribución.

### UNIX

Sistema operativo multitarea y multiusuario que sirvió de base para otros S.O. y dio lugar a derivadas y versiones comerciales a lo largo de los años. Originalmente era software propietario. Las implementaciones deben cumplir con el estándar **POSIX** para ser UNIX como tal. Se usa en servidores empresariales, estaciones de trabajo de alta gama y sistemas industriales, ya que requieren estabilidad y soporte a largo plazo.

### Linux

**Kernel** que se creó como proyecto personal y que se inspiró en las ideas de UNIX, pero fue escrito desde cero. Posteriormente se creó un S.O. gracias a la comunidad y al software libre. Es de código abierto: cualquiera puede estudiar, modificar, distribuir… libremente Linux. Además, tiene un pingüino llamado **Tux** como mascota.

Linux no es un S.O. único, sino que tiene **distribuciones** o «distros» que agrupan el núcleo con otras herramientas y aplicaciones y que se enfocan a determinados entornos (como Windows Server, Home…). Las más conocidas son:

- **Ubuntu:** más gráfica. Dirigida a principiantes o usuarios avanzados.

- **Debian:** control por comandos. Para servidores y usuarios que buscan solidez y seguridad.

Linux se usa en todo tipo de dispositivos, como servidores, supercomputadoras o móviles (como Android, S.O. de Google basado en Linux), gracias a su flexibilidad y adaptabilidad.

## Procesos en Linux

**Everything is a file!** En Linux todo se maneja como archivos, desde archivos de texto hasta dispositivos de hardware, *sockets* de red… Esto da un sistema simple y consistente que permite acceder y aplicar las operaciones de archivos a otros recursos del sistema. Los dispositivos de entrada/salida están en `/dev/`.

**If something is not a file, it is a process!** Si un recurso no se puede modelar como archivo, es un **proceso**: una entidad que ejecuta instrucciones en el S.O. El proceso es una parte vital de cómo el S.O. funciona, ejecuta programas y gestiona la multitarea.

### PID

El **PID** (*Process ID* o identificador del proceso) es un número entero asignado por el S.O. a cada proceso. Se usa para gestionar y rastrear procesos en el sistema. El 0 es el kernel en la mayor parte de las implementaciones y el 1 un proceso especial en sistemas UNIX/Linux.

### Task struct

Es donde se almacena la información de los procesos:

- **PID**.

- **PPID:** identificador del proceso padre que creó o lanzó el proceso, para ver la jerarquía de procesos y mediante el cual interactúan el proceso padre e hijo.

- **UID** (*User ID*): identificador del usuario que lanzó el proceso, para ver permisos y privilegios.

- **Estado del proceso:** «Ejecutando», «Dormido», «En espera» o «Zombificado».

- **Uso de CPU y memoria**.

## Estados de un proceso

<figure>
<img src="img/tema5-1.svg" alt="Diagrama de estados de un proceso: de Ejecución se pasa a Zombie al finalizar, a Espera o Parado al dormir y a Listo al desalojar; Espera y Parado vuelven a Listo al despertar, y Listo pasa a Ejecución al despachar" width="533" height="241" loading="lazy">
</figure>

- **Listo:** listo para ejecutarse, pero aún no ha recibido tiempo de CPU. Tiene que ser ejecutado por el planificador del S.O. En Linux se combina con «Ejecución».

- **Ejecución:** usando la CPU activamente. El kernel ha asignado tiempo de CPU y el proceso ejecuta instrucciones.

- **Parado:** parado temporalmente, no puede continuar hasta que se reanude. Por ejemplo, al pulsar Ctrl+Z en un comando.

- **Zombie:** ha finalizado su ejecución, pero su proceso padre aún no recogió la información. Sigue existiendo, pero no está en ejecución ni usa CPU o memoria.

- **Espera:** tiene dos subestados:

  - **Espera interrumpible:** está dormido temporalmente y no usa CPU, pero se puede interrumpir si recibe una señal. Si un proceso espera a recibir datos de red y recibe una señal de interrupción, despierta y responde a ella.

  - **Espera ininterrumpible:** proceso bloqueado y en espera de un evento que no se puede interrumpir por señales; por lo tanto, tiene que esperar a que el recurso vuelva a estar disponible. Por ejemplo, un proceso que espera a que acabe una operación crítica.

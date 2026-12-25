---
layout: new_apuntamentos
title: "T8 - Virtualización"
subject: "Introdución aos computadores"
lang: gl
use_math: false
pdf: "pdf/T8-virtualizacion.pdf"
chuleta: "chuletas/IC_T8_amano.pdf"
---

## O hipervisor

Para a virtualización empregamos un **hipervisor**. Este encárgase de virtualizar o hardware e de xestionar o tempo da CPU, o tamaño do disco e a memoria que empregará a nosa **máquina virtual**.

## Configuración habitual

Habitualmente estamos afeitos á seguinte configuración:

<figure>
<img src="img/tema8-1.svg" alt="Capas da configuración habitual: hardware, software e aplicacións" width="279" height="102" loading="lazy">
</figure>

Nesta configuración temos o hardware, no que se atopa o software e no que se executan as diversas aplicacións (AP).

## Configuracións con hipervisor

Non obstante, no caso de empregar un hipervisor temos dous tipos de configuración.

### Tipo 1

<figure>
<img src="img/tema8-2.svg" alt="Capas do hipervisor de tipo 1: hardware, hipervisor, varios sistemas operativos e as súas aplicacións" width="279" height="134" loading="lazy">
</figure>

Nesta configuración o hipervisor está na segunda capa e executa de maneira simultánea diversos sistemas operativos (S.O.) e, á súa vez, cada S.O. as súas aplicacións. Se un S.O. se estraga, o resto segue funcionando, xa que non afecta ao hipervisor.

### Tipo 2

<figure>
<img src="img/tema8-3.svg" alt="Capas do hipervisor de tipo 2: hardware, sistema operativo Windows, hipervisor xunto a outras aplicacións, sistema operativo virtual e as súas aplicacións" width="290" height="166" loading="lazy">
</figure>

Neste caso o hipervisor está dentro do S.O. (que neste caso é Windows, pero pode ser calquera) e execútase na mesma capa que calquera outra aplicación.

A vantaxe deste sistema é que, en caso de ter que acceder ao hardware, a aplicación da máquina virtual pide permiso ao S.O. do hipervisor, este ao hipervisor… (frecha verde) e non ten acceso directo.

Este sistema é o empregado habitualmente para a creación de máquinas virtuais. O hipervisor deste tipo máis famoso é **VirtualBox**, da empresa Oracle.

---
layout: new_apuntamentos
title: "Operador regex e aggregation pipeline"
subject: "Almacenamento de Datos en Ambientes Descentralizados (Bases de Datos NoSQL)"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/regex-agregacion.pdf"
---

## Operador regex

O operador `$regex` utilízase en MongoDB para buscar patróns ou secuencias de caracteres dentro de cadeas de texto. Permite realizar buscas avanzadas especificando expresións regulares, así como modificadores ou opcións.

### Táboa de estrutura e funcións

<div class="table-scroll" markdown="1">

| Sintaxe / Operador    | Que fai?                                                                    | Exemplo sinxelo                                  |
|:----------------------|:----------------------------------------------------------------------------|:-------------------------------------------------|
| `{$regex: /patron/}`  | Busca se a cadea contén o patrón en calquera posición.                      | `db.products.find({ sku: { $regex: /c78/ } })`   |
| `{$regex: /^patron/}` | Busca documentos cuxo atributo comece polo patrón especificado.             | `db.products.find({ sku: { $regex: /^a/ } })`    |
| `{$regex: /patron$/}` | Busca documentos cuxo atributo remate co patrón especificado.               | `db.products.find({ sku: { $regex: /789$/ } })`  |
| `{$regex: /patron/i}` | Realiza unha busca insensible a maiúsculas e minúsculas (case-insensitive). | `db.products.find({ sku: { $regex: /^ABC/i } })` |

</div>

## Operadores de consulta de arrays

Os operadores de consulta de arrays en MongoDB permiten filtrar documentos baseándose no contido de campos que son vectores (arrays).

### Táboa de estrutura e funcións

<div class="table-scroll" markdown="1">

| Operador     | Que fai?                                                                                                                    | Exemplo sinxelo                                                       |
|:-------------|:----------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------|
| `$all`       | Comproba que o array conteña todos os elementos especificados, sen importar a orde ou a presenza doutros elementos.         | `db.inventory.find({ tags: { $all: ["school", "book"] } })`           |
| `$elemMatch` | Selecciona documentos onde polo menos un elemento do array cumpra de forma simultánea con múltiples condicións de consulta. | `db.survey.find({ results: { $elemMatch: { score: { $gte: 8 } } } })` |
| `$size`      | Filtra os documentos cuxo array teña exactamente un número de elementos determinado.                                        | `db.collection.find({ field: { $size: 2 } })`                         |

</div>

## Método forEach() e actualización aniñada

O método `.forEach()` executa unha función de JavaScript por cada elemento dun array ou por cada documento devolto por un cursor de MongoDB (`find()`). É moi útil para iterar resultados e aplicar operacións de actualización individualizadas, como `updateOne()`. Ademais, para modificar elementos dentro dun array de documentos aniñados sen coñecer o seu índice exacto, utilízase o operador posicional `$`.

### Táboa de estrutura e funcións

<div class="table-scroll" markdown="1">

| Método / Operador    | Que fai?                                                                                 | Exemplo sinxelo                                                                  |
|:---------------------|:-----------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------|
| `array.forEach(fn)`  | Itera sobre cada elemento dun array executando unha función.                             | `cars.forEach(function(c) { print(c); })`                                        |
| `cursor.forEach(fn)` | Percorre os documentos dunha colección iterativamente.                                   | `db.users.find().forEach(function(u) { print(u.name); })`                        |
| `"grades.$"`         | Operador posicional para actualizar o primeiro elemento do array que cumpre a condición. | `db.students.updateOne({ "grades.grade": 85 }, { $set: { "grades.$.std": 6 } })` |

</div>

## Métodos de JavaScript

Nas consultas e scripts de MongoDB pódense empregar métodos nativos de JavaScript para a manipulación de datas, textos e cálculos básicos. Entre eles destacan a creación de obxectos `Date()` para obter marcas de tempo en milisegundos (`getTime()`), así como métodos de manipulación de cadeas como `split()` para dividir textos en arrays, `length` para obter a lonxitude, e `substring()` para extraer fragmentos específicos.

### Táboa de estrutura e funcións

<div class="table-scroll" markdown="1">

| Método / Propiedade   | Que fai?                                                                    | Exemplo sinxelo                    |
|:----------------------|:----------------------------------------------------------------------------|:-----------------------------------|
| `new Date()`          | Obtén a data e hora actual do sistema.                                      | `const d = new Date();`            |
| `str.split(sep)`      | Divide unha cadea nun array usando un separador.                            | `"Hola mundo".split(" ")`          |
| `str.length`          | Devolve o número de caracteres dunha cadea.                                 | `"universe".length`                |
| `str.substring(i, j)` | Extrae caracteres dunha cadea entre dous índices (o segundo non se inclúe). | `"Mozilla".substring(1, 3)`        |
| `date.getTime()`      | Obtén o timestamp en milisegundos desde o 1 de xaneiro de 1970.             | `new Date('2024-10-10').getTime()` |

</div>

## Actualización de documentos aniñados

Para actualizar elementos específicos dentro dun array de documentos aniñados en MongoDB emprégase o método `updateOne()`, que serve para modificar un único documento que cumpra cun criterio de filtro (por exemplo, `db.students.updateOne({_id: 4}, {$set: {...}})`), combinándoo co operador posicional `"array.$"`, o cal apunta automaticamente ao primeiro elemento coincidente do array sen necesidade de coñecer o seu índice numérico exacto (Exemplo: `db.students.updateOne({_id: 4, "grades.grade": 85}, {$set: {"grades.$.std": 6}})`).

## Aggregation Pipeline

O *framework* de agregación en MongoDB emprégase para procesar datos de múltiples documentos a través de diferentes etapas encadeadas nunha tubaxe (*pipeline*) para obter un resultado ou *output* determinado. A súa sintaxe básica é `db.collectionName.aggregate(pipeline, options)`, onde o *pipeline* consiste nun array que contén as distintas etapas sucesivas (como obxectos con operadores do tipo `$match`, `$group` ou `$sort`) polas que van pasando os documentos de entrada de forma secuencial para seren filtrados, calculados e transformados paso a paso.

### Táboa de estrutura e funcións

<div class="table-scroll" markdown="1">

| Etapa / Operador | Que fai?                                                          | Exemplo sinxelo                                                                      |
|:-----------------|:------------------------------------------------------------------|:-------------------------------------------------------------------------------------|
| `$match`         | Filtra documentos (similar a `find()`).                           | `{ $match: { city: "Lisboa" } }`                                                     |
| `$group`         | Agrupa documentos por unha chave e realiza agregacións.           | `{ $group: { _id: "$university", total: { $sum: "$vagas" } } }`                      |
| `$sort`          | Ordena os resultados de forma ascendente (1) ou descendente (-1). | `{ $sort: { vagas: -1 } }`                                                           |
| `$project`       | Especifica os campos a amosar ou ocultar na saída.                | `{ $project: { _id: 0, name: 1 } }`                                                  |
| `$addFields`     | Engade novos campos ou atributos calculados ao documento.         | `{ $addFields: { status: "Active" } }`                                               |
| `$unwind`        | Desconstrói un array xerando un documento por cada elemento.      | `{ $unwind: "$students" }`                                                           |
| `$lookup`        | Realiza un *join* con outra colección da mesma BD.                | `{ $lookup: { from: "courses", localField: "name", foreignField: "uni", as: "c" } }` |
| `$out`           | Garda os resultados finais da pipeline nunha nova colección.      | `{ $out: "total_alunos" }`                                                           |

</div>

### Operadores de agrupamento de group

<div class="table-scroll" markdown="1">

| Acumulador      | Que fai?                                                       | Exemplo sinxelo                 |
|:----------------|:---------------------------------------------------------------|:--------------------------------|
| `$sum`          | Suma os valores especificados de todos os documentos do grupo. | `{ total: { $sum: "$vagas" } }` |
| `$max` / `$min` | Mostra o valor máximo ou mínimo dun campo dentro do grupo.     | `{ maior: { $max: "$vagas" } }` |
| `$count`        | Calcula a cantidade total de documentos nun determinado grupo. | `{ num: { $count: {} } }`       |
| `$push`         | Engade valores a un array dentro do documento resultante.      | `{ lista: { $push: "$name" } }` |
| `$avg`          | Calcula o valor medio dun campo nun grupo de documentos.       | `{ media: { $avg: "$vagas" } }` |

</div>

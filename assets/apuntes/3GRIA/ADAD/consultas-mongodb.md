---
layout: new_apuntamentos
title: "Introdución ás consultas en MongoDB"
subject: "Almacenamento de Datos en Ambientes Descentralizados (Bases de Datos NoSQL)"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/consultas-mongodb.pdf"
---

## Que son o CRUD e o IFUR?

O acrónimo **CRUD** fai referencia ás catro operacións básicas que se poden realizar sobre os documentos nunha base de datos: **Create** (Crear), **Read** (Ler), **Update** (Actualizar) e **Delete** (Eliminar).

En MongoDB, tamén se coñece frecuentemente como **IFUR** (*Insert, Find, Update, Remove*).

**Características clave e estrutura xeral:**

-   **Creación automática de coleccións:** Se unha colección non existe cando se realiza unha operación de inserción, MongoDB créaa automaticamente.

-   **Identificador único (`_id`):** Non é necesario engadir o campo `_id` manualmente; MongoDB asígnao de forma automática e única a cada documento creado.

## Operacións de Creación (Create / Insert)

Se a colección non existe, MongoDB créaa de forma automática durante as operacións de inserción. Tampouco é necesario engadir o campo `_id`, xa que MongoDB asigna un identificador único de forma automática ao crear un documento.

<div class="table-scroll" markdown="1">

| Operación                 | Descrición                                                          | Exemplo                                                           |
|:--------------------------|:--------------------------------------------------------------------|:------------------------------------------------------------------|
| `insertOne(document)`     | Inserta un único documento na colección especificada.               | `db.users.insertOne({ name: "sue", age: 26, status: "pending" })` |
| `insertMany([documents])` | Inserta múltiples documentos nunha soa operación mediante un array. | `db.users.insertMany([{ name: "al" }, { name: "bob" }])`          |

</div>

## Operacións de Lectura (Read / Find)

**Subdocumentos aniñados:** Permite consultar campos internos usando a notación de punto para acceder a subdocumentos estruturados dentro doutros documentos (por exemplo: `db.users.find({ "access.group": "dev" })`).

**Proxección:** Especifica que campos retornar nunha consulta (1 para incluír, 0 para excluir). O campo `_id` inclúese por defecto a non ser que se indique explicitamente `_id: 0` (por exemplo: `db.users.find({ age: 18 }, { name: 1, _id: 0 })`).

<div class="table-scroll" markdown="1">

| Operación                 | Descrición                                                                      | Exemplo                                                                 |
|:--------------------------|:--------------------------------------------------------------------------------|:------------------------------------------------------------------------|
| `find(query, projection)` | Retorna un cursor con todos os documentos que coinciden cos criterios de busca. | `db.users.find({ age: { $gt: 18 } }, { name: 1, address: 1 }).limit(5)` |
| `findOne(query)`          | Retorna unicamente o primeiro documento que coincide co criterio especificado.  | `db.users.findOne({ name: "Joao" })`                                    |

</div>

## Operadores de Consulta (Query Operators)

### Operadores Lóxicos e de Comparación

<div class="table-scroll" markdown="1">

| Operador                      | Descrición e Exemplo                                                                                                               |
|:------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------|
| `$and`, `$or`, `$not`, `$nor` | Combinan condicións lóxicas entre múltiples cláusulas. `db.col.find({ $and: [{preco: 5}, {quantidade: {$gt: 1}}] })`               |
| `$eq`, `$ne`                  | Coincide con valores iguais ou non iguais a un especificado. `db.col.find({ age: { $ne: 18 } })`                                   |
| `$gt`, `$gte`, `$lt`, `$lte`  | Compara valores maiores, maiores/iguais, menores ou menores/iguais. `db.col.find({ age: { $gt: 18 } })`                            |
| `$in`, `$nin`                 | Coincide con calquera (`$in`) ou ningún (`$nin`) dos valores dun array. `db.col.find({ preco: { $exists: true, $nin: [5, 15] } })` |
| `$exists`, `$type`            | Comproba se un campo existe ou se é dun tipo concreto. `db.col.find({ preco: { $exists: true } })`                                 |
| `$regex`                      | Selecciona documentos cuxos valores coinciden cunha expresión regular. `db.col.find({ nome: { $regex: 'abc' } })`                  |

</div>

## Modificadores de Cursor e Iteración JavaScript

<div class="table-scroll" markdown="1">

| Método / Función | Descrición e Exemplo                                                                                                                                                    |
|:-----------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `forEach()`      | Executa unha función JavaScript personalizada para cada documento do cursor. `db.users.find().forEach(function(u) { print("User: " + u.name); })`                       |
| `count()`        | Conta a cantidade total de documentos obtidos nunha consulta. Está obsoleto: nas versións actuais recoméndase `countDocuments()`. `db.client.find({ age: 20 }).count()` |
| `limit(n)`       | Limita o número máximo de documentos que devolve a consulta a n. `db.client.find({ age: 20 }).limit(1)`                                                                 |
| `sort(ord)`      | Ordena os resultados (1: ascendente, -1: descendente). `db.client.find().sort({ first_name: 1 })`                                                                       |
| Encadeamento     | Permite combinar varios métodos nunha mesma consulta. `db.client.find().sort({ name: 1 }).limit(5)`                                                                     |

</div>

## Operacións de Actualización (Update) e Eliminación (Delete)

<div class="table-scroll" markdown="1">

| Operación                    | Descrición e Exemplos                                                                                                                                                                                      |
|:-----------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `updateOne()` `updateMany()` | Modifican un ou múltiples documentos que coincidan co filtro de selección, empregando operadores de actualización como `$set`. `db.users.updateMany({ age: { $lt: 18 } }, { $set: { status: "reject" } })` |
| `deleteOne()` `deleteMany()` | Eliminan un ou múltiples documentos dunha colección baseándose nun criterio de filtro específico. `db.users.deleteMany({ status: "reject" })`                                                              |

</div>

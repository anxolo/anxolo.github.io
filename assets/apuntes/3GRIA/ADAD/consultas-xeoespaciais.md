---
layout: new_apuntamentos
title: "Consultas xeoespaciais en MongoDB"
subject: "Almacenamento de Datos en Ambientes Descentralizados (Bases de Datos NoSQL)"
erasmus: true
lang: gl
use_math: true
pdf: "pdf/consultas-xeoespaciais.pdf"
---

## Datos xeoespaciais en MongoDB

### Concepto e tipos de índices xeoespaciais

Os **datos xeoespaciais** representan unha localización xeográfica na superficie da Terra ou datos nun plano (salas de cinema, fronteiras de países, rutas de paseos en bicicleta, puntos nun gráfico). MongoDB permite consultar documentos a través da súa localización xeográfica e soporta dous tipos de índices xeoespaciais:

-   **2d Index:**

    -   Permite buscas nun plano (2D).

    -   Almacena as coordenadas nun array `[<longitude>, <latitude>]`.

-   **2dsphere Index:**

    -   Permite buscas tendo en conta a curvatura da Terra.

    -   Utiliza obxectos **GeoJSON** para as localizacións.

    -   Axeitado para sistemas de posicionamento global (GPS).

<div class="table-scroll" markdown="1">

|                          | 2d                        | 2dsphere       |
|:-------------------------|:--------------------------|:---------------|
| Formato de almacenamento | *Legacy Coordinate Pairs* | GeoJSON        |
| Xeometría de cálculo     | Plano                     | Esfera (Terra) |
| Estrutura do campo       | Array                     | Obxecto        |

</div>

*Comparación entre índices 2d e 2dsphere*

### Almacenamento de datos xeoespaciais

**Legacy Coordinate Pairs (2d index).** Almacena a localización en pares de coordenadas para calcular distancias, gardadas nun array:

```javascript
<field>: [ <x>, <y> ]
<field>: [ <longitude>, <latitude> ]
```

**GeoJSON (2dsphere index).** Os cálculos fanse considerando unha esfera (a Terra) e as coordenadas gárdanse nun obxecto:

```javascript
<field>: { type: <GeoJSON type>, coordinates: <coordinate> }

location: {
    type: "Point",
    coordinates: [-9.382832545762383, 38.80198903094742]
}
```

**Atención:** a orde das coordenadas é sempre **\[lonxitude, latitude\]**, ao revés do que se adoita escribir en mapas.

### Tipos de datos GeoJSON

-   **Point:** punto xeográfico definido pola lonxitude e latitude. Úsase para representar puntos de referencia.

-   **LineString:** conxunto de puntos que forman unha liña. Úsase para representar rutas ou camiños.

-   **Polygon:** forma xeométrica que define unha rexión (límites de cidades, de terreos, etc.). O primeiro e o último punto deben coincidir para pechar o polígono.

```javascript
db.Landmarks.insertOne({
    name: "ISCTE-Sintra",
    location: { type: "Point",
                coordinates: [-9.382832545762383, 38.80198903094742] }
});

db.Trails.insertOne({
    name: "Hiking Trail",
    path: { type: "LineString",
            coordinates: [[-121.0, 37.0], [-122.0, 38.0]] }
});

db.Parks.insertOne({
    name: "Central Park",
    boundary: { type: "Polygon",
                coordinates: [ [ [0, 0], [3, 6], [6, 1], [0, 0] ] ] }
});
```

<figure>
  <img src="img/poligono.svg" alt="Polígono definido polos puntos (1,2), (4,4), (6,3), (5,1) e pechado en (1,2)" width="440" height="330" loading="lazy">
  <figcaption>Polígono definido polos puntos (1,2), (4,4), (6,3), (5,1) e pechado en
(1,2)</figcaption>
</figure>

### Creación de índices 2d e 2dsphere

A creación do índice permite usar consultas xeoespaciais, mellora o rendemento e é necesaria para empregar os operadores xeoespaciais específicos de MongoDB. Os operadores `$near` e `$nearSphere` esixen índice xeoespacial; `$geoWithin` e `$geoIntersects` poden executarse sen el, pero van moito máis rápido con índice.

```javascript
db.collection.createIndex({ <location field> : "2d" })
db.collection.createIndex({ <location field> : "2dsphere" })
```

### Consultas xeoespaciais: operadores

#### Visión xeral

<div class="table-scroll" markdown="1">

| Operador         | Que fai                                                                               | Índice       |
|:-----------------|:--------------------------------------------------------------------------------------|:-------------|
| `$geoIntersects` | Documentos cuxa xeometría **intersecta** unha rexión GeoJSON (tocar ou cruzar abonda) | 2dsphere     |
| `$geoWithin`     | Documentos **completamente dentro** dunha rexión GeoJSON ou dun círculo               | 2d, 2dsphere |
| `$near`          | Documentos **próximos** a un punto, ordenados do máis preto ao máis lonxe             | 2d, 2dsphere |
| `$nearSphere`    | Como `$near`, pero calculando distancias sobre unha esfera                            | 2d, 2dsphere |

</div>

*Operadores de consulta xeoespaciais de MongoDB*

**`$geometry`** indica o tipo de obxecto xeométrico (*Point*, *Polygon*, *LineString*) usado para facer a busca. Todas as consultas seguen a forma:

```javascript
db.collection.find({
    <location field>: { <operador>: { <xeometría ou parámetros> } }
})
```

#### Operador geoIntersects

Selecciona documentos que intersectan unha rexión GeoJSON (só 2dsphere). Serve, por exemplo, para atopar as rutas (*LineString*) que cruzan unha zona.

```javascript
db.collection.find({
    location: {
        $geoIntersects: {
            $geometry: {
                type: "Polygon",
                coordinates: [ [ [1, 2], [4, 4], [6, 3], [5, 1], [1, 2] ] ]
            }
        }
    }
})
```

#### Operador geoWithin

Selecciona documentos que están **completamente dentro** dunha rexión. A rexión pode ser un polígono GeoJSON (`$geometry`) ou un círculo (`$center`, `$centerSphere`) co formato `[[coordenadaX, coordenadaY], radio]`.

```javascript
// Dentro dun polígono
db.collection.find({
    location: { $geoWithin: { $geometry: {
        type: "Polygon",
        coordinates: [ [ [1, 2], [4, 4], [6, 3], [5, 1], [1, 2] ] ]
    } } }
})

// Dentro dun círculo (plano)
db.collection.find({
    location: { $geoWithin: { $center: [ [-74, 40.74], 10 ] } }
});

// Dentro dun círculo sobre a esfera (radio en radiáns)
db.collection.find({
    location: { $geoWithin: { $centerSphere: [ [-74, 40.74], 5 / 6371 ] } }
});
```

#### Operador near

Selecciona documentos próximos a un punto e devolve os resultados **ordenados por distancia**, do máis preto ao máis lonxe. `$minDistance` e `$maxDistance` son opcionais.

```javascript
db.collection.find({
    location: {
        $near: {
            $geometry: { type: "Point", coordinates: [-68, 35] },
            $minDistance: 500,
            $maxDistance: 2000
        }
    }
})
```

#### Operador nearSphere

Mesma idea que `$near`, con distancias calculadas sobre a esfera.

```javascript
db.collection.find({
    location: {
        $nearSphere: {
            $geometry: { type: "Point", coordinates: [-73.985, 40.758] },
            $maxDistance: 2000
        }
    }
})
```

#### Unidades da distancia

A unidade depende do operador e do formato da localización. É a fonte de erros máis habitual:

<div class="table-scroll" markdown="1">

| Caso                                              | Unidade                                             |
|:--------------------------------------------------|:----------------------------------------------------|
| `$near` / `$nearSphere` con `$geometry` (GeoJSON) | Metros                                              |
| `$near` con par legacy `[x, y]`                   | Unidades das coordenadas (2d) ou radiáns (2dsphere) |
| `$nearSphere` con par legacy `[x, y]`             | Radiáns                                             |
| `$center`                                         | Unidades das coordenadas (plano)                    |
| `$centerSphere`                                   | Radiáns                                             |

</div>

*Unidades de distancia segundo o operador*

Para converter quilómetros a radiáns divídense entre o raio da Terra: $$1\,\text{km} = 1/6371$$ radiáns (6371 km é o raio da Terra), polo que $$5\,\text{km} = 5/6371$$ radiáns.

#### Cal escoller?

-   **Dentro de** unha rexión ou círculo $$\rightarrow$$ `$geoWithin` (non ordena).

-   **Toca ou cruza** unha rexión (rutas, límites) $$\rightarrow$$ `$geoIntersects`.

-   **Os máis próximos a un punto**, con orde $$\rightarrow$$ `$near` / `$nearSphere`.

-   Datos en GPS (lonxitude/latitude reais) $$\rightarrow$$ **2dsphere** con GeoJSON.

### Exercicios resoltos

Colección de puntos de interese de Nova York (documentos con `name` e `location` de tipo *Point*): Central Park, Times Square, Empire State Building, Statue of Liberty e Brooklyn Bridge. Primeiro créase o índice, necesario para os exercicios 2, 3 e 4:

```javascript
db.collection.createIndex({ location: "2dsphere" })
```

1.  Devolver a latitude e lonxitude de *Times Square*. Resultado: `[-73.985, 40.758]` (lonxitude, latitude).

    ```javascript
    db.collection.find(
        { name: "Times Square" },
        { _id: 0, "location.coordinates": 1 }
    )
    ```

2.  Puntos de interese dentro dun círculo de **5 km** centrado en `[-74.011, 40.703]`. Resultado: Brooklyn Bridge (1,3 km) e Statue of Liberty (3,2 km); o Empire State queda xusto fóra (5,5 km).

    ```javascript
    db.collection.find({
        location: { $geoWithin: {
            $centerSphere: [ [-74.011, 40.703], 5 / 6371 ]
        } }
    })
    ```

3.  Puntos de interese a menos de **5000 metros** de `[-74.005, 40.712]`. Resultado, por orde de distancia: Brooklyn Bridge (1,0 km), Statue of Liberty (4,2 km) e Empire State Building (4,3 km).

    ```javascript
    db.collection.find({
        location: { $near: {
            $geometry: { type: "Point", coordinates: [-74.005, 40.712] },
            $maxDistance: 5000
        } }
    })
    ```

4.  Puntos de interese dentro da área delimitada polos puntos `[-74.011, 40.703]`, `[-73.985, 40.703]`, `[-73.985, 40.758]`, `[-74.011, 40.758]` e `[-74.011, 40.703]`. O Brooklyn Bridge queda claramente dentro; Times Square e Empire State teñen lonxitude $$-73.985$$, a do bordo leste do rectángulo, así que dependen de como se trate o bordo.

    ```javascript
    db.collection.find({
        location: { $geoWithin: { $geometry: {
            type: "Polygon",
            coordinates: [ [
                [-74.011, 40.703], [-73.985, 40.703], [-73.985, 40.758],
                [-74.011, 40.758], [-74.011, 40.703]
            ] ]
        } } }
    })
    ```

### Erros habituais

-   Escribir `[latitude, longitude]` en lugar de `[longitude, latitude]`.

-   Non pechar o polígono (o último punto debe repetir o primeiro).

-   Esquecer `createIndex` antes de usar `$near` ou `$nearSphere`.

-   Usar `$geoIntersects` cun índice 2d (só funciona con 2dsphere).

-   Dar o radio de `$centerSphere` en quilómetros en vez de radiáns.

## Arquitectura web e frontend

Unha aplicación web con MongoDB adoita ter tres capas: **MongoDB** (base de datos), un **servidor Node.js con Express.js** que intermedia, e os **clientes** (navegador, no ordenador ou no móbil), feitos por exemplo en React. Comunícanse en ambos os sentidos.

-   **HTML:** *markup language* que define a estrutura das páxinas. Elementos con *tag* inicial, contido e *tag* final (`<h1>`, `<p>`, `<div>`, `<ul>`/`<li>`, `<img>`, `<a href>`); os atributos (`class`, `id`, `style`, `href`, `src`) van na *tag* inicial como pares `name="value"`.

-   **CSS:** dá formato ao *layout* e a aparencia; é *cascading* (o estilo do pai aplícase aos fillos). Pode ser *inline*, *internal* (`<style>` no `<head>`) ou *external* (`<link rel="stylesheet">`).

-   **React:** biblioteca JavaScript para interfaces, feita de compoñentes (funcións que devolven *markup*). Datos con chaves `{ }`; listas con `map()` e `key` única; eventos con `onClick={handleClick}`; **props** para pasar datos de pai a fillo; **state** con `const [count, setCount] = useState(0)`, que provoca un *re-render* ao cambiar.

```javascript
import { useState } from 'react';

function MyButton() {
    const [count, setCount] = useState(0);
    function handleClick() { setCount(count + 1); }
    return <button onClick={handleClick}>Clicked {count} times</button>;
}
```

<figure>
  <img src="img/arquitectura-web.svg" alt="Arquitectura en tres capas: MongoDB, servidor Node.js/Express e clientes React" width="770" height="200" loading="lazy">
  <figcaption>Arquitectura en tres capas: MongoDB, servidor Node.js/Express e clientes
React</figcaption>
</figure>

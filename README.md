# Trabajo práctico 10 - Consultas de reservas paso a paso

Laura Ivanna Toloza

## 1. Punto de partida

Esta carpeta, `tp-10-salas-consultas-mongodb`, es una copia de la rama `main` del TP 09 (`tp-09-salas-crud-mongodb`), que quedó intacto. La copia se hizo con `git archive main`, así que no trae `.git`, `node_modules` ni `.env`. Después se ejecutó `npm ci` con el mismo `package.json` y `package-lock.json`, sin agregar ni actualizar dependencias. Por eso el manifiesto conserva el nombre `tp-07-salas-mongodb`, igual que en los TP anteriores.

En el TP 09 el listado de la API devolvía todas las reservas en un arreglo. En este TP se agregan **consultas** al listado, sin cambiar los documentos, en el orden de la consigna: **filtro, orden, páginas y selección de campos**. El CRUD completo, las vistas y `/estado` se conservan.

Consultar no es modificar: un filtro elige qué reservas se ven, un orden elige en qué secuencia y una página elige qué tramo. Una reserva que no aparece en un resultado sigue guardada.

## 2. Versiones

| Componente | Versión |
| --- | --- |
| Node.js | 22.13 o superior (probado con 24.11.1) |
| Express | 5.2.1 |
| Mongoose | 9.10.3 (exacta) |
| EJS / express-ejs-layouts / Morgan | 6.0.1 / 2.5.1 / 1.12.1 |
| ESLint / Prettier | 10.12.0 / 3.9.10 |

Se verifica con `npm ls express mongoose`. Se mantiene CommonJS. No se agregaron paquetes.

## 3. Instalación y preparación de Atlas

1. Se reutiliza el mismo clúster **Atlas Free (M0)**, el mismo usuario de base de datos y la misma IP autorizada en **Network Access**. No se creó otro clúster.
2. La base de este TP es **`reservas_salas_u10`**, colección **`reservas`**. No se crea desde el panel: aparece al guardar la primera reserva. Empezó **vacía**: la copia de la carpeta no copia datos, y las bases de los TP anteriores no se tocaron.

```bash
npm ci                                               # instala respetando el lockfile
npm run check                                        # format:check + ESLint
node --env-file=.env scripts/comprobar-conexion.js   # conecta y cierra; no crea nada
node --env-file=.env src/index.js                    # inicia el sitio y la API
```

Para detener el servidor: **Ctrl+C**. Deja de aceptar conexiones, espera las solicitudes activas y recién entonces cierra MongoDB.

## 4. Variables de entorno y DNS

En `.env.example` solo cambió el nombre de la base. Copiarlo como `.env` y reemplazar `USUARIO`, `CLAVE` y `HOST` por los datos reales (codificar los caracteres reservados de la contraseña, por ejemplo `@` → `%40`):

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u10?retryWrites=true&w=majority
```

`HOST` es un marcador: con la plantilla tal cual **no** se puede conectar. `.env` está en `.gitignore` y no se entrega.

**DNS:** se conserva la configuración de las unidades anteriores. `src/config/base-datos.js` no se modificó y, en la red usada, la resolución SRV funcionó sin cambios (`Conexión con MongoDB establecida.`). Si en otra red aparece `querySrv ECONNREFUSED`, la corrección acordada en clase es agregar en ese archivo, antes de conectar y una sola vez, `require("node:dns").setServers(["8.8.8.8", "1.1.1.1"])`, siempre que esos resolutores estén autorizados en la red.

## 5. Qué archivos cambiaron

```
tp-10-salas-consultas-mongodb/
  src/
    servicios/reservas-mongo.js  + consultar (filtro, orden, páginas y selección)
    controladores/reservas.js    listarApi revisa las opciones de la URL
    ...                          el resto (sin cambios)
  scripts/simular-fallo-servicio.js   el servicio falso suma consultar
  views/partials/pie.ejs         solo el texto del pie: "TP10 Consultas con MongoDB"
  postman/                       colección del TP 10, con respuestas guardadas
  evidencias/                    registro de las pruebas (registro-pruebas.txt)
```

No cambiaron el modelo, las rutas, los middleware de escritura, `app.js` ni `index.js`. No se agregó otra estructura de carpetas ni una validación genérica.

Recorrido de una consulta:

```
GET /api/reservas?sala=Sala%20Norte&orden=personas-asc&pagina=1&limite=2
  → rutas/reservas-api.js        reconoce GET / (sin middleware nuevo)
  → controladores/reservas.js    listarApi: revisa cada opción; si no sirve, 400 y se corta acá
  → servicios/reservas-mongo.js  consultar: arma filtro, orden y salto; cuenta y busca
  → MongoDB                      countDocuments y find con select, sort, skip y limit
  ← servicio                     { datos, pagina, limite, total, paginas }
  ← controlador                  200 y ese objeto en JSON
```

| Capa | Responsabilidad |
| --- | --- |
| Controlador (`listarApi`) | Lee `req.query`. Rechaza nombres desconocidos y valores inválidos con 400. Decide los valores por defecto. |
| Servicio (`consultar`) | Traduce las opciones a una consulta de MongoDB. No conoce `req`, `res` ni códigos HTTP. |
| Servicio (`listar`) | Sigue alimentando el HTML: arreglo completo, sin páginas. |
| Servicio (`contar`) | Sigue alimentando `/estado`: total global. |

## 6. Datos de ejercicio

Con la base vacía se crearon **seis reservas por POST separados** (registro, pasos 3 a 8), todas con `fecha: "2026-10-28"` y `turno: "Mañana"`. La fecha es ilustrativa. El estado queda `pendiente` sin enviarlo. No se agregaron semillas al arranque.

| estudiante | email | sala | personas | id |
| --- | --- | --- | --- | --- |
| Ana Ejemplo | ana@example.com | Sala Norte | 2 | `6af22ad6457484bf15b9987b` |
| Bruno Ejemplo | bruno@example.com | Sala Norte | 1 | `6af22ad6457484bf15b9987c` |
| Carla Ejemplo | carla@example.com | Sala Norte | 2 | `6af22ad6457484bf15b9987d` |
| Diego Ejemplo | diego@example.com | Sala Norte | 3 | `6af22ad6457484bf15b9987e` |
| Elena Ejemplo | elena@example.com | Sala Sur | 1 | `6af22ad6457484bf15b9987f` |
| Fabian Ejemplo | fabian@example.com | Sala Multimedia | 4 | `6af22ad6457484bf15b99880` |

Si los datos ya están cargados, **no repetir los POST**: cada uno crearía otra reserva. Si una escritura cambia la cantidad, registrar el nuevo total y no seguir esperando seis.

## 7. Contrato final de `GET /api/reservas`

### Opciones de la URL

| Parámetro | Valores admitidos | Si falta | Si está mal |
| --- | --- | --- | --- |
| `sala` | Un texto no vacío. Se compara por **igualdad exacta** después de `trim` | Sin filtro | 400 |
| `orden` | `estudiante`, `personas-asc` o `personas-desc` | `estudiante` | 400 |
| `pagina` | Entero de 1 a 1000 | 1 | 400 |
| `limite` | Entero de 1 a 20 | 2 | 400 |

Cualquier otro nombre (`select`, `campo`, `sala[$ne]`, `__proto__`...) responde **400**. Un parámetro repetido llega como arreglo y también responde **400**.

### Respuesta exitosa

Siempre `200` con este objeto, y únicamente estas cinco claves:

```json
{
  "datos": [
    {
      "id": "6af22ad6457484bf15b9987c",
      "estudiante": "Bruno Ejemplo",
      "email": "bruno@example.com",
      "sala": "Sala Norte",
      "fecha": "2026-10-28",
      "turno": "Mañana",
      "personas": 1,
      "estado": "pendiente"
    },
    {
      "id": "6af22ad6457484bf15b9987b",
      "estudiante": "Ana Ejemplo",
      "email": "ana@example.com",
      "sala": "Sala Norte",
      "fecha": "2026-10-28",
      "turno": "Mañana",
      "personas": 2,
      "estado": "pendiente"
    }
  ],
  "pagina": 1,
  "limite": 2,
  "total": 4,
  "paginas": 2
}
```

| Clave | Significado |
| --- | --- |
| `datos` | Las reservas públicas de esta página: `id` y los siete campos |
| `pagina` / `limite` | Los valores usados en esta consulta |
| `total` | Todas las coincidencias del filtro, no solo las de esta página |
| `paginas` | `Math.ceil(total / limite)` |

Sin coincidencias: `200` con `datos: []`, `total: 0` y `paginas: 0`. No es un 404: la consulta se resolvió bien y no hubo resultados. Una página fuera de resultados también es `200` con `datos: []`, y `pagina` **no se ajusta** a la última disponible.

### Rechazos

Todos son `400` en JSON, con un mensaje en `error`, y no llegan a la base:

| Causa | Mensaje |
| --- | --- |
| Nombre de parámetro desconocido | `Parámetro no permitido.` |
| `sala` vacía, solo espacios o repetida | `El texto de sala debe tener contenido.` |
| `orden` desconocido, vacío o repetido | `Orden no permitido.` |
| `pagina` repetida / `limite` repetido | `Enviar una sola página.` / `Enviar un solo límite.` |
| `pagina` fuera de lo acordado | `La página debe ser un entero entre 1 y 1000.` |
| `limite` fuera de lo acordado | `El límite debe ser un entero entre 1 y 20.` |

### Lo que no cambia

| Dirección | Resultado |
| --- | --- |
| `GET /api/reservas/:id` | La reserva sola, sin envoltorio; 400 con ID mal formado; 404 si no existe |
| `POST /api/reservas` | 201, la reserva y `Location` |
| `PUT` / `PATCH /api/reservas/:id` | 200 y la reserva; 400 si la entrada no sirve; 404 si no existe |
| `DELETE /api/reservas/:id` | 204 sin cuerpo; 404 si no existe |
| `GET /reservas` | HTML con **todas** las reservas, sin páginas |
| `POST /reservas` | Válido: 302 a `/reservas`. Inválido: 400 y conserva los valores |
| `GET /estado` | JSON con el **total global** de reservas |

## 8. Cómo se resolvió, paso a paso

Cada paso amplió los dos mismos archivos y se probó contra Atlas antes de pasar al siguiente (registro, secciones B a E).

### Paso 1: filtrar por sala

`consultar` empieza con `filtro = {}` y solo si llegó sala agrega `filtro.sala = sala.trim()`. **No se usa `find(req.query)`**: el cliente manda datos, nunca una consulta. Como el filtro es igualdad exacta, `sala=Norte` no encuentra nada.

Antes de consultar, `listarApi` compara cada nombre recibido con la lista de permitidos. Esa lista cierra el paso a operadores como `sala[$ne]`: como ese nombre no está en la lista, responde 400.

### Paso 2: agregar el orden

El cliente elige un **nombre** y el servidor lo traduce con `if` a un objeto de `sort`. El texto del cliente nunca llega a `sort`.

| `orden` | Objeto de sort |
| --- | --- |
| `estudiante` | `{ estudiante: 1, _id: 1 }` |
| `personas-asc` | `{ personas: 1, _id: 1 }` |
| `personas-desc` | `{ personas: -1, _id: 1 }` |

`_id: 1` es el **desempate**: Ana y Carla tienen 2 personas y, sin un criterio único, MongoDB podría devolverlas en cualquier orden. Con páginas eso es un error real, porque una reserva podría repetirse o perderse entre una página y otra.

### Paso 3: agregar páginas

La URL transporta texto. `listarApi` primero exige un único texto por parámetro, después convierte con `Number` y al final comprueba `Number.isInteger` y el rango, con `if` explícitos. Convertir no alcanza: sin esas comprobaciones un `pagina=-1` daría un salto negativo.

En el servicio, `salto = (pagina - 1) * limite`. Con `limite` 2: la página 1 saltea 0, la 2 saltea 2 y la 3 saltea 4. Se cuenta con `countDocuments(filtro)` y se busca con **ese mismo filtro**, encadenando `sort`, `skip`, `limit` y `lean`. Si contáramos con otro filtro, `total` y `datos` dejarían de corresponder.

La API cambia de arreglo a objeto porque el cliente necesita saber cuánto hay en total. El HTML sigue recibiendo su arreglo, porque usa `listar`.

**Detalle observado:** `Number` también interpreta notaciones como `1e2` (100). Esa entrada pasa las comprobaciones porque es un entero dentro del rango, y responde con `pagina: 100` (registro, paso 97). Se mantuvo así porque la consigna define esa validación y no agrega riesgo: el rango se comprueba igual.

### Paso 4: elegir los campos de la consulta

`consultar` pide a MongoDB solo lo necesario con `select("estudiante email sala fecha turno personas estado")`. `_id` viene incluido por defecto y se necesita: `representarReserva` construye `id` a partir de él.

Esto **no borra otros campos ni reemplaza permisos**. Quien decide qué se expone sigue siendo `representarReserva`. En la evidencia (registro, sección K) se ve la proyección que llega a MongoDB y que el documento guardado conserva `__v`, aunque no se pida ni se muestre. El cliente no puede elegir campos: `select=email` responde 400.

## 9. Solicitudes en Postman

Importar `postman/tp-10-reservas.postman_collection.json` (**File → Import**). Es la colección **TP 10 - Reservas**: 40 solicitudes en 8 carpetas, cada una con sus pruebas y con **la respuesta real guardada** como ejemplo.

- `baseUrl` vale `http://localhost:3000`.
- `idAna` a `idFabian` ya tienen los seis IDs de la base cargada.
- Con otra base, enviar **una sola vez** la carpeta 1: las variables se actualizan solas. Con datos ya cargados, **no enviar la carpeta 1**.
- Enviar de a una con **Send**, en orden.

En los GET: **Body none**, y en **Params** usar las columnas Key y Value, marcando solo las filas necesarias. Respetar espacios y acentos y comprobar la URL que genera Postman (`Sala Norte` viaja como `Sala%20Norte`).

Consulta principal, a `http://localhost:3000/api/reservas`:

| Key | Value |
| --- | --- |
| `sala` | `Sala Norte` |
| `orden` | `personas-asc` |
| `pagina` | `1` |
| `limite` | `2` |

Respuesta: 200, dos reservas (Bruno 1 y Ana 2), `total` 4, `paginas` 2. Cambiando solo `pagina` a 2: Carla 2 y Diego 3, con los mismos `total` y `paginas`.

| Caso | Resultado esperado |
| --- | --- |
| Sin Params activos | 2 reservas, `pagina` 1, `limite` 2, `total` 6, `paginas` 3 |
| Sala Norte, `pagina` 3, `limite` 2 | `datos` vacío, `total` 4, `paginas` 2, estado 200 |
| Sala inexistente | `datos` vacío, `total` 0, `paginas` 0, estado 200 |
| `pagina=0` o `pagina=1.5` | 400 |
| `limite=21` | 400 |
| Dos filas `pagina` activas | 400 |
| `sala` vacía o repetida | 400 |
| `orden=otro` o `select=email` | 400 |

La colección se ejecutó con Newman sobre las carpetas 2 a 8: **34 solicitudes, 94 aserciones, 0 fallas** (registro, sección M).

## 10. Matriz de resultados observados

Resultados del 09/11/2026 con el servidor local y la base `reservas_salas_u10`, que estaba **vacía** al comenzar. El registro completo está en [`evidencias/registro-pruebas.txt`](evidencias/registro-pruebas.txt): cada paso numerado muestra la URL, el estado, la respuesta y la comparación con lo esperado. Las secciones B a E corresponden a cada etapa; las F a J, al código final.

| Caso | Esperado | Observado | Registro |
| --- | --- | --- | --- |
| Base nueva | Vacía | 200, `[]`; `/estado` 0 | pasos 1-2 |
| Seis POST separados | 201, `Location`, pendiente | Los seis correctos | pasos 3-8 |
| Seis GET individuales | 200, mismo recurso | Los seis correctos | pasos 9-14 |
| Etapa 1: sin Params | Arreglo de seis | 200, seis | paso 16 |
| Etapa 1: `sala=Sala Norte` | Arreglo de cuatro | 200, cuatro, todas de Sala Norte | paso 17 |
| Etapa 1: sala inexistente | 200, `[]` | 200, `[]` | paso 20 |
| Sala con espacios alrededor | Recorta | 200, cuatro | paso 21 |
| `sala=Norte` | Igualdad exacta, sin fragmentos | 200, `[]` | paso 22 |
| Sala vacía, con espacios o repetida | 400 | 400 en los tres | pasos 23-25 |
| Reserva fuera del filtro | Sigue guardada | GET de Elena 200 | paso 28 |
| `personas-asc` en Sala Norte | 1, 2, 2, 3 | 1, 2, 2, 3 | paso 30 |
| `personas-desc` en Sala Norte | 3, 2, 2, 1; mismos IDs | 3, 2, 2, 1; mismos IDs; empate por `_id` | paso 31 |
| Sin orden | Por estudiante | Igual que `orden=estudiante` | pasos 32-33 |
| `orden` otro, vacío, `constructor` o repetido | 400 | 400 en los cuatro | pasos 34-37 |
| Principal, página 1 | Dos reservas, total 4, paginas 2 | Bruno 1 y Ana 2; total 4; paginas 2 | paso 71 |
| Principal, página 2 | Otras dos, mismos metadatos | Carla 2 y Diego 3; sin repetir IDs | paso 72 |
| Sin Params activos | 2, pagina 1, limite 2, total 6, paginas 3 | Coincide; solo las cinco claves | paso 73 |
| Sala Norte, página 3 | Vacío, total 4, paginas 2, 200 | Coincide; `pagina` queda en 3 | paso 74 |
| Sala inexistente | Vacío, total 0, paginas 0, 200 | Coincide | paso 75 |
| `pagina=0` y `pagina=1.5` | 400 | 400 y 400 | pasos 76-77 |
| `limite=21` | 400 | 400 | paso 78 |
| Dos filas `pagina` / `limite` | 400 | 400 y 400 | pasos 79-80 |
| Sala vacía / repetida | 400 | 400 y 400 | pasos 81-82 |
| `orden=otro` / `select=email` | 400 | 400 y 400 | pasos 83-84 |
| `pagina` -1, 1001, `abc`, vacía | 400 | 400 en los cuatro | pasos 85-88 |
| `limite` 0, 2.5, vacío | 400 | 400 en los tres | pasos 89-91 |
| Topes `pagina` 1000, `limite` 20 | Aceptados | 200, `datos` vacío | paso 92 |
| Recorrido de las tres páginas | Seis, sin repetir | Seis IDs distintos | pasos 94-96 |
| `sala[$ne]=x` y `__proto__=x` | 400 | 400 y 400 | pasos 98-99 |
| Consultas y rechazos | No escriben | Foto idéntica antes y después | sección G |
| Campos de cada reserva | `id` y siete campos; sin `_id` ni `__v` | Coincide | paso 68 |
| Proyección en MongoDB | Solo los siete campos | `projection` con los siete; `__v` sigue guardado | sección K |
| POST de ejercicio | 201; total registra el cambio | 201; total 7 | pasos 100-101 |
| PUT y PATCH heredados | 200 y valores nuevos | Correctos; los rechazos no modifican | pasos 102-106 |
| DELETE heredado | 204; luego 404; vuelve a seis | 204 sin cuerpo; 404; total 6 | pasos 107-110 |
| GET individual | Sin envoltorio | Reserva sola | paso 65 |
| Inicio, CSS, formulario, detalle | 200 | 200 en los cuatro | pasos 111-115 |
| Rutas inexistentes | 404 HTML y JSON | Coincide | pasos 116-117 |
| Listado HTML | Las seis, sin páginas | Muestra las seis | paso 113 |
| Formulario inválido | 400, conserva valores | 400, conserva valores, no escribe | pasos 118-119 |
| Formulario válido | 302 a `/reservas` | 302; total 7 | pasos 120-121 |
| `/estado` | Total global | 7 con la de ejercicio; 6 al eliminarla | pasos 122-124 |
| Reservas iniciales al terminar | Intactas | Idénticas a la foto inicial | sección I |
| Reinicio | Mismo ID, sin duplicar | 200; las mismas seis; total 6 | pasos 125-128 |
| Fallo inesperado simulado | 500 sin detalles | 500 en las ocho rutas, sin detalles internos | sección L |

## 11. Prueba de persistencia y reinicio

1. Con las consultas ya verificadas, se guardó una foto de las seis reservas.
2. Se detuvo el servidor con el mismo manejador que dispara Ctrl+C: `Cerrando el servidor...` → `Conexión con MongoDB cerrada.`, código 0.
3. Se volvió a iniciar con el mismo comando y la misma base.
4. **Sin repetir ningún POST**, se consultó el mismo ID, el listado, `/estado` y una consulta paginada.

| Paso | Observado |
| --- | --- |
| Mismo ID (`6af22ad6457484bf15b9987b`) | 200, misma reserva (paso 125) |
| Listado tras reiniciar | Las mismas seis, idénticas a la foto, `total` 6 (paso 126) |
| `/estado` | 6 (paso 127) |
| Sala Norte, `personas-asc`, página 2 | `total` 4, `paginas` 2, personas 2 y 3 (paso 128) |

Las reservas están en Atlas: no dependen del proceso. Las pruebas de escritura usaron reservas de ejercicio que se eliminaron al terminar, así que la base quedó con las seis iniciales.

## 12. Comparación con el TP 09

| Aspecto | TP 09 | TP 10 |
| --- | --- | --- |
| Base | `reservas_salas_u9` | `reservas_salas_u10` (vacía al empezar) |
| Respuesta de `GET /api/reservas` | Arreglo | Objeto `{ datos, pagina, limite, total, paginas }` |
| Filtro | Solo `sala`, validado en el servicio | `sala`, validado en `listarApi` antes de consultar |
| Parámetros desconocidos | Se ignoraban | 400 |
| Orden | Sin definir | Tres opciones cerradas, con desempate por `_id` |
| Páginas | No había | `pagina` y `limite` con valores por defecto y rangos |
| Campos pedidos a MongoDB | Todos | Los siete públicos, con `select` |
| HTML y `/estado` | `listar` y `contar` | Sin cambios |

## 13. Decisión de diseño: salas y reservas

Si incorporáramos información de las salas, una **sala** se describiría con su nombre, capacidad, ubicación y equipamiento; una **reserva** seguiría describiéndose con quién reserva (estudiante y email), cuándo (fecha y turno), cuántas personas van y su estado. Tendría sentido una **referencia** (`salaId`) porque muchas reservas comparten la misma sala y sus datos cambian por su cuenta: si cambia la capacidad o el equipamiento, se corrige en un solo documento y no en cada reserva. Los **datos embebidos** servirían para lo que pertenece a esa reserva o conviene conservar tal como estaba al reservar, por ejemplo una copia del nombre de la sala para mostrar el listado sin otra consulta, a cambio de aceptar que esa copia se puede desactualizar. Mi propuesta inicial sería una referencia a la sala, y embeber a lo sumo su nombre. Queda como justificación: no se implementa otro modelo ni `populate`.

## 14. Errores

- Los rechazos de consulta los resuelve `listarApi` con `return res.status(400).json(...)`: al cortar ahí, el servicio y la base no se enteran.
- Los controladores son `async` y **esperan** al servicio. Con Express 5, un rechazo de esa promesa llega solo al middleware de errores, que responde 500 con un mensaje genérico.
- `node scripts/simular-fallo-servicio.js` crea la app con un servicio cuyas operaciones fallan, incluida `consultar`, sin tocar Atlas. Salida obtenida en el registro, sección L.

## 15. Alcance y datos sensibles

No se agregaron autenticación, paquetes nuevos, búsqueda aproximada, operadores libres, orden dinámico, metadatos adicionales ni paginación en el HTML, porque la consigna no los pide.

El repositorio no incluye `.env`, contraseñas, la URI real, `node_modules` ni datos personales reales: `.env` y `node_modules/` están en `.gitignore`, `.env.example` solo tiene marcadores y las reservas de prueba usan datos ficticios (`@example.com`). El registro de pruebas y la colección Postman no contienen la URI ni credenciales. Este servidor es un ejercicio de aprendizaje, sin autenticación, por lo que no se publica en Internet.

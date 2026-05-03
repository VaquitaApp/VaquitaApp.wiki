## Jest
Framework principal para todas las pruebas (unitarias e integración).

- Soporta mocks (`jest.mock()`)
- Assertions ricas
- Ejecución serial con `--runInBand`
- Se ejecuta con:

```bash
npm test
```

---

## Supertest
Permite realizar peticiones HTTP contra Express sin levantar un servidor real.

- Prueba el flujo completo:

```
request → middleware → route → model → response
```

---

## mongodb-memory-server
Crea instancias MongoDB efímeras en memoria por suite de tests.

- Aislamiento total entre tests
- Limpieza después de cada test:

```js
afterEach(async () => {
  await db.clear();
});
```

- Configuración recomendada:

```bash
MONGOMS_VERSION=7.0.3
```

---

## Mongoose
Las validaciones de esquema se prueban automáticamente en tests unitarios.

- Validaciones:
  - `required`
  - `enum`
  - `min`

- Hooks verificados:
  - `pre-save` (bcrypt)
  - Normalización (`lowercase email`)

- Ejemplos:
  - `User.test.js`
  - `Fund.test.js`

---

## Nodemailer + Mailpit

### En tests
El envío de emails se mockea:

```js
jest.mock('nodemailer');
```

### En desarrollo
Se utiliza Mailpit para capturar emails:

- URL: http://localhost:8025
- Permite verificación manual

---

## Express
Arquitectura separada para facilitar testing:

- `app.js`: define la app (sin `listen`)
- `server.js`: inicia el servidor (`listen`)

Esto permite que Supertest importe la app sin conflictos de puertos.
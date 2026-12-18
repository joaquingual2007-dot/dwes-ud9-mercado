# Respuestas · UD9 Mercado del Gremio

## Paso 3 · Modos de fetch

1. **Con `FETCH_NUM`, ¿qué índice tiene la primera columna? El temario dice `$row[1]`: ¿es correcto?**

   No es correcto. En PHP los arrays indexados numéricamente empiezan en `0`, por lo que con `PDO::FETCH_NUM` la primera columna tiene el índice **`0`** (`$row[0]`), la segunda el índice `1` (`$row[1]`), y así sucesivamente.

2. **¿Qué modo usarías para rellenar un `<select>` con `id` y `nombre`?**

   Usaría **`PDO::FETCH_KEY_PAIR`** junto con `fetchAll(PDO::FETCH_KEY_PAIR)` sobre una consulta de dos columnas (`SELECT id, nombre FROM ...`). Devuelve un array asociativo `[id => nombre]` listo para recorrer con `foreach ($filas as $id => $nombre)` y generar cada `<option>`.

---

## Paso 5 · Inyección SQL y login seguro

En el login inseguro de la izquierda (`loginInseguro()`), los datos del formulario se concatenan directamente dentro de la cadena SQL:

```sql
SELECT id, usuario FROM legado_usuarios
 WHERE usuario = '$usuario' AND password = '$clave'
```

- **Ataque 1 — Usuario `admin' -- ` (con espacio al final) y cualquier contraseña:**

  El SQL que llega a MySQL es:

  ```sql
  SELECT id, usuario FROM legado_usuarios
   WHERE usuario = 'admin' -- ' AND password = '...'
  ```

  La comilla simple cierra la cadena de `usuario` justo después de `admin` y `-- ` (seguido de un espacio, sintaxis de comentario en MySQL) comenta el resto de la consulta, anulando por completo la comprobación de la contraseña (`AND password = ...`). MySQL ejecuta únicamente `WHERE usuario = 'admin'` y deja entrar sin saber la clave.

- **Ataque 2 — Contraseña `' OR '1'='1`:**

  El SQL que llega a MySQL es:

  ```sql
  SELECT id, usuario FROM legado_usuarios
   WHERE usuario = '...' AND password = '' OR '1'='1'
  ```

  Como `AND` tiene mayor precedencia que `OR`, la condición equivale a `(usuario = '...' AND password = '') OR ('1'='1')`. Al ser `'1'='1'` siempre verdadero, la cláusula `WHERE` se cumple y `fetch()` devuelve la primera fila de la tabla, concediendo acceso sin credenciales válidas.

- **Por qué no funciona en el login seguro (`AventureroModelo::login()`):**

  Al usar una sentencia preparada (`prepare()` + `execute([$usuario])`), el texto introducido viaja separado de la consulta SQL como un parámetro literal: MySQL busca un usuario cuyo nombre contenga literalmente esas comillas y guiones, sin interpretarlos como código SQL. Además, la contraseña nunca se compara en SQL, sino en PHP con `password_verify($clave, $fila['password_hash'])`.

---

## Paso 6 · La compra como transacción

- **¿Qué ha pasado en la prueba 3 (Marcar *Simular fallo* + *SIN transacción*)?**

  Sin transacción (`beginTransaction()`), cada consulta SQL se ejecuta en modo *autocommit*, es decir, queda confirmada de forma permanente nada más ejecutarse. El `UPDATE` que resta el oro a Lío Cuerdaplata se guarda inmediatamente en la base de datos y, cuando acto seguido salta la excepción del fallo simulado antes de descontar el stock, añadir el objeto al zurrón y registrar la compra, no existe ningún `rollBack()` que deshaga el cobro.

  Esto deja la base de datos en un **estado inconsistente**: el aventurero ha perdido su oro pero no ha recibido el objeto ni hay registro de la compra. Con una transacción (`beginTransaction()`, bloqueos `SELECT ... FOR UPDATE`, `commit()` al terminar las cuatro escrituras y `rollBack()` en el bloque `catch`), la operación es atómica: o se realizan las cuatro escrituras o no se aplica ninguna.

---

## Capturas de pantalla

- **Paso 1 · Conexión PDO (`01_conexion.php`):**

  ![Paso 1 · Conexión PDO en verde](capturas/01_conexion.png)

- **Paso 2 · Catálogo con filtros (`02_catalogo.php`):**

  ![Paso 2 · Catálogo con filtros y ordenación](capturas/02_catalogo.png)

- **Paso 4 · CRUD de objetos (`04_objetos.php` / `objeto_form.php`):**

  ![Paso 4 · Martillo escapado en el listado de objetos](capturas/04_crud_martillo.png)

  ![Paso 4 · Error de clave ajena al intentar borrar objeto con compras](capturas/04_crud.png)

  ![Paso 4 · Validación de nombre duplicado en formulario](capturas/04_crud_validacion.png)

- **Paso 5 · Inyección SQL y login seguro (`05_login.php`):**

  ![Paso 5 · Acceso correcto en login seguro](capturas/05_login_seguro.png)

  ![Paso 5 · Ataque de inyección SQL en login inseguro](capturas/05_login_ataque.png)

- **Paso 6 · Compra como transacción (`06_comprar.php`):**

  ![Paso 6 · Fallo simulado con transacción (ROLLBACK)](capturas/06_compra_rollback.png)

  ![Paso 6 · Fallo simulado sin transacción](capturas/06_compra_sin_tx.png)

- **Paso 7 · Importación CSV (`07_csv.php`):**

  ![Paso 7 · CSV con errores rechazado con ROLLBACK](capturas/07_csv_error.png)

  ![Paso 7 · Importación CSV correcta (3 nuevos y 2 actualizados)](capturas/07_csv_ok.png)

---

## Reflexión final

Lo que más cuidado ha requerido ha sido coordinar las transacciones y sus comprobaciones tanto en `comprar()` como en `importarCsv()`: por un lado, recordar que dentro del `catch` hay que comprobar `inTransaction()` antes de hacer `rollBack()` y volver a lanzar la excepción (`throw $ex`) para que la página muestre el error; por otro, distinguir en `importarCsv()` el valor de `rowCount()` en `INSERT ... ON DUPLICATE KEY UPDATE` (`1` para insertado y `2` para actualizado), limpiar el BOM UTF-8 de la primera columna de la cabecera y validar todas las líneas antes de decidir entre `commit()` y `rollBack()`.

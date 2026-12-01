---
title: Unidad 1 · Implantación de SGBD
description: Arquitectura y elección de un SGBD, con evidencias de las prácticas de MariaDB, MySQL y phpMyAdmin.
---

<div class="unidad-cabecera" markdown>

**Bases de datos · Unidad 1**

# Implantación de SGBD

Cómo se almacenan, se consultan y se protegen los datos, cómo elegir un gestor y qué comprobé al utilizarlo en las prácticas.

<div class="unidad-accesos" markdown>

- [Conceptos](#que-es-un-sgbd)
- [Comparativa](#comparativa-de-gestores)
- [Prácticas](#trabajos-de-la-unidad)
- [Glosario](#glosario)

</div>
</div>

## Qué es un SGBD

Una **base de datos** reúne datos organizados, como los productos y las ventas de una tienda. Un **sistema gestor de bases de datos (SGBD)** es el software que permite definir su estructura, guardar y consultar registros, aplicar reglas y controlar quién puede acceder a cada parte.

Usaría un SGBD cuando varias personas o aplicaciones necesitan trabajar con los mismos datos, mantenerlos relacionados o tener permisos distintos. Por ejemplo, una tienda puede consultar su stock desde caja y registrar ventas sin que el personal tenga que saber en qué archivos guarda el gestor los registros.

**Servidor y cliente.** MariaDB y MySQL son gestores. phpMyAdmin, HeidiSQL y el cliente de consola se conectan al servidor y le envían las operaciones. Si el servicio está detenido, abrir el cliente no restablece la conexión.

## Arquitectura en tres niveles

<figure class="unidad-diagrama">
  <ol>
    <li><div><strong>Externo</strong><span>Qué ve cada usuario</span></div><p>En caja se consultan precios y existencias. En administración se consultan también los datos de proveedores.</p></li>
    <li><div><strong>Conceptual</strong><span>Cómo se organizan los datos</span></div><p>Productos, ventas y sus líneas, con relaciones y restricciones. Una línea de venta referencia un producto existente.</p></li>
    <li><div><strong>Interno</strong><span>Cómo se guardan y se localizan</span></div><p>El gestor organiza los archivos y puede usar un índice para buscar un producto por su código.</p></li>
  </ol>
  <figcaption>Los tres niveles de abstracción aplicados a la misma tienda.</figcaption>
</figure>

La **independencia física** permite cambiar cómo se almacenan o localizan los datos, por ejemplo, añadir un índice, sin modificar la consulta que usa la aplicación. La **independencia lógica** permite que ciertas modificaciones del esquema conceptual, como añadir un atributo, no obliguen a cambiar las vistas o aplicaciones que no lo utilizan.

## Componentes y operaciones

| Componente | Para qué sirve | Cuándo lo uso |
|---|---|---|
| Diccionario de datos | Guarda metadatos sobre tablas, columnas, tipos y restricciones. | Cuando necesito saber cómo está construida una tabla antes de modificarla. En MySQL puedo consultar `INFORMATION_SCHEMA`. |
| DDL · Definición de datos | Crea y modifica estructuras. Incluye `CREATE TABLE` y `ALTER TABLE`. | Al crear la tabla `empleados`, fijar los tipos de sus columnas o añadir una clave. |
| DML · Manipulación de datos | Cambia las filas con `INSERT`, `UPDATE` y `DELETE`. | Para añadir empleados, actualizar un salario o eliminar una fila de prueba. |
| Consulta | Recupera filas que cumplen un criterio con `SELECT`. | Para mostrar los empleados con salario superior a 1.500. |
| Control de acceso | Concede y retira privilegios con `GRANT` y `REVOKE`. | Cuando una cuenta debe consultar productos y otra puede modificar ciertos datos. |

SQL reúne estas operaciones en los gestores relacionales. La tabla distingue la consulta de los cambios en las filas. El manual de MySQL agrupa `SELECT` dentro de DML. [Sentencias SQL de MySQL](https://dev.mysql.com/doc/refman/8.4/en/sql-statements.html) · [Gestión de cuentas y privilegios](https://dev.mysql.com/doc/refman/26.10/en/creating-accounts.html)

## Qué debe garantizar un gestor

| Aspecto | Qué significa | Ejemplo |
|---|---|---|
| Control de redundancia | Evitar copias innecesarias de un mismo dato. | Guardar la ficha del proveedor una vez y relacionarla con sus productos. |
| Consistencia | Mantener datos compatibles con las reglas del negocio y entre sí. | Si la tienda no admite vender sin existencias, el registro de la venta y la actualización del stock deben respetar esa regla. |
| Integridad | Aplicar reglas a los valores, a las filas y a sus relaciones. | La integridad de **dominio** limita el precio a valores válidos. La de **entidad** identifica cada producto con una clave primaria. La **referencial** exige que cada línea de venta apunte a un producto existente. |
| Seguridad | Restringir quién puede entrar y qué puede hacer. | Una cuenta de consulta puede leer el catálogo y queda impedida de insertar filas si carece de ese privilegio. |

Las restricciones como `CHECK`, `PRIMARY KEY` y `FOREIGN KEY` ayudan a expresar reglas que el gestor puede comprobar. [Restricciones en PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html)

**Cómo se clasifican.** Se pueden distinguir por el **modelo de datos** (por ejemplo, relacional o documental), por el **número de usuarios** (monousuario o multiusuario) y por el **número de sitios** (centralizado o distribuido). Los cinco productos de la comparativa permiten trabajar con datos relacionales.

## Comparativa de gestores

La elección empieza por las funciones y permisos necesarios. Después hay que comprobar plataforma, facilidad de administración, integración y coste de licencia y soporte. El rendimiento, la disponibilidad y el crecimiento se valoran con la carga prevista, las opciones de la edición y pruebas de copia y restauración.

| Gestor | Funciones y seguridad | Crecimiento y disponibilidad | Plataforma, integración y coste |
|---|---|---|---|
| [MariaDB Community Server](https://mariadb.com/products/community-server/) | SQL relacional, transacciones con InnoDB y privilegios por objeto. | Replicación y opción de clúster con Galera. | GPLv2, con instalador para Windows y paquetes para Linux. Se puede administrar con HeidiSQL o phpMyAdmin. |
| [MySQL Community Edition](https://www.mysql.com/products/community/index.html) | SQL relacional, InnoDB, cuentas, roles y privilegios. | Ofrece replicación. Las necesidades de disponibilidad y soporte influyen en la elección de la configuración. | Edición Community bajo GPL. Amplio ecosistema web y conectores propios. Se puede administrar con phpMyAdmin. |
| [PostgreSQL](https://www.postgresql.org/about/) | SQL objeto-relacional, restricciones avanzadas, extensiones y permisos por rol. | Replicación y opciones de particionado. | Licencia PostgreSQL, paquetes para varios sistemas y un ecosistema de extensiones. |
| [Microsoft SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-latest?view=sql-server-ver17) | T-SQL, roles e integración con herramientas de Microsoft como SSMS. | Funciones y límites de capacidad y alta disponibilidad según edición. | Ediciones comerciales y Express gratuita con límites. Se ofrece para Windows y distribuciones Linux compatibles. |
| [Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/Licensing-Information.html) | SQL y PL/SQL, con opciones de control de acceso según edición. | Opciones empresariales de disponibilidad y recuperación según edición. | Ediciones comerciales y Oracle AI Database Free con límites. La edición Free está disponible para Windows y Linux compatibles. |

### Caso práctico · Tienda de electrodomésticos

Para una tienda de cuatro personas, elegiría una **base de datos relacional con MariaDB Community Server**. Clientes, proveedores, productos, empleados y ventas tienen relaciones claras. Una venta se puede registrar con sus líneas de detalle y la actualización de existencias dentro de una transacción, para confirmar ambas operaciones juntas o deshacerlas si algo falla.

<figure class="unidad-relaciones" markdown>

**Ejemplo de relación**

- **Venta** · Una compra registrada.
- **Línea de venta** · La cantidad y el precio de un producto dentro de esa compra.
- **Producto** · El artículo al que se refiere la línea.

<figcaption>Una venta puede incluir varias líneas y cada línea referencia un producto.</figcaption>
</figure>

MariaDB cubre el caso de partida y ya se ha trabajado con su instalación y su administración básica en la unidad. Si la tienda empieza a vender por Internet, revisaría los accesos simultáneos, las copias y su restauración, y conectaría la aplicación web con una cuenta de permisos limitados. PostgreSQL también encajaría si la aplicación o el equipo ya estuvieran orientados a ese gestor.

## Trabajos de la unidad

### Instalación de MariaDB en Windows

Configuré MariaDB como servicio de Windows, añadí su carpeta de ejecutables a `Path` y comprobé la conexión desde la consola y HeidiSQL. También detuve el servicio para observar qué ocurría con la conexión y volví a iniciarlo. [Instalador MSI de MariaDB](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/installing-mariadb/binary-packages/installing-mariadb-msi-packages-on-windows)

<figure class="unidad-evidencia" markdown>

[![Consola de MariaDB con SHOW DATABASES y cinco resultados.](../../assets/images/sgbd/unidad-1/mariadb-show-databases.webp)](../../assets/images/sgbd/unidad-1/mariadb-show-databases.webp)

<figcaption>El servidor responde a <code>SHOW DATABASES</code> desde la consola. Práctica de instalación, pág. 9.</figcaption>
</figure>

### Práctica 1 · Primeros pasos con phpMyAdmin y MySQL

Creé `empresa_asir` y la tabla `empleados`. Inserté tres registros, los filtré por salario, modifiqué uno y eliminé otro. Al final exporté la base de datos en formato SQL. [Introducción a phpMyAdmin](https://docs.phpmyadmin.net/en/latest/intro.html)

<figure class="unidad-evidencia" markdown>

[![Estructura de la tabla empleados en phpMyAdmin, con los tipos de las cuatro columnas y la clave primaria.](../../assets/images/sgbd/unidad-1/phpmyadmin-estructura-empleados.webp)](../../assets/images/sgbd/unidad-1/phpmyadmin-estructura-empleados.webp)

<figcaption>Definición de la tabla <code>empleados</code>. El identificador es de tipo <code>INT</code> y se marca como clave primaria. Práctica 1, pág. 2.</figcaption>
</figure>

### A.3 · Gestión de usuarios en MySQL

Creé cuatro cuentas de prueba y les asigné privilegios en los ámbitos global, de base de datos, de tabla y de columna. Probé operaciones permitidas y denegadas, modifiqué y retiré permisos y, al final, eliminé las cuentas de prueba. [Cuentas y privilegios en MySQL](https://dev.mysql.com/doc/refman/26.10/en/creating-accounts.html)

<div class="unidad-evidencias-par" markdown>

<figure class="unidad-evidencia" markdown>

[![phpMyAdmin muestra que la consulta SELECT devuelve tres productos.](../../assets/images/sgbd/unidad-1/mysql-consulta-permitida.webp)](../../assets/images/sgbd/unidad-1/mysql-consulta-permitida.webp)

<figcaption><strong>Consulta permitida.</strong> Con <code>SELECT</code> se recuperan tres filas. A.3, pág. 9.</figcaption>
</figure>

<figure class="unidad-evidencia" markdown>

[![phpMyAdmin muestra el error 1142 al intentar insertar un producto con una cuenta de lectura.](../../assets/images/sgbd/unidad-1/mysql-insercion-denegada.webp)](../../assets/images/sgbd/unidad-1/mysql-insercion-denegada.webp)

<figcaption><strong>Inserción denegada.</strong> La misma cuenta recibe el error 1142 al intentar escribir. A.3, pág. 9.</figcaption>
</figure>

</div>

## Glosario

| Término | Significado |
|---|---|
| SGBD | Software que administra bases de datos y su acceso. |
| Esquema | Descripción de la estructura de los datos y de sus reglas. |
| Metadatos | Información que describe los datos, como el tipo de una columna. |
| Vista | Consulta guardada que presenta datos como una tabla, por ejemplo, un catálogo con las columnas necesarias para caja. |
| Clave primaria | Columna o conjunto de columnas que identifica cada fila de forma única. |
| Clave foránea | Columna o conjunto de columnas que referencia una clave de otra tabla o de la misma tabla. |
| Restricción | Regla que el gestor aplica a los datos que se intentan guardar. |
| Redundancia | Repetición de un dato en varios lugares. |
| Privilegio | Permiso para realizar una operación en un ámbito determinado. |
| Transacción | Conjunto de operaciones que se confirman como una unidad o se deshacen. |
| Concurrencia | Acceso al mismo gestor por varias sesiones al mismo tiempo. |
| Escalabilidad | Capacidad para asumir más datos o carga sin dejar de cumplir los requisitos. |
| Replicación | Mantenimiento de copias de los datos en más de un servidor. |

## Reflexión final

- **Separar el cliente del servidor.** Al principio Windows no reconocía el comando de MariaDB. Añadí la carpeta de ejecutables a `Path` y abrí una consola nueva. Después, al detener el servicio, HeidiSQL falló aunque el cliente ya estaba instalado. Así pude comprobar por separado si el sistema encontraba el ejecutable y si el servidor estaba en marcha.
- **Probar también lo que debe fallar.** La cuenta de consulta podía leer los productos, pero al insertar recibió el error 1142. Repetí la inserción tras concederle `INSERT` sobre esa tabla y funcionó. El antes y el después permitieron comprobar el efecto del permiso.
- **Distinguir cuentas y objetos.** Al eliminar la cuenta que había creado una base de pruebas, comprobé que la base y su tabla seguían ahí. Para limpiar el entorno fue necesario revisar por separado las cuentas y las bases que se habían utilizado.

## Fuentes y cambios

- **Material de clase.** Presentación *Unidad 1. Implantación de SGBD*, diapositivas 2–16. Los tres trabajos de la unidad se han utilizado como evidencia de las prácticas.
- **Documentación técnica.** [SQL en MySQL](https://dev.mysql.com/doc/refman/8.4/en/sql-statements.html) · [Restricciones en PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html) · [Gestión de cuentas en MySQL](https://dev.mysql.com/doc/refman/26.10/en/creating-accounts.html). Las fuentes de los productos se enlazan desde la comparativa.

| Fecha | Cambio |
|---|---|
| 01/12/2026 | Incorporación de la unidad, comparativa, caso de la tienda, glosario y cuatro evidencias de las tres prácticas. |

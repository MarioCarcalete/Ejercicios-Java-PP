# Ejercicios de Java · Acceso a Datos (2º DAM)

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

Ejercicios de la asignatura **Acceso a Datos** del 2º curso de DAM y algún proyecto personal, organizados por temas. Todo en **Java**, sobre todo con el ejemplo de una Pokédex para ver cómo cambia el mismo dato según el formato.

## 📚 Qué se trabaja

- **Ficheros de texto**: leer y escribir línea a línea, añadir al final.
- **Ficheros binarios**: `DataOutputStream`, objetos serializables con `ObjectOutputStream` y acceso aleatorio con `RandomAccessFile`.
- **XML con DOM**: crear, leer, modificar y borrar nodos y atributos.
- **JSON con Gson**: leer y escribir objetos y listas.
- **Bases de datos relacionales con JDBC**: `PreparedStatement`, transacciones y pool de conexiones con Apache Commons DBCP sobre MySQL en Docker.
- **Hibernate / JPA** con Maven: entidades, `persistence.xml` y entidades generadas a partir de una base de datos.
- **Migraciones** entre formatos, por ejemplo de XML a JSON.

## 🗂️ Estructura

| Carpeta | Contenido |
|---|---|
| [`Acceso-Datos/Acceso_Datos_DAM`](Acceso-Datos/Acceso_Datos_DAM) | Ficheros secuenciales y de acceso aleatorio, agenda en XML, ejercicios de boletín |
| [`Acceso-Datos/Acceso_datos_JSON`](Acceso-Datos/Acceso_datos_JSON) | JSON con Gson y migración de XML a JSON |
| [`Acceso-Datos/Examen29_Oct`](Acceso-Datos/Examen29_Oct) | Examen de ficheros: Pokédex en XML y datos de Marvel en JSON |
| [`Acceso-Datos/Acceso_BBDD_relacionales`](Acceso-Datos/Acceso_BBDD_relacionales) | JDBC con MySQL y pool de conexiones |
| [`Acceso-Datos/HIbernet_JPA`](Acceso-Datos/HIbernet_JPA) | Primer proyecto con Hibernate / JPA y Maven |
| [`Acceso-Datos/PRUEBA_ACCD`](Acceso-Datos/PRUEBA_ACCD) | Entidades generadas con Hibernate desde una base de datos de clientes, pedidos y pagos |
| [`Acceso-Datos/adat-jpa3Automatizar_Listas`](Acceso-Datos/adat-jpa3Automatizar_Listas) | JPA sobre una base de datos de países, regiones e idiomas |
| [`Acceso-Datos/Alumnos`](Acceso-Datos/Alumnos) | Ejercicio de alumnos con Maven |

## ▶️ Cómo ejecutarlo

1. Clona el repo: `git clone https://github.com/MarioCarcalete/Ejercicios-Java-PP.git`
2. En Eclipse: **File → Import → Existing Projects into Workspace** (o **Existing Maven Projects** para los que tienen `pom.xml`) y elige el proyecto que quieras.
3. Las librerías (Gson, conector MySQL, Commons DBCP) están en la carpeta `lib/` de cada proyecto.
4. Para los ejercicios de base de datos hace falta MySQL (yo lo levanto con Docker).

---

Hecho por [Mario Carcalete](https://github.com/MarioCarcalete) durante el 2º curso de DAM.

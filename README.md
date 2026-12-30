# Kata 3 - Ingeniería del Software II

**Autor:** David Monzón Sarmiento · Universidad de Las Palmas de Gran Canaria

## Objetivo

Hacer un cliente HTTP en Java que obtiene datos de un servicio externo y los convierte en objetos del dominio, separando con un puerto y un adaptador lo que necesita el programa de dónde salen los datos.

El programa pide usuarios aleatorios a la API de [randomuser.me](https://randomuser.me), que responde en JSON, y muestra el nombre y el género de cada uno por consola.

## Vídeo

Vídeo explicativo: https://youtu.be/ObaHkyZxyyY

## Compilar y ejecutar

Hace falta **JDK 27**, Maven y conexión a Internet. La única dependencia es **Gson 2.14.0**, para leer el JSON, y la descarga Maven.

```bash
git clone https://github.com/DaviddMonzon/kata3.git
cd kata3
mvn compile dependency:copy-dependencies
java -cp "target/classes:target/dependency/*" software.ulpgc.katas.Main
```

En Windows, el separador del `-cp` es `;` en vez de `:`. También se puede abrir en IntelliJ IDEA y ejecutar `Main`.

## Estructura

El código está en `src/main/java/software/ulpgc/katas`:

| Clase | Responsabilidad |
|---|---|
| `domain/model/User` | Usuario del dominio: record con el nombre, el género y la foto en bytes |
| `ports/UserBuilder` | Puerto: interfaz que devuelve una lista con el número de usuarios pedido |
| `adapters/RandomUserBuilder` | Adaptador: pide los usuarios a la API con `HttpClient`, lee el JSON, descarga las fotos y crea los `User` del dominio |
| `adapters/dtos/User` | DTO con los campos del JSON de la API |
| `Main` | Pide 5 usuarios a través del puerto y los muestra |

El dominio y el puerto no conocen HTTP ni JSON. Para obtener los usuarios de otro sitio basta con otro adaptador que implemente `UserBuilder`.

## Repeticiones

La kata está hecha tres veces, cada una en su rama y siguiendo los mismos pasos desde el commit `Project created`:

| Rama | Fecha |
|---|---|
| `develop` | 15/10/2026 |
| `develop-2` | 17/10/2026 |
| `develop-3` | 19/10/2026 |

El código es el mismo en las tres, sin variaciones. La versión final es la de `develop-3`, que está en `master`.

## Verificación

Comprobaciones manuales, hechas el 30/12/2026 con JDK 27:

| Comprobación | Resultado |
|---|---|
| Compilar el proyecto desde cero | Compila sin errores |
| Ejecutar `Main` con conexión | Muestra 5 usuarios |
| Ejecutar `Main` sin acceso a la API | No muestra ningún usuario y termina sin fallar: el adaptador devuelve una lista vacía |

Ejemplo de salida, que cambia en cada ejecución porque los usuarios son aleatorios:

```text
Marlyse Lemoine - female
Layla Edwards - female
Esmeralda Villanueva - female
Lídia Oliveira - female
Inaya Takvam - female
```

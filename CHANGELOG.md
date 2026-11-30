# Changelog

Todos los cambios notables de este proyecto están documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es/1.1.0/)
y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/): el número
mayor cambia cuando hay una entrega nueva, el medio cuando se agrega
funcionalidad sin romper nada y el menor cuando se corrige un defecto.

## [Unreleased]

### Added

- `Jenkinsfile`: el disparo por Poll SCM (`H/5 * * * *`) queda declarado en el
  propio pipeline con `triggers { pollSCM(...) }`, en lugar de vivir únicamente
  en la configuración del job. Es la mejora sugerida en la retroalimentación de
  la Entrega 2.
- `Jenkinsfile`: la etapa `Build` etiqueta cada imagen con el número de build y
  con el commit que la produjo (`banca/<servicio>:build-<n>`, `:<sha>` y
  `:<n>-<sha>`) además de la etiqueta fija `1.0.0` que usa
  `docker-compose.yml`. También es mejora pedida en la retroalimentación.
- `CHANGELOG.md`: historial de versiones del proyecto.
- `.gitlab-ci.yml`: segundo servicio de CI en la nube (GitLab CI/CD) con tres
  etapas — pruebas Maven de los dos servicios en paralelo, construcción de los
  contenedores con la prueba de ida y vuelta, y publicación de las imágenes en
  el GitHub Container Registry (requiere las variables `GHCR_USER` y
  `GHCR_TOKEN`).
- `README.md`: sección "Integración continua" con los enlaces a Jenkins,
  GitHub Actions, GitLab CI/CD, el CHANGELOG y las etiquetas del repositorio.
- `docs/diagrama_arquitectura.png`: el diagrama de arquitectura ahora es una
  imagen referenciada desde `README.md`, en lugar de arte ASCII dentro de un
  bloque de código.

### Fixed

- `README.md` estaba doblemente codificado (UTF-8 interpretado como cp1252):
  los acentos se mostraban como "AplicaciÃ³n" y el árbol de carpetas como
  "â"œâ"€". Se reparó la codificación de las 47 líneas afectadas en GitHub y
  GitLab.

- YAML inválido en GitLab CI: dos puntos dentro de los `echo` de la etapa
  `e2e` hacían que GitLab interpretara la línea como un mapa y el pipeline #1
  fallara sin crear jobs; se envuelven entre comillas simples. Es el mismo
  defecto que ya había fallado en GitHub Actions (commit `f93d672`).

## [2.1.0] - 2026-11-13

### Added

- Plugins `pipeline-stage-view` y `pipeline-rest-api` instalados como código en
  `jenkins/Dockerfile`, para que el job muestre la vista de etapas del pipeline
  (commit `dcb5089`).

### Changed

- `README.md`: nota de que el repositorio es consumido por el pipeline de
  Jenkins mediante la credencial del credential store (commit `3e655da`).

## [2.0.2] - 2026-11-13

### Added

- Regresión intencional en `ClienteService.listar()`: un filtro erróneo hace
  fallar 4 pruebas para evidenciar que el build de Jenkins queda en rojo en la
  etapa Test (commit `1cb5b4b`). Es evidencia de la Entrega 2 y está incluida
  en esta versión.

### Fixed

- Se restaura `listar()` sin el filtro: las 4 pruebas que fallaban vuelven a
  pasar y el build #4 de Jenkins queda en verde (commit `cc109a8`).

## [2.0.1] - 2026-11-13

### Fixed

- Faltaba el plugin `buildx`: los Dockerfiles de los servicios usan la
  directiva `RUN --mount` de BuildKit y el build #1 falló a los 26 s. Se copia
  `docker-buildx` desde la imagen oficial `docker:cli` en `jenkins/Dockerfile`
  (commit `7950321`).

## [2.0.0] - 2026-11-13

Primera versión de la Entrega 2: Jenkins como gestor del pipeline.

### Added

- `Jenkinsfile`: pipeline declarativo con las etapas Checkout, Build, Test
  (unitario de los dos servicios), Verificación de ida y vuelta por nombre de
  servicio y bloque `post` que publica los resultados con `junit`, conserva
  logs cuando falla y limpia la pila (commit `33767fe`).
- `jenkins/Dockerfile`: Jenkins LTS como código, con git, curl, jq, el CLI de
  Docker, Maven y los plugins instalados por `jenkins-plugin-cli`.
- `jenkins/docker-compose.yml`: contenedor con volumen `jenkins_home`, puertos
  8080 y 50000, socket de Docker montado y `group_add` para que el usuario
  `jenkins` acceda al motor sin ser root (Docker-outside-of-Docker).
- `README.md` reescrito para documentar la Entrega 2.

## [1.1.0] - 2026-11-13

Correcciones de la Entrega 1.

### Added

- `.github/workflows/ci.yml`: primera versión del workflow de GitHub Actions
  con las pruebas Maven de los dos servicios, la construcción de imágenes y la
  prueba de ida y vuelta entre contenedores (commit `bbda0fb`).
- `.env.example` con las variables de entorno documentadas y `docs/entrega-1.md`
  (commit `bbda0fb`).
- Colección de Postman con aserciones (commit `bbda0fb`).

### Changed

- `cuenta-service` pasa de repositorio en memoria a JPA + H2 en modo archivo,
  respaldado por el volumen `cuenta-data`, para que los datos sobrevivan a un
  reinicio del contenedor (commit `bbda0fb`).

### Fixed

- YAML inválido en GitHub Actions: dos puntos dentro de los `name` rompían el
  workflow en la línea 75 y el primer build falló (commit `f93d672`).
- Acciones `checkout@v4` y `setup-java@v4` ejecutándose sobre Node 20
  deprecado: se suben a `@v5` (commit `0684c89`).

## [1.0.0] - 2026-11-08

Primera versión funcional de la plataforma.

### Added

- `cliente-service` (puerto 8081) y `cuenta-service` (puerto 8082) en Java 21 y
  Spring Boot 4.1.2, con comunicación REST bidireccional por nombre de servicio
  dentro de la red de Docker (commit `797cb36`).
- Dockerfile multi-etapa de cada servicio (Maven → JRE) y `docker-compose.yml`
  con la red `banca` y el volumen `cuenta-data` (commit `797cb36`).
- Suite de 31 pruebas (15 en cliente-service y 16 en cuenta-service) con
  Mockito, MockMvc y el contrato HTTP entre servicios (commit `797cb36`).
- Colección de Postman y `README.md` con arquitectura, endpoints y ejecución
  (commit `797cb36`).

[unreleased]: https://github.com/Erimtz/banca-microservices/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/Erimtz/banca-microservices/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/Erimtz/banca-microservices/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/Erimtz/banca-microservices/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/Erimtz/banca-microservices/compare/v1.1.0...v2.0.0
[1.1.0]: https://github.com/Erimtz/banca-microservices/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Erimtz/banca-microservices/releases/tag/v1.0.0

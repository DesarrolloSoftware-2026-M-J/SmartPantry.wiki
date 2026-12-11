# Decisiones e interpretaciones del trabajo final

Interpretaciones y adaptaciones respecto de la especificación funcional, con el motivo de cada una. Documentar una decisión no reemplaza ningún requerimiento: todas las funcionalidades obligatorias están implementadas.

## Identidad y perfil

| RF | Decisión | Motivo |
|---|---|---|
| RF-01 | Login y logout con el módulo Account de ABP (OpenIddict). Todos los AppServices propios tienen `[Authorize]` y las rutas privadas de Angular usan `authGuard`. | Es el mecanismo de la base tecnológica de la cátedra. Ocultar opciones en Angular no reemplaza el control del backend. |
| RF-02 | El perfil (nombre visible y correo) se edita con la pantalla "Mi cuenta" del módulo Account de ABP. No se implementó foto de perfil. | La foto es opcional en la especificación y el módulo gratuito de ABP no la incluye. |
| RF-04 | La administración de usuarios (listar, cambiar rol, deshabilitar o bloquear cuentas) usa el módulo Identity de ABP. | La especificación pide hacerlo "según la configuración disponible en ABP". |

## Catálogo

| RF | Decisión | Motivo |
|---|---|---|
| RF-05 / RF-06 | Búsqueda por código con Product Opener API v3 y por texto con Search-a-licious, detrás de la interfaz propia `IExternalProductCatalogClient` y con `IHttpClientFactory`. | Desacoplar la aplicación del proveedor y poder probarla con mocks sin Internet. |
| RF-06 | No hay un filtro separado por categoría: la búsqueda de texto libre (`q`) de Search-a-licious busca en nombre, marca y categorías a la vez. | Cubre los tres criterios con un solo campo y el usuario no necesita conocer el código de barras. |
| RF-08 | Guardar un producto y agregarlo a la despensa es una sola acción (`SaveAndAddToPantryAsync`). Si el código de barras ya existe se reutiliza el producto; además hay un índice único por código. | Evita productos guardados sin uso y garantiza la regla 4 (un producto por código de barras). |
| RF-08 | El producto interno guarda nombre, marca, código de barras, ingredientes y alérgenos. Imagen, categorías, Nutri-Score y NOVA se consultan siempre a Open Food Facts al abrir el detalle. | Se persiste lo necesario para la despensa y las advertencias. El resto se muestra actualizado desde la fuente. |
| RF-09 | Un dato que la API no informa se muestra como "No informado"; nunca se completa con un valor inventado. | Lo pide la especificación y evita información engañosa. |

## Despensa y alertas

| RF / regla | Decisión | Motivo |
|---|---|---|
| RF-12 / regla 2 | La comparación con las preferencias da tres resultados: coincidencia, sin coincidencias o **no verificable** (cuando faltan ingredientes o alérgenos). | Un dato ausente no significa ausencia de riesgo. |
| Regla 1 | Se muestra un aviso visible de que la aplicación no da diagnóstico ni consejo médico, y la leyenda de fuente Open Food Facts. | Lo exigen la especificación y el requisito de ética y datos. |
| RF-13 | Umbral fijo de 3 días, inclusive, definido por el equipo en `ExpirationWarningConsts.WarningThresholdDays`. "Hoy" se calcula en hora de Argentina (UTC-3). | La especificación permite fijarlo de forma documentada. La hora local evita que un ítem cambie de estado a las 21 h por el cambio de día en UTC. |
| RF-15 | Un worker corre cada hora sin login y genera o actualiza `ExpirationWarning`, con un índice único por ítem y tipo, así que repetirlo no duplica advertencias. Esas advertencias quedan guardadas para el proceso; la insignia de la despensa se calcula con la misma regla (`ExpirationRules`). | Idempotencia pedida por RF-15 y una sola regla para el proceso y la pantalla. |
| Regla 3 | Cada consulta o modificación de ítems y notas verifica que el dueño sea el usuario autenticado. Si el ítem es de otro usuario, responde como no encontrado. | No se revela que el recurso existe. |
| Regla 6 | Los ítems consumidos se conservan como historial y solo se eliminan de forma explícita. | La especificación deja la decisión al equipo; el historial es útil para el usuario. |

## Métricas (HU-05)

| Decisión | Motivo |
|---|---|
| Cada llamada a la API externa se registra con tipo, resultado y duración, sin tokens ni el cuerpo de la respuesta. El administrador ve totales, errores y duración por tipo. | Regla 5 y requisito de observabilidad. |

## Pruebas

| Decisión | Motivo |
|---|---|
| Los tests de los AppServices se escriben en `Application.Tests` y se ejecutan desde `EntityFrameworkCore.Tests` (SQLite en memoria). La cobertura se mide sobre `Domain` y `Application`, consolidando los informes de los tres proyectos de test sin promediar porcentajes. Resultado (11/12/2026): 97,97 % de líneas (435 de 444). El RF-15 se prueba también ejecutando el worker dos veces, además del processor. | Es la estructura de tests de la plantilla de ABP. El alcance de la cobertura (`Domain` y `Application`) es el que fija la guía de continuidad. |Estructura de tests de la plantilla de ABP. `Domain.Shared` se incluye porque contiene reglas de dominio. |
| La suite usa `AddAlwaysAllowAuthorization`. El rechazo del acceso anónimo se prueba en `AnonymousAccessTests` con un módulo que restaura la autorización real de ABP. | Probar un rechazo real sin cambiar el resto de la suite. |

## Configuración

| Decisión | Motivo |
|---|---|
| La cadena de conexión usa `Server=.` (instancia local por defecto). `CertificatePassPhrase` y `DefaultPassPhrase` son valores de desarrollo de la plantilla de ABP; en producción se reemplazan con variables de entorno. | Que el proyecto funcione en cualquier PC sin versionar secretos reales. |
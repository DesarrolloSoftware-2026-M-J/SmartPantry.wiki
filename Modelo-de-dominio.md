# Operaciones principales
 
1. Buscar un producto por código de barras o por texto en Open Food Facts.
2. Guardar un producto en el catálogo interno, sin duplicarlo.
3. Agregar un producto a la despensa, con cantidad, unidad y vencimiento opcionales.
4. Consultar la despensa con advertencias de vencimiento y de preferencias alimentarias.
5. Configurar las preferencias alimentarias (alérgenos e ingredientes a vigilar).
6. Escribir una nota privada sobre un ítem de la despensa.
7. Procesar vencimientos periódicamente, sin duplicar advertencias (RF-15).
8. Consultar las métricas de la integración externa (solo administrador).
9. Cargar perfiles de integrantes del hogar con sus propias restricciones y ver las alertas por perfil.
10. Consumir parte o la totalidad de un ítem y ver qué lote conviene usar primero (FEFO).
 
# Diagrama UML de clases conceptual
 
Las advertencias por preferencias no se guardan: se calculan en cada lectura con `PreferenceAlertRules`. La regla de vencimiento (`ExpirationRules`) es compartida por la despensa y el worker. Ambas reglas viven físicamente en `Domain.Shared`, para poder usarse desde todas las capas.
 
Los Application Services y los repositorios se muestran solo con nombre y estereotipo, sin atributos, métodos ni dependencias.
 
```mermaid
classDiagram
 
    namespace ProductAggregate {
        class Product {
            <<AggregateRoot>>
            +Guid Id
            +String Name
            +String Brand opcional
            +String Barcode
            +List~String~ Ingredients opcional
            +List~String~ Allergens opcional
        }
    }
 
    namespace PantryItemAggregate {
        class PantryItem {
            <<AggregateRoot>>
            +Guid Id
            +Guid OwnerId
            +Guid ProductId
            +PantryItemStatus Status
            +decimal Quantity opcional
            +String Unit opcional
            +DateOnly ExpirationDate opcional
            +String Note opcional
            +DateTime ConsumedAt opcional
        }
    }
 
    namespace UserPreferenceAggregate {
        class UserPreference {
            <<AggregateRoot>>
            +Guid Id
            +Guid UserId
            +List~String~ Allergens
            +List~String~ Ingredients
            +bool ShowAlerts
        }
    }
 
    namespace ExpirationWarningAggregate {
        class ExpirationWarning {
            <<AggregateRoot>>
            +Guid Id
            +Guid PantryItemId
            +ExpirationWarningType Type
            +DateOnly ExpirationDate
            +bool IsActive
        }
    }
 
    namespace ExternalCallAggregate {
        class ExternalCallLog {
            <<AggregateRoot>>
            +Guid Id
            +ExternalCallType CallType
            +int DurationMs
            +ExternalCallResult Result
            +DateTime CreationTime
        }
    }
    namespace HouseholdMemberAggregate {
        class HouseholdMember {
            <<AggregateRoot>>
            +Guid Id
            +Guid OwnerId
            +String Name
            +List~String~ Allergens
            +List~String~ Ingredients
        }
    }
 
    class PreferenceAlertRules {
        <<DomainService>>
    }
    class ExpirationRules {
        <<DomainService>>
    }
 
     class FefoRules {
        <<DomainService>>
    }
    class PantryItemAppService {
        <<ApplicationService>>
    }
    class ProductSaveAppService {
        <<ApplicationService>>
    }
    class ProductLookupAppService {
        <<ApplicationService>>
    }
    class UserPreferenceAppService {
        <<ApplicationService>>
    }
    class MetricsAppService {
        <<ApplicationService>>
    }
    class ExpirationWarningProcessor {
        <<ApplicationService>>
    }
 
    class HouseholdMemberAppService {
        <<ApplicationService>>
    }
    class HouseholdMemberRepository {
        <<Repository>>
    }
    class ProductRepository {
        <<Repository>>
    }
    class PantryItemRepository {
        <<Repository>>
    }
    class UserPreferenceRepository {
        <<Repository>>
    }
    class ExpirationWarningRepository {
        <<Repository>>
    }
    class ExternalCallLogRepository {
        <<Repository>>
    }
 
    PantryItem "*" --> "1" Product : refers to
    ExpirationWarning "*" --> "1" PantryItem : refers to
```
 
Reglas de dominio que no pertenecen a una sola entidad:
 
* `PreferenceAlertRules` compara lo que informa un `Product` con lo que vigila una `UserPreference`.
* `ExpirationRules` calcula los días restantes y si un `PantryItem` está próximo a vencer (umbral de 3 días, "hoy" en hora de Argentina, UTC-3).
* `FefoRules` decide qué lote de un mismo producto conviene usar primero.
 
# Invariantes del dominio
 
1. Si se informa una cantidad, debe ser mayor a cero. Cantidad y unidad son opcionales.
2. Un producto interno se identifica únicamente por su código de barras, que es obligatorio y no puede repetirse (índice único en la base).
3. Cada ítem de despensa pertenece a un único usuario. Ningún usuario lee ni modifica ítems de otro: un ítem ajeno responde 404.
4. Un usuario puede tener varios ítems activos del mismo producto (lotes), cada uno con su cantidad y su vencimiento. Agregar un producto que ya está en la despensa crea un ítem nuevo y no modifica los existentes.
5. Las advertencias por preferencias se generan solo con información disponible en el producto; si faltan datos, el resultado es "no verificable". No se guardan: se calculan en cada lectura.
6. Los productos consumidos no se eliminan automáticamente: se conservan como historial hasta que el usuario los elimine.
7. Hay como máximo una advertencia de vencimiento por ítem y tipo.
8. Un ítem consumido o sin fecha de vencimiento no tiene advertencia de vencimiento activa.
9. Cada usuario tiene como máximo un registro de preferencias. Los alérgenos e ingredientes se guardan recortados, en minúsculas, sin vacíos ni repetidos, con un máximo de 50 elementos por lista y 64 caracteres por elemento.
10. La nota privada de un ítem tiene como máximo 500 caracteres; una nota vacía se guarda como "sin nota".
11. El registro de llamadas externas guarda solo el tipo, la duración, el resultado y la fecha; nunca la respuesta completa ni datos de autenticación.
12. Solo el administrador puede crear, editar o borrar productos globales (permiso `ManageProducts`); el usuario común guarda productos únicamente mediante el servicio de guardado, que recibe solo el código de barras.
13. Solo quien tiene el permiso `ViewMetrics` (el administrador) puede consultar las métricas de la integración.
14. Cada usuario puede tener hasta 8 integrantes de hogar, con nombre de 1 a 40 caracteres, único por usuario sin distinguir mayúsculas. Un integrante ajeno responde 404.
15. Consumir una cantidad menor a la que queda la descuenta y el ítem sigue activo; consumir exactamente lo que queda lo pasa a consumido y registra `ConsumedAt` (UTC). Consumir más de lo que queda o un ítem ya consumido es un error, y un ítem sin cantidad solo se consume completo. Una entrada inválida no deja cambios parciales.
16. Solo se marca "usá este primero" en los ítems activos con fecha del mismo producto cuando hay 2 o más lotes: el de vencimiento más cercano. Es informativo y no cambia el orden ni las alertas.

# Actores y límites del sistema
 
* **Usuario:** administra su despensa, configura sus preferencias, escribe notas y consulta sus advertencias y próximos vencimientos.
* **Administrador:** tiene las capacidades del usuario, administra usuarios con las pantallas de ABP, gestiona productos globales y consulta las métricas de la integración.
* **Proceso periódico (worker de vencimientos):** tarea en segundo plano, sin sesión de usuario, que mantiene las advertencias de vencimiento de los ítems persistidos.
* **Open Food Facts:** sistema externo de información de productos. No participa en la autenticación ni en la persistencia propia.
 
**Casos de uso principales**
 
* CU01: guardar un producto y agregarlo a la despensa.
* CU02: editar cantidad, unidad o vencimiento, o marcar un ítem como consumido.
* CU03: consultar próximos vencimientos.
* CU04: buscar productos y consultar su detalle (integración externa).
* CU05: procesar vencimientos de forma periódica (RF-15).
* CU06: configurar preferencias y recibir advertencias informativas (RF-03 y RF-12).
* CU07: escribir una nota privada sobre un ítem (RF-14).
* CU08: consultar métricas de la integración (HU-05, solo administrador).
 
# Glosario
 
| Término | Definición |
| :--- | :--- |
| **Product** | Producto del catálogo interno, identificado por su código de barras. Marca, ingredientes y alérgenos son opcionales: una lista nula o vacía significa "no informado". |
| **PantryItem** | Lote de un producto dentro de la despensa de un usuario, con cantidad, unidad y vencimiento opcionales, estado (activo o consumido) y nota privada opcional. |
| **UserPreference** | Alérgenos e ingredientes que un usuario quiere vigilar y opción de mostrar alertas. Un único registro por usuario. |
| **PreferenceAlert** | Resultado informativo de comparar un producto con las preferencias: coincide, no verificable o sin coincidencias. No se guarda y no es un diagnóstico. |
| **ExpirationWarning** | Aviso de un ítem cuyo vencimiento está dentro del umbral o ya pasó. Se identifica por ítem y tipo, y puede estar activo o desactivado. |
| **ExternalCallLog** | Registro del tipo, la duración, el resultado y la fecha de cada llamada a Open Food Facts. Alimenta las métricas. |
| **Umbral de aviso** | Días antes del vencimiento a partir de los cuales un ítem genera advertencia: 3, inclusive. |
| **Aggregate Root** | Entidad principal que controla los cambios dentro de su aggregate. |
| **Repository** | Abstracción para recuperar y guardar Aggregate Roots. |
| **Application Service** | Componente que coordina un caso de uso sin contener reglas de negocio. |
| **Domain Service** | Regla de dominio que no pertenece naturalmente a una sola entidad. |
| **Invariante** | Regla que debe cumplirse siempre dentro de un aggregate. |
| **HouseholdMember** | Integrante del hogar con su propia lista de alérgenos e ingredientes a vigilar. Pertenece a un único usuario. |
 
# Vencimientos y advertencias (RF-15)
 
## Modelo
 
* **PantryItem:** propietario, producto, estado, fecha de vencimiento opcional, cantidad, unidad y nota opcionales. El propietario se guarda en el propio ítem.
* **ExpirationWarning:** ítem, tipo, fecha de vencimiento con la que se calculó y si está activa.
 
## Reglas
 
* **Umbral:** 3 días, inclusive.
* **Días restantes:** fecha de vencimiento menos la fecha de hoy. "Hoy" se calcula en **hora de Argentina (UTC-3)** con `ExpirationRules.Today()`, el mismo criterio que usan la despensa, el worker y las pruebas. Un ítem que vence hoy figura como "Vence hoy" hasta las 24:00 locales. La zona es fija y no se configura por usuario.
 
| Situación del ítem | Resultado |
| :--- | :--- |
| Más de 3 días restantes | Sin advertencia activa |
| Entre 1 y 3 días (3 es el día límite) | Advertencia activa |
| Vence hoy | Advertencia activa |
| Vencido | Advertencia activa: se sigue avisando |
| Sin fecha de vencimiento | Sin advertencia |
| Consumido | Sin advertencia; desactiva la que existía |
 
* **Cambio de fecha:** la advertencia se actualiza. Si el ítem sale del umbral se desactiva; si vuelve a entrar, se reactiva **la misma advertencia**, sin crear otra.
 
## Unicidad e idempotencia
 
* Clave lógica: ítem y tipo de advertencia. Un índice único en la base impide duplicados, incluso con dos ejecuciones cercanas.
* Ejecutar el procesamiento dos veces con los mismos datos da el mismo resultado.
 
## Alcance
 
* El dueño del ítem sale de los datos guardados, nunca del usuario HTTP actual: el worker no depende de ninguna sesión.
* El worker no consulta Open Food Facts ni envía correos.
* La API de la despensa exige autenticación y devuelve solo ítems del usuario que consulta.
 
# Advertencias por preferencias (RF-12)
 
* Se calculan al abrir el detalle de un producto, al guardarlo o agregarlo a la despensa, y al listar "Mi despensa". Se comparan los datos del producto con lo que el usuario vigila (RF-03).
* **Coincide:** el producto contiene algo vigilado. **No verificable:** no hay coincidencias, pero faltan alérgenos o ingredientes para comparar. **Sin coincidencias:** los datos están completos y nada coincide. Si el usuario no vigila nada, no hay advertencia.
* Nunca se dice "seguro" con datos faltantes. La advertencia es informativa: no es un diagnóstico ni un consejo médico.
* Los alérgenos se comparan como etiquetas de Open Food Facts (por ejemplo `en:milk`). Los ingredientes se comparan por palabras completas, sin distinguir mayúsculas ni acentos.
* No se guardan, así que no pueden duplicarse. Solo se usan las preferencias del usuario actual.
* **Diccionario es↔en:** al comparar, cada ingrediente vigilado se expande con sus equivalentes en español e inglés, en singular y plural (`IngredientDictionary`, en `Domain.Shared`). Se aplica al comparar y no al guardar, y lo que no está en el diccionario se compara como antes. Los ingredientes se comparan solo con la lista de ingredientes del producto, no con sus alérgenos.
* **Perfiles de hogar:** cada integrante pasa por la misma regla (`PreferenceAlertRules`). La alerta dice "Lucas: contiene Gluten" y nunca "apto". Un perfil que no vigila nada no genera línea.
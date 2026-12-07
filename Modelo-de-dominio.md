# Operaciones Principales
1. Buscar producto por código de barras o texto en Open Food Facts.
2. Guardar producto en el catálogo interno (evitando duplicados).
3. Agregar producto a la despensa con cantidad, unidad y fecha de vencimiento opcionales.
4. Consultar despensa con alertas de vencimientos y preferencias alimentarias.
5. Configurar preferencias alimentarias (alérgenos/ingredientes a vigilar).
6. Registrar nota privada sobre un ítem de la despensa.
7. Procesar vencimientos periódicamente: crear, actualizar o desactivar la advertencia de vencimiento de cada ítem, sin duplicarlas (RF-15).
8. Consultar métricas de la integración externa (solo administrador).

# Diagrama UML de clases conceptual

Las advertencias por preferencias no se guardan: las calcula la regla `PreferenceAlertRules` cada vez que se abre un producto o la despensa.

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

    class PreferenceAlertRules {
        <<DomainRule>>
    }

    PantryItem "*" --> "1" Product : refers to
    ExpirationWarning "*" --> "1" PantryItem : refers to
    PreferenceAlertRules ..> Product : reads allergens and ingredients
    PreferenceAlertRules ..> UserPreference : reads watched items
```

# Invariantes del Dominio
1. Si se informa una cantidad, debe ser mayor a cero (Quantity > 0). La cantidad y la unidad son opcionales.
2. Un producto interno se identifica únicamente por su código de barras, que es obligatorio; no puede haber duplicados (índice único en la base).
3. Cada ítem de despensa pertenece a un único usuario; ningún usuario puede leer o modificar ítems de otro. Un ítem ajeno responde 404.
4. Un usuario puede tener varios ítems del mismo producto (lotes), cada uno con su cantidad y su fecha de vencimiento. Agregar un producto que ya está en la despensa crea un ítem nuevo y no modifica los existentes.
5. Las preferencias alimentarias solo generan advertencias con información disponible en el producto; si faltan datos, se indica como "no verificable". Estas advertencias no se guardan: se calculan en cada lectura.
6. Los productos consumidos no se eliminan automáticamente del historial a menos que el usuario lo decida explícitamente.
7. Hay como máximo una advertencia de vencimiento por ítem de despensa y tipo de advertencia.
8. Un ítem consumido o sin fecha de vencimiento no tiene advertencia de vencimiento activa.
9. Cada usuario tiene como máximo un registro de preferencias. Los alérgenos e ingredientes se guardan sin espacios sobrantes, en minúsculas, sin vacíos ni repetidos, con un máximo de 50 elementos por lista y 64 caracteres por elemento.
10. La nota privada de un ítem tiene como máximo 500 caracteres; una nota vacía se guarda como "sin nota".
11. El registro de llamadas externas guarda solo el tipo, la duración, el resultado y la fecha; nunca la respuesta completa ni datos de autenticación.
12. Solo quien tiene el permiso `ViewMetrics` (el administrador) puede consultar las métricas de la integración.

## Actores y Límites del Sistema

* **Actores Principales:**
  * **Usuario:** persona que administra su despensa personal, configura sus preferencias, registra notas y consulta sus advertencias y próximos vencimientos.
  * **Administrador:** tiene las capacidades del usuario, administra usuarios con las pantallas de ABP y consulta las métricas de la integración.
  * **Proceso periódico (worker de vencimientos):** tarea en segundo plano, sin sesión de usuario, que revisa los ítems persistidos y mantiene sus advertencias de vencimiento.
* **Casos de Uso Principales:**
  * *CU01:* registrar producto en la despensa.
  * *CU02:* actualizar stock o consumir un ítem.
  * *CU03:* consultar próximos vencimientos de alimentos.
  * *CU04:* buscar detalles y catálogos de productos (integración con servicios externos).
  * *CU05:* procesar vencimientos de forma periódica (RF-15).
  * *CU06:* configurar preferencias alimentarias y recibir advertencias informativas (RF-03 y RF-12).
  * *CU07:* escribir una nota privada sobre un ítem de la despensa (RF-14).
  * *CU08:* consultar métricas de la integración externa (HU-05, solo administrador).
* **Límites del Sistema (Contexto):** el sistema encapsula la lógica de negocio interna para la administración de stock doméstico, estableciendo un límite claro frente a la interfaz de usuario y frente a fuentes de datos externas (Open Food Facts).

## Glosario del Dominio

| Término | Definición Conceptual |
| :--- | :--- |
| **Product (Producto)** | Producto del catálogo interno. Se identifica por su código de barras. Marca, ingredientes y alérgenos son opcionales: una lista nula o vacía significa "no informado". |
| **PantryItem (Ítem de Despensa)** | Entidad que representa un lote de un producto dentro de la despensa de un usuario, con cantidad, unidad y fecha de vencimiento opcionales, estado (activo o consumido) y una nota privada opcional. |
| **UserPreference (Preferencias)** | Alérgenos e ingredientes que un usuario quiere vigilar y la opción de mostrar alertas en pantalla. Hay un único registro por usuario. |
| **PreferenceAlert (Advertencia por preferencias)** | Resultado informativo de comparar un producto con las preferencias del usuario: coincide, no verificable o sin coincidencias. No se guarda y no es un diagnóstico. |
| **ExternalCallLog (Registro de llamada externa)** | Registro del tipo, la duración, el resultado y la fecha de cada llamada a Open Food Facts. Alimenta las métricas. |
| **Aggregate Root (Raíz de Agregado)** | Entidad principal que garantiza la consistencia transaccional y los límites lógicos de modificación dentro del modelo. |
| **Repository (Repositorio)** | Abstracción encargada de mediar entre el dominio y la persistencia para recuperar o guardar las *Aggregate Roots*. |
| **Application Service (Servicio de Aplicación)** | Componente encargado de coordinar los casos de uso del sistema sin contener lógica de negocio pura. |
| **Open Food Facts** | Servicio externo de información de productos: consulta por código de barras y búsqueda por texto. |
| **Invariante** | Regla de negocio que debe mantenerse siempre verdadera dentro de los límites de un Agregado. |
| **ExpirationWarning (Advertencia de vencimiento)** | Aviso asociado a un ítem de despensa cuyo vencimiento está dentro del umbral o ya pasó. Se identifica por ítem y tipo, y puede estar activa o desactivada. |
| **Umbral de aviso** | Cantidad de días antes del vencimiento a partir de la cual un ítem genera advertencia. Vale 3 días, inclusive. |

## Vencimientos y advertencias (RF-15)

### Modelo
* **Ítem de despensa:** propietario, producto, estado (activo o consumido), fecha de vencimiento opcional, cantidad y unidad opcionales, y nota opcional. El propietario se guarda en el propio ítem.
* **Advertencia de vencimiento:** ítem, tipo, fecha de vencimiento con la que se calculó y si está activa.

### Reglas
* **Umbral de aviso:** 3 días, inclusive. Un ítem con 3 días restantes ya tiene advertencia.
* **Días restantes:** fecha de vencimiento menos la fecha de hoy, en días enteros. La fecha de hoy se toma en **UTC** y se usa el mismo criterio en el código y en las pruebas.

| Situación del ítem | Resultado |
| :--- | :--- |
| Más de 3 días restantes | Sin advertencia activa |
| Entre 1 y 3 días restantes (3 es el día límite) | Advertencia activa |
| Vence hoy (0 días) | Advertencia activa |
| Vencido (menos de 0 días) | Advertencia activa: se sigue avisando |
| Sin fecha de vencimiento | Sin advertencia |
| Consumido | Sin advertencia; desactiva la que existía |

* **Cambio de fecha:** si la fecha cambia, la advertencia se actualiza. Si el ítem sale del umbral, se desactiva. Si vuelve a entrar, se **reactiva la misma advertencia** y no se crea otra.

### Unicidad e idempotencia
* Clave lógica: ítem + tipo de advertencia. Hay como máximo una advertencia por ítem y tipo.
* Un índice único en la base refuerza la regla, de modo que dos ejecuciones cercanas no puedan duplicarla.
* Ejecutar el procesamiento dos veces sobre los mismos datos produce el mismo resultado.

### Alcance
* El propietario del ítem se toma de los datos persistidos, nunca del usuario HTTP actual. El worker no depende de la sesión de ningún usuario.
* El worker no consulta Open Food Facts ni envía correos.
* La API de la despensa exige autenticación y solo devuelve ítems del usuario que la consulta.

## Advertencias por preferencias (RF-12)

* Al abrir un producto o la despensa, se compara lo que el producto informa con lo que el usuario vigila (RF-03).
* Resultados: **coincide** (el producto contiene algo vigilado), **no verificable** (no hay coincidencias, pero faltan alérgenos o ingredientes para comparar) y **sin coincidencias** (los datos están completos y nada coincide). Si el usuario no vigila nada, no hay advertencia.
* Nunca se dice "seguro" con datos faltantes. La advertencia es informativa: no es un diagnóstico ni un consejo médico.
* Los alérgenos se comparan como etiquetas de Open Food Facts (por ejemplo `en:milk`). Los ingredientes se comparan por palabras completas, sin distinguir mayúsculas ni acentos.
* No se guardan: se calculan en cada lectura, así que no pueden duplicarse. Solo se usan las preferencias del usuario actual.
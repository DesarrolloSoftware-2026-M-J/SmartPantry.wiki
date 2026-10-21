# Operaciones Principales
1. Buscar producto por código de barras o texto en Open Food Facts.
2. Guardar producto en el catálogo interno (evitando duplicados).
3. Agregar producto a la despensa con cantidad, unidad y fecha de vencimiento.
4. Consultar despensa con alertas de vencimientos y preferencias alimentarias.
5. Configurar preferencias alimentarias (alérgenos/ingredientes a vigilar).
6. Registrar nota privada sobre un ítem de la despensa.
7. Procesar vencimientos periódicamente: crear, actualizar o desactivar la advertencia de vencimiento de cada ítem, sin duplicarlas.(RF-15).

# Diagrama UML de clases conceptual 

```mermaid
classDiagram

    namespace PantryAggregate {
        class Pantry {
            <<AggregateRoot>>
            +Guid Id
            +Guid UserId
        }
        class PantryItem {
            <<Entity>>
            +Guid Id
            +Guid ProductId
        }
        class Quantity {
            <<ValueObject>>
            +int Amount
            +String Unit
        }
        class ExpirationDate {
            <<ValueObject>>
            +DateOnly Date
        }
    }

    Pantry "1" --> "*" PantryItem : contains
    PantryItem "1" --> "1" Quantity : has
    PantryItem "1" --> "0..1" ExpirationDate : has

    namespace ProductAggregate {
        class Product {
            <<AggregateRoot>>
            +Guid Id
            +String Name
            +String Brand
        }
        class Barcode {
            <<ValueObject>>
            +String Code
        }
    }

    Product "1" --> "1" Barcode : identified by

    namespace UserProfileAggregate {
        class UserProfile {
            <<AggregateRoot>>
            +Guid Id
            +String Name
        }
        class Allergen {
            <<ValueObject>>
            +String Name
        }
    }

    UserProfile "1" --> "*" Allergen : watches

    namespace ExpirationWarningAggregate {
        class ExpirationWarning {
            <<AggregateRoot>>
            +Guid Id
            +Guid PantryItemId
            +String Type
            +DateOnly ExpirationDate
            +bool IsActive
        }
    }

    ExpirationWarning "*" --> "1" PantryItem : refers to

    %% ==================== SERVICES & REPOSITORIES ====================
    %% Estas clases se muestran solamente con nombre y estereotipo (Sin flechas, ni atributos)
    
    class PantryService {
        <<ApplicationService>>
    }
    class ProductCatalogService {
        <<ApplicationService>>
    }
    class UserProfileService {
        <<ApplicationService>>
    }
    class PantryRepository {
        <<Repository>>
    }
    class ProductRepository {
        <<Repository>>
    }
    class UserProfileRepository {
        <<Repository>>
    }
```


# Invariantes del Dominio
1. Una cantidad no puede ser negativa ni cero (Quantity.Value > 0).
2. Un producto interno se identifica únicamente por su código de barras cuando éste existe; no puede haber duplicados.
3. Cada ítem de despensa pertenece a un único usuario; ningún usuario puede leer o modificar ítems de otro.
4. Un ítem activo no se duplica dentro de la misma despensa para el mismo producto (se actualiza la cantidad en su lugar).
5. Las preferencias alimentarias solo generan advertencias con información disponible en el producto; si faltan datos, se indica como "no verificable".
6. Los productos consumidos no se eliminan automáticamente del historial a menos que el usuario lo decida explícitamente.
7. Hay como máximo una advertencia de vencimiento por ítem de despensa y tipo de advertencia.
8. Un ítem consumido o sin fecha de vencimiento no tiene advertencia de vencimiento activa.

## Actores y Límites del Sistema

* **Actores Principales:**
  * **Usuario Propietario / Consumidor:** persona encargada de administrar su despensa personal, registrar ingresos de productos, controlar consumos y consultar próximos vencimientos.
  * **Proceso periódico (worker de vencimientos):** tarea en segundo plano, sin sesión de usuario, que revisa los ítems persistidos y mantiene sus advertencias de vencimiento.
* **Casos de Uso Principales:**
  * *CU01:* registrar producto en la despensa.
  * *CU02:* actualizar stock o consumir cantidad de un ítem.
  * *CU03:* consultar próximos vencimientos de alimentos.
  * *CU04:* buscar detalles y catálogos de productos (integración con servicios externos).
  * *CU05:* procesar vencimientos de forma periódica (RF-15).
* **Límites del Sistema (Contexto):** el sistema encapsula la lógica de negocio interna para la administración de stock doméstico, estableciendo un límite claro frente a la interfaz de usuario y frente a fuentes de datos externas (como APIs de códigos de barra).

## Glosario del Dominio

| Término | Definición Conceptual |
| :--- | :--- |
| **Pantry (Despensa)** | Contenedor principal que agrupa los elementos y productos almacenados por un usuario. Actúa como la *Aggregate Root*. |
| **PantryItem (Ítem de Despensa)** | Entidad que representa un lote o unidad específica de producto dentro de la despensa, con su respectiva cantidad y fecha de vencimiento. |
| **Quantity (Cantidad)** | Objeto de valor (*Value Object*) que encapsula la cantidad numérica y su unidad de medida correspondiente. |
| **Aggregate Root (Raíz de Agregado)** | Entidad principal que garantiza la consistencia transaccional y los límites lógicos de modificación dentro del modelo. |
| **Value Object (Objeto de Valor)** | Objeto inmutable definido exclusivamente por sus atributos, sin identidad propia. |
| **Repository (Repositorio)** | Abstracción encargada de mediar entre el dominio y la persistencia para recuperar o guardar las *Aggregate Roots*. |
| **Application Service (Servicio de Aplicación)** | Componente encargado de coordinar los casos de uso del sistema sin contener lógica de negocio pura. |
| **Open Food Facts** | API o servicio externo utilizado para la consulta de información nutricional y detalles de productos mediante códigos de barra. |
| **Expiration Date (Fecha de Vencimiento)** | Objeto de valor o atributo clave para la lógica de control de alertas y próximos vencimientos. |
| **Invariante** | Regla de negocio que debe mantenerse siempre verdadera dentro de los límites de un Agregado. |
| **ExpirationWarning (Advertencia de vencimiento)** | Aviso asociado a un ítem de despensa cuyo vencimiento está dentro del umbral o ya pasó. Se identifica por ítem y tipo, y puede estar activa o desactivada. |
| **Umbral de aviso** | Cantidad de días antes del vencimiento a partir de la cual un ítem genera advertencia. Vale 3 días, inclusive. |

## Vencimientos y advertencias (RF-15)

### Modelo mínimo 
* **Ítem de despensa:** propietario, producto, estado (activo o consumido) y fecha de vencimiento opcional. El propietario se guarda en el propio ítem y equivale al usuario de la despensa. `Pantry` y `Quantity` se incorporan con RF-10 y RF-11.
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
* La API para consultar o editar la despensa (RF-10, RF-11) y la vista de vencimientos (RF-13) quedan para cuando se incorpore la autorización.
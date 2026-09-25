# Operaciones Principales
1. Buscar producto por código de barras o texto en Open Food Facts.
2. Guardar producto en el catálogo interno (evitando duplicados).
3. Agregar producto a la despensa con cantidad, unidad y fecha de vencimiento.
4. Consultar despensa con alertas de vencimientos y preferencias alimentarias.
5. Configurar preferencias alimentarias (alérgenos/ingredientes a vigilar).
6. Registrar nota privada sobre un ítem de la despensa.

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
            +DateTime Date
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

## Actores y Límites del Sistema

* **Actores Principales:**
  * **Usuario Propietario / Consumidor:** persona encargada de administrar su despensa personal, registrar ingresos de productos, controlar consumos y consultar próximos vencimientos.
* **Casos de Uso Principales:**
  * *CU01:* registrar producto en la despensa.
  * *CU02:* actualizar stock o consumir cantidad de un ítem.
  * *CU03:* consultar próximos vencimientos de alimentos.
  * *CU04:* buscar detalles y catálogos de productos (integración con servicios externos).
* **Límites del Sistema (Contexto):** el sistema encapsula la lógica de negocio interna para la administración de stock doméstico, estableciendo un límite claro frente a la interfaz de usuario y frente a fuentes de datos externas (como APIs de códigos de barra).

---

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
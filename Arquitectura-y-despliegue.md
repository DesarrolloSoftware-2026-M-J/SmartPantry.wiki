# Arquitectura adoptada
* **Arquitectura: Monolito en capas basado en ABP Application (Layered)**
Un único backend desplegable, un único repositorio y un pipeline de CI/CD.

* **Separación lógica en 4 capas:**
 >*  **Presentación (Angular):** interfaz de usuario responsive.
 >*  **Aplicación (Application):** coordina los casos de uso expuestos como Application Services.
 >* **Dominio (Domain):** contiene el modelo conceptual, las reglas de negocio y los aggregates.
 >* **Infraestructura (EntityFrameworkCore, HttpApi/Host):** persistencia relacional con EF Core y exposición de la API REST con ASP.NET Core.

* No se utilizan microservicios ni módulos desplegables de manera independiente.
* **Ventaja principal:** menor complejidad para desarrollar, probar y desplegar durante la cursada.
* **Riesgo principal:** acoplamiento interno si no se respetan las responsabilidades de cada capa.

# Diagrama UML de componentes 

```mermaid
flowchart TD
    %% Componentes de Presentación
    UI[Angular]
    
    %% Componentes del Backend (ABP Layered)
    API[HttpApi / Host]
    APP[Application]
    DOM[Domain]
    EF[EntityFrameworkCore]
    
    %% Infraestructura Externa y Base de Datos
    DB[(Base de Datos SQL Server)]
    OFF[Open Food Facts<br/>API v3 y Search-a-licious]

    %% Relaciones y dependencias
    UI -->|Peticiones HTTPS| API
    API -->|Delega casos de uso a| APP
    API -.->|Configura dependencias de| EF
    APP -->|Usa reglas e interfaces de| DOM
    API -->|Cliente HTTP que implementa IExternalProductCatalogClient| OFF
    EF -->|Implementa repositorios de| DOM
    EF -->|Lee y Escribe en| DB
```

# Diagrama UML de despliegue conceptual

```mermaid
flowchart LR
    subgraph Cliente
        A[Dispositivo/Navegador<br/>Angular]
    end

    subgraph Servidor
        B[Servidor de Aplicación<br/>ASP.NET Core + ABP]
    end

    subgraph Persistencia
        C[Servidor de Base de Datos<br/>SQL Server]
    end

    subgraph Externo
        D[Open Food Facts<br/>API v3 y Search-a-licious]
    end

    A -->|HTTPS| B
    B -->|TCP/IP| C
    B -->|HTTPS| D
```

## Decisiones de Arquitectura (ADR)

### ADR-001: adopción de una Arquitectura Monolítica en Capas
* **Contexto:** se requiere desarrollar un sistema acotado para la gestión inteligente de despensas, priorizando la simplicidad de despliegue inicial, la velocidad de desarrollo y una alta cohesión modular.
* **Decisión:** se adopta una **Arquitectura Monolítica basada en Capas** (separando estrictamente *Presentación*, *Aplicación*, *Dominio* e *Infraestructura*), adhiriendo a los principios de Domain-Driven Design (DDD) para mantener el núcleo de dominio completamente aislado de frameworks y detalles técnicos.
* **Consecuencias (Trade-offs):**
  * *Ventajas:* facilidad para depurar, menor complejidad operacional de despliegue y pruebas unitarias directas sobre las reglas de negocio.
  * *Riesgos / Limitaciones:* un crecimiento futuro desmedido en la cantidad de funcionalidades podría requerir una refactorización hacia servicios distribuidos, lo cual se mitiga manteniendo los límites de los módulos estrictamente acotados desde el inicio.

## Mapa de Dependencias entre Capas

El flujo y las restricciones de acoplamiento entre las capas de la aplicación se estructuran de la siguiente manera:

1. **Capa de Presentación:** depende exclusivamente de la capa de *Aplicación*. Se encarga de gestionar la interfaz de usuario y capturar las interacciones.
2. **Capa de Aplicación:** depende de la capa de *Dominio*. Orquesta los casos de uso, las transacciones y coordina los flujos operativos sin implementar lógica de negocio propia.
3. **Capa de Dominio (Core):** **no depende de ninguna otra capa**. Contiene las entidades, objetos de valor, agregados y reglas de negocio puras. Constituye el centro absoluto de la arquitectura.
4. **Capa de Infraestructura:** implementa las interfaces definidas en el dominio (como los repositorios de persistencia) y maneja la comunicación con bases de datos o servicios externos. Depende del dominio, pero el dominio ignora su existencia (*Principio de Inversión de Dependencias*).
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
    OFF[Open Food Facts API v3]

    %% Relaciones y dependencias
    UI -->|Peticiones HTTPS| API
    API -->|Delega casos de uso a| APP
    API -.->|Configura dependencias de| EF
    APP -->|Usa reglas e interfaces de| DOM
    APP -->|Consulta datos| OFF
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
        D[Open Food Facts API v3]
    end

    A -->|HTTPS| B
    B -->|TCP/IP| C
    B -->|HTTPS| D
```
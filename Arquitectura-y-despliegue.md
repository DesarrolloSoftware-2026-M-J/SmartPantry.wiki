# Arquitectura adoptada
 
**Monolito en capas basado en ABP Application (Layered).** Un único backend desplegable, un único repositorio y un pipeline de integración continua (CI) en GitHub Actions.
 
## Separación lógica en capas
 
* **Presentación (Angular):** interfaz responsive. Consume la API REST de `HttpApi.Host` mediante proxies generados por ABP. Nunca accede a la base de datos.
* **Aplicación (Application):** coordina los casos de uso, expuestos como Application Services. No contiene reglas de negocio propias ni conoce `HttpClient` ni SQL.
* **Dominio (Domain y Domain.Shared):** modelo, aggregates y reglas de negocio. No depende de Application, de EntityFrameworkCore ni de Angular. Usa solamente `Domain.Shared` (enums, constantes, textos y reglas puras compartidas) y las clases base de ABP.
* **Infraestructura (EntityFrameworkCore, HttpApi y HttpApi.Host):** EF Core resuelve la persistencia; `HttpApi` expone los Application Services como API REST; `HttpApi.Host` arranca la aplicación (login, Swagger, worker) y contiene el cliente HTTP de Open Food Facts.
 
La dependencia de Open Food Facts está detrás de una interfaz propia (`IExternalProductCatalogClient`), definida en Application e implementada en `HttpApi.Host`.
 
## Proceso periódico (worker)
 
El worker de vencimientos (RF-15) se registra desde Application y se ejecuta **dentro del mismo proceso que `HttpApi.Host`**: no es un servicio desplegable aparte. Corre cada hora sin sesión de usuario, lee los ítems persistidos y mantiene sus advertencias de vencimiento. No consulta Open Food Facts.
 
## Características
 
* No se utilizan microservicios ni módulos desplegables de manera independiente.
* **Ventaja principal:** menor complejidad para desarrollar, probar y desplegar durante la cursada.
* **Riesgo principal:** acoplamiento interno si no se respetan las responsabilidades de cada capa.
 
# Diagrama UML de componentes
 
```mermaid
flowchart TD
    UI[Angular]
 
    subgraph Backend["Backend ASP.NET Core + ABP (un solo proceso)"]
        API[HttpApi / HttpApi.Host]
        WRK[Worker de vencimientos]
        APP[Application]
        DOM[Domain y Domain.Shared]
        EF[EntityFrameworkCore]
    end
 
    DB[(SQL Server)]
    OFF[Open Food Facts<br/>API v3 y Search-a-licious]
 
    UI -->|HTTPS, API REST| API
    API -->|Invoca casos de uso| APP
    WRK -->|Invoca el procesamiento de vencimientos| APP
    APP -->|Usa modelo, reglas e interfaces| DOM
    EF -->|Implementa los repositorios del dominio| DOM
    EF -->|Lee y escribe| DB
    API -->|Cliente HTTP que implementa IExternalProductCatalogClient| OFF
```
 
# Diagrama UML de despliegue conceptual
 
```mermaid
flowchart LR
    subgraph Cliente
        A[Navegador del usuario<br/>Angular]
    end
 
    subgraph Servidor["Servidor de aplicación"]
        B[ASP.NET Core + ABP<br/>API, login y worker]
    end
 
    subgraph Persistencia
        C[Servidor de base de datos<br/>SQL Server]
    end
 
    subgraph Externo
        D[Open Food Facts<br/>API v3 y Search-a-licious]
    end
 
    A -->|HTTPS| B
    B -->|Conexión a la base| C
    B -->|HTTPS| D
```
 
# Decisiones de arquitectura (ADR)
 
### ADR-001: Arquitectura monolítica en capas
 
* **Contexto:** sistema acotado de gestión de despensa personal, donde se prioriza la simplicidad de despliegue, la velocidad de desarrollo y la cohesión.
* **Decisión:** monolito en capas (Presentación, Aplicación, Dominio e Infraestructura), con principios de Domain-Driven Design para mantener el modelo y las reglas separados de los detalles técnicos.
* **Consecuencias:**
  * *Ventajas:* depuración simple, un único despliegue y pruebas directas sobre las reglas de negocio.
  * *Riesgos:* si el sistema creciera mucho, podría requerir separarse en servicios. Se mitiga respetando los límites entre capas.
 
## Dependencias entre capas
 
1. **Angular** depende de la API REST que publica `HttpApi.Host`; no conoce el dominio ni la base.
2. **HttpApi / HttpApi.Host** publica los Application Services y no tiene lógica de negocio.
3. **Application** depende de Domain y de Application.Contracts (DTOs e interfaces). Orquesta casos de uso: pide datos a los repositorios, llama al dominio y devuelve DTOs.
4. **Domain** no depende de Application, EntityFrameworkCore ni Angular. Contiene las entidades, los aggregates y las reglas.
5. **EntityFrameworkCore** implementa los repositorios del dominio y la persistencia. Depende del dominio, pero el dominio no lo conoce (inversión de dependencias).
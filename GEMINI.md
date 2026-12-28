**ViajARG — Reglas y Contexto del Proyecto**  
   
 **1. Resumen del Sistema**  
   
 **ViajARG** es un sistema de gestión integral para agencias de turismo y comercialización de pasajes (Proyecto Final - Programación IV). Centraliza la operatoria para evitar sobreventas, descontrol de señas/pagos y pérdida de datos de pasajeros.  
   
 **Roles de Usuario**  
- **Administradores:** Cargan y actualizan catálogo (destinos, empresas de transporte, paquetes, tarifas), gestionan usuarios y consultan reportes de ventas.  
- **Agentes de ventas:** Registran clientes, consultan disponibilidad, generan reservas, emiten pasajes y registran pagos.  
- **Clientes:** Consultan paquetes disponibles, ven el estado de sus reservas y descargan comprobantes/vouchers.  
 **Módulos Principales**  
1. **Clientes (`clients`):** ABM de pasajeros, datos personales, documentación e historial de viajes.  
2. **Catálogo (`catalog` / `packages` / `destinations` / `transports`):** Destinos, fechas de salida/regreso, empresas de transporte, alojamiento, tarifas y control de cupos.  
3. **Reservas y Ventas (`bookings`):** Estados (`pending`, `confirmed`, `cancelled`) con actualización automática de cupos para evitar sobreventas.  
4. **Pagos y Comprobantes (`payments`):** Señas, pagos parciales o totales, control de saldos pendientes y generación de vouchers/comprobantes.  
5. **Reportes (`reports`):** Ventas por período, destinos más solicitados, listado de pasajeros por salida y estado de cobranzas.  
 **2. Stack Tecnológico**  
- **Backend:** Python 3.11+, FastAPI, SQLModel, PyMySQL / MySQL, Pytest (`pytest-cov`), Ruff, Pyright.  
- **Frontend:** React, TypeScript, HTML5.  
- **Base de Datos:** MySQL (entorno principal y base de datos dedicada de pruebas, ej. `viajarg_test`).  
 **3. Estructura del Repositorio (Arquitectura en Capas)**  
   
 Respetar estrictamente la separación de responsabilidades. El backend sigue la arquitectura en capas (`api` -> `services` -> `repositories` -> `model`):  
```  
   
   
```  
viajarg/  
├── backend/  
│   ├── api/                      # Controladores HTTP (Routers) y DTOs  
│   │   ├── model/                # Esquemas Request / Response (Pydantic/SQLModel)  
│   │   │   ├── clients.py  
│   │   │   ├── packages.py  
│   │   │   ├── bookings.py  
│   │   │   ├── payments.py  
│   │   │   └── reports.py  
│   │   ├── clients.py            # Endpoints CRUD de /clients  
│   │   ├── packages.py           # Endpoints de /packages, destinos, transportes y cupos  
│   │   ├── bookings.py           # Endpoints de /bookings y gestión de estados  
│   │   ├── payments.py           # Endpoints de /payments y comprobantes  
│   │   └── reports.py            # Endpoints de /reports  
│   ├── model/                    # Entidades de dominio y tablas SQLModel (MySQL)  
│   │   ├── clients.py  
│   │   ├── packages.py  
│   │   ├── bookings.py  
│   │   └── payments.py  
│   ├── repositories/             # Capa de acceso a datos (SQLModel / MySQL)  
│   │   ├── database.py           # Motor MySQL y generador de sesión  
│   │   ├── seed.py               # Precarga idempotente de datos iniciales  
│   │   ├── clients.py            # ClientRepository  
│   │   ├── packages.py           # PackageRepository  
│   │   ├── bookings.py           # BookingRepository  
│   │   └── payments.py           # PaymentRepository  
│   ├── services/                 # Capa de Lógica y Reglas de Negocio  
│   │   ├── clients.py            # ClientServiceInterface / ClientService  
│   │   ├── packages.py           # PackageServiceInterface / PackageService  
│   │   ├── bookings.py           # BookingServiceInterface / BookingService  
│   │   ├── payments.py           # PaymentServiceInterface / PaymentService  
│   │   └── reports.py            # ReportServiceInterface / ReportService  
│   ├── tests/                    # Suite de pruebas automatizadas (Pytest)  
│   │   ├── api/                  # Tests de integración por router y reglas de negocio  
│   │   ├── services/             # Tests unitarios directos sobre la capa services  
│   │   └── conftest.py           # Fixtures (conexión a MySQL de pruebas y TestClient)  
│   ├── dependencies.py           # Inyección de dependencias centralizada (Annotated + Depends)  
│   ├── main.py                   # Inicialización de FastAPI, CORS, startup y routers  
│   ├── pyproject.toml            # Configuración de Ruff, Pyright y Pytest  
│   └── requirements.txt  
├── docs/                         # Documentación técnica del proyecto (Markdown)  
│   ├── architecture.md           # Arquitectura general, capas y flujo de datos  
│   ├── database.md               # Diagrama ER, tablas MySQL y script de seed  
│   ├── api.md                    # Referencia de endpoints, DTOs y códigos de estado  
│   ├── setup.md                  # Guía de instalación local (backend, frontend y tests)  
│   └── decisions/                # Decisiones técnicas y reglas de negocio (ADRs)  
└── frontend/                     # Aplicación React + TypeScript + HTML  
    ├── src/  
    │   ├── components/           # Componentes reutilizables de UI  
    │   ├── pages/                # Vistas por rol (Admin, Agent, Client)  
    │   ├── services/             # Clientes HTTP hacia la API FastAPI  
    │   ├── types/                # Interfaces y tipos TypeScript alineados con DTOs  
    │   └── hooks/                # Custom hooks  
    ├── index.html  
    └── package.json  
   
 **4. Reglas de Arquitectura y Código**  
   
 **Idioma y Nomenclatura**  
- **Respuestas de la IA:** Siempre en español.  
- **Código (variables, funciones, clases, tablas, endpoints, archivos):** Estrictamente en **inglés** (`snake_case` en Python, `camelCase` en TypeScript/React, `PascalCase` para clases y componentes).  
- **Comentarios y docstrings:** Estrictamente en **español**, claros y concisos, explicando el *porqué* de la lógica de negocio.  
 **Backend (FastAPI + SQLModel + MySQL)**  
- **Separación de capas estricta:**  
  - `api/` solo maneja HTTP (recibe DTOs, llama a `services`, devuelve DTOs y códigos de estado). Nunca accede directo a `repositories` ni a la sesión de DB.  
  - `services/` contiene toda la lógica de negocio (validación de cupos, cálculo de saldos, cambios de estado de reservas, prevención de sobreventas). Definir siempre la interfaz (`*ServiceInterface`) y su implementación (`*Service`).  
  - `repositories/` encapsula todas las consultas SQLModel contra MySQL.  
  - `dependencies.py` centraliza la inyección usando `Annotated` y `Depends`.  
- **Tipado estricto:** Todas las funciones deben tener *type hints* completos y pasar validación de **Pyright** y formato de **Ruff** sin errores.  
- **Integridad de negocio:** Toda operación que modifique cupos o registre pagos debe validar disponibilidad y consistencia antes de confirmar la transacción.  
 **Frontend (React + TypeScript + HTML)**  
- Prohibido usar `any` en TypeScript; definir interfaces explícitas en `src/types/` que reflejen los DTOs del backend.  
- Usar componentes funcionales y HTML semántico.  
- Separar la lógica de llamadas HTTP en `src/services/` (nunca hacer `fetch`/`axios` directo dentro de componentes de vista si puede abstraerse).  
 **5. Testing Obligatorio (Pytest >= 95%)**  
- **Cobertura mínima obligatoria: 95%** en el backend. Ninguna funcionalidad se considera terminada sin sus tests.  
- Cada nuevo endpoint o regla de negocio debe incluir:  
  - Tests de integración en `backend/tests/api/test_<modulo>.py` usando `TestClient`.  
  - Tests unitarios en `backend/tests/services/test_<modulo>_service.py` cubriendo casos de éxito, errores y bordes (ej. intento de sobreventa, pago mayor al saldo, cancelación con devolución de cupo).  
- Usar `conftest.py` conectado a una base de datos **MySQL** exclusiva para pruebas (por ejemplo `viajarg_test`, configurada vía variable de entorno), asegurando aislamiento entre tests mediante *rollback* de transacciones o limpieza de tablas al finalizar cada prueba. No usar SQLite.  
- Comando estándar de verificación:  
```  
pytest --cov=. --cov-report=term-missing --cov-fail-under=95    
      
   
```  
**6. Flujo de Trabajo de la IA**  
1. Antes de hacer cambios grandes o crear módulos nuevos, proponer brevemente el plan de archivos a crear/modificar.  
2. Al generar código backend, incluir siempre los tests correspondientes en `tests/` para mantener la cobertura por encima del 95%.  
3. Usar formato Conventional Commits para sugerir mensajes de commit (`feat:`, `fix:`, `test:`, `refactor:`, `docs:`).  

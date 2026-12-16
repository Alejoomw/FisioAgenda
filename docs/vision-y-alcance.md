# FisioAgenda — Visión y alcance

## 1. Visión del proyecto

FisioAgenda es un sistema de gestión y agendamiento de citas diseñado para apoyar las actividades administrativas de una fisioterapeuta que presta servicios domiciliarios en Anolaima, Cundinamarca, y sus alrededores.

El sistema permitirá centralizar la administración de pacientes, citas, servicios, ubicaciones y pagos mediante una aplicación web progresiva (PWA), optimizada para dispositivos móviles Android.

Su propósito es facilitar la organización de la actividad profesional, reducir la gestión manual de información y permitir el acceso a las funciones administrativas principales incluso en lugares con conectividad limitada o inexistente.

FisioAgenda tendrá un enfoque *offline-first*: permitirá trabajar con información almacenada localmente y sincronizar los cambios con el servidor cuando se recupere la conexión a Internet.

## 2. Usuarios del sistema

### 2.1. Usuaria administrativa

La fisioterapeuta será la única usuaria autorizada para acceder al panel administrativo.

Podrá gestionar pacientes, servicios, citas, ubicaciones, pagos, disponibilidad y consultar información sobre sus ingresos.

El acceso estará protegido mediante autenticación. También se contemplará un mecanismo de desbloqueo local para trabajar sin conexión.

### 2.2. Pacientes

Los pacientes no tendrán acceso directo al panel administrativo ni necesitarán instalar una aplicación.

El canal previsto para solicitar citas será WhatsApp. La fisioterapeuta será responsable de revisar las solicitudes y decidir si las acepta, rechaza o propone otro horario.

## 3. Alcance del producto

### 3.1. Funcionalidades contempladas para el prototipo 1

La primera versión estará enfocada en proporcionar una herramienta sencilla para la gestión administrativa de los servicios de fisioterapia domiciliaria.

Incluirá:

**Gestión de pacientes**
- Registrar, consultar, editar y desactivar pacientes.
- Administrar los datos de contacto y sus ubicaciones de atención.
- Asociar varias ubicaciones a un mismo paciente.

**Gestión de servicios**
- Registrar y administrar los servicios de fisioterapia.
- Establecer una duración predeterminada para cada servicio.

**Gestión de citas**
- Registrar citas manualmente.
- Consultar la agenda en vistas diaria, semanal y mensual.
- Gestionar solicitudes pendientes.
- Confirmar o rechazar solicitudes.
- Registrar el motivo de rechazo.
- Proponer horarios alternativos y esperar la respuesta del paciente.
- Cancelar citas conservando el motivo y el historial.
- Reprogramar citas.
- Marcar citas confirmadas como completadas.

**Disponibilidad y desplazamientos**
- Configurar horarios semanales de atención.
- Realizar ajustes de disponibilidad por día.
- Bloquear horarios y registrar disponibilidades excepcionales.
- Definir una duración predeterminada y permitir ajustes por cita.
- Configurar tiempos de desplazamiento entre citas y ajustarlos individualmente.
- Validar posibles cruces de horarios y tiempos insuficientes de desplazamiento.

**Ubicaciones**
- Administrar las ubicaciones de atención de cada paciente.
- Asociar una ubicación específica a cada cita.
- Consultar la ubicación mediante Google Maps cuando exista conexión.

**Pagos e ingresos**
- Registrar el valor acordado por cada cita.
- Registrar pagos completos en efectivo o transferencia.
- Consultar pagos pendientes.
- Consultar ingresos recibidos por día, semana y mes.
- Mantener el historial de pagos.

**Dashboard y notificaciones**
- Mostrar la agenda del día como elemento principal.
- Mostrar solicitudes pendientes y el estado de sincronización.
- Consultar indicadores básicos de ingresos y pagos pendientes.
- Incorporar un centro de notificaciones interno.
- Contemplar notificaciones del dispositivo Android cuando el navegador y los permisos lo permitan.

**WhatsApp**
- Preparar mensajes para aceptar, rechazar, cancelar o proponer horarios.
- Permitir abrir WhatsApp con el mensaje preparado para que la fisioterapeuta lo revise y envíe manualmente.

Esta versión no recibirá automáticamente mensajes entrantes de WhatsApp ni confirmará citas mediante una integración automatizada.

**Funcionamiento offline**
- Consultar información previamente sincronizada.
- Crear y editar pacientes.
- Registrar y modificar citas.
- Cancelar citas y registrar motivos.
- Consultar disponibilidad almacenada.
- Registrar pagos.
- Consultar información local de ingresos.
- Conservar los cambios pendientes de sincronización.
- Detectar conflictos al recuperar la conexión y permitir que la fisioterapeuta participe en su resolución.

Las funciones que dependen de servicios externos, como WhatsApp, Google Maps y la sincronización con el servidor, requerirán conexión a Internet.

### 3.2. Funcionalidades excluidas del prototipo 1

La primera versión no incluirá:

- Historias clínicas electrónicas.
- Registro de antecedentes médicos.
- Diagnósticos fisioterapéuticos.
- Evaluaciones clínicas.
- Seguimiento de evolución de tratamientos.
- Registro de gastos profesionales.
- Cálculo de ganancias netas.
- Gestión de múltiples fisioterapeutas.
- Aplicación independiente para pacientes.
- Recepción y procesamiento automático de solicitudes mediante WhatsApp Business Cloud API.

Estas funcionalidades podrán evaluarse en futuras versiones, siempre que exista una justificación y se definan previamente sus requisitos técnicos, funcionales, legales y de seguridad.

### 3.3. Funcionalidades candidatas y futuras

Se identifican las siguientes posibilidades, que no se consideran requisitos aprobados para el prototipo 1:

- Exportación de información a Excel o CSV.
- Copias de seguridad y recuperación de información.
- Registro de inasistencias.
- Búsqueda de citas por nombre del paciente.
- Registro de observaciones administrativas por cita.
- Registro de gastos y cálculo de ganancias netas.
- Automatización de la recepción y gestión de solicitudes mediante WhatsApp Business Cloud API.
- Automatización de recordatorios para pacientes.

Su inclusión dependerá de la viabilidad técnica, la utilidad para la fisioterapeuta y su aprobación.

## 4. Restricciones y consideraciones del proyecto

- La aplicación estará orientada principalmente a dispositivos Android.
- Existirá una sola usuaria administrativa.
- Se priorizarán tecnologías gratuitas y de código abierto.
- La aplicación deberá funcionar con conectividad limitada.
- Los cambios realizados sin conexión deberán conservarse hasta poder sincronizarlos.
- Una cita creada sin conexión no se considerará confirmada en el servidor hasta validar su disponibilidad.
- Los conflictos de sincronización no deberán resolverse mediante sobrescrituras silenciosas.
- Los datos personales deberán protegerse mediante mecanismos adecuados de autenticación, almacenamiento y seguridad.
- No se incluirá información clínica en el prototipo.
- Los datos utilizados en demostraciones, pruebas y documentación pública serán ficticios.

## 5. Tecnologías propuestas

Las tecnologías iniciales consideradas para el desarrollo son:

**Frontend**
- React.
- TypeScript.
- Vite.
- HTML y CSS.

**Backend**
- Python.
- FastAPI.
- SQLAlchemy.
- Pydantic.

**Base de datos e infraestructura**
- PostgreSQL.
- Supabase como alternativa inicial de infraestructura.

**Funcionamiento offline**
- Service Workers.
- IndexedDB.
- Estrategia de sincronización offline-first.

Estas tecnologías son propuestas iniciales y podrán modificarse si se identifica una justificación técnica o económica.

## 6. Objetivo del prototipo 1

Construir una primera versión navegable y funcional que permita validar el flujo de trabajo administrativo de la fisioterapeuta, especialmente la gestión de pacientes, citas, disponibilidad, ubicaciones y pagos.

El prototipo deberá facilitar la evaluación de la experiencia de uso en un dispositivo Android y permitir identificar ajustes necesarios antes de avanzar hacia una implementación de producción.

La aprobación de las funcionalidades por parte de la fisioterapeuta será un criterio importante para determinar la evolución del proyecto.

## 7. Criterios generales de éxito

Se considerará que el prototipo cumple su propósito cuando:

- Permita gestionar los pacientes y sus ubicaciones.
- Permita administrar citas y consultar la agenda.
- Facilite el registro y consulta de pagos.
- Permita utilizar las funciones administrativas principales sin conexión.
- Conserve los cambios locales y gestione adecuadamente su sincronización.
- Presente una interfaz comprensible y cómoda para utilizar desde Android.
- Permita a la fisioterapeuta evaluar los flujos de trabajo y proponer mejoras.
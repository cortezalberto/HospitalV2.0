# Sistema de Gestión Hospitalaria - Documentación Técnica

## Resumen Ejecutivo

El Sistema de Gestión Hospitalaria es una aplicación Java que implementa un modelo completo para la administración de citas médicas, pacientes, médicos y departamentos hospitalarios. El sistema utiliza varios patrones de diseño para garantizar una arquitectura robusta, escalable y mantenible.

**Características Principales:**
- Gestión integral de entidades hospitalarias (Hospital, Departamentos, Médicos, Pacientes, Salas)
- Sistema de citas médicas con validaciones de negocio complejas
- Persistencia de datos en formato CSV
- Arquitectura preparada para concurrencia (thread-safe)
- Patrones de diseño: Service, Strategy (Enums), Template Method (Herencia)
- Validaciones exhaustivas y manejo robusto de errores

## Estructura del Proyecto

```
HospitalconBUilder-main/
├── src/
│   ├── entidades/              # Capa de dominio (15 clases)
│   │   ├── Persona.java        # Clase abstracta base para personas
│   │   ├── Paciente.java       # Hereda de Persona
│   │   ├── Medico.java         # Hereda de Persona
│   │   ├── Hospital.java       # Entidad principal contenedora
│   │   ├── Departamento.java   # Organización por especialidades
│   │   ├── Sala.java           # Espacios físicos
│   │   ├── Cita.java           # Citas médicas con serialización
│   │   ├── HistoriaClinica.java # Registros médicos
│   │   ├── Matricula.java      # Validación de matrículas
│   │   ├── TipoSangre.java     # Enum tipos sanguíneos
│   │   ├── EspecialidadMedica.java # Enum especialidades
│   │   └── EstadoCita.java     # Enum estados de cita
│   ├── servicio/               # Capa de lógica de negocio
│   │   ├── Citaservice.java   # Interface del servicio (contrato)
│   │   ├── CitaManager.java    # Implementación del servicio
│   │   └── CitaException.java  # Excepción personalizada
│   ├── Main.java               # Punto de entrada y demostración
│   ├── README.md               # Documentación de usuario
│   ├── descripcion.md          # Este archivo
│   └── enunciado.md            # Especificaciones del ejercicio
├── out/                        # Archivos .class compilados
├── .idea/                      # Configuración IntelliJ IDEA
├── CLAUDE.md                   # Guía para Claude Code
├── Hospi.iml                   # Módulo IntelliJ (con Lombok 1.18.38)
└── citas_hospital.csv          # Archivo de persistencia
```

## Tecnologías y Herramientas

- **Lenguaje**: Java 8+
- **IDE**: IntelliJ IDEA
- **Build System**: Compilación manual con `javac` (sin Maven/Gradle)
- **Dependencias**: Lombok 1.18.38 (compile-time annotation processor)
- **Persistencia**: CSV con serialización/deserialización custom
- **Concurrencia**: ConcurrentHashMap para thread-safety

## Arquitectura del Sistema

### Patrones de Diseño Implementados

#### 1. Service Pattern
- **Interface**: `CitaService` - Define las operaciones de gestión de citas
- **Implementación**: `CitaManager` - Lógica de negocio para el manejo de citas
- **Propósito**: Separar la lógica de negocio de la presentación

#### 2. Manager Pattern
- **Clase**: `CitaManager` - Actúa como coordinador central para operaciones de citas
- **Responsabilidades**: Validación, programación, indexación y persistencia

#### 3. Exception Handling Pattern
- **Clase**: `CitaException` - Excepción personalizada para errores del dominio
- **Uso**: Manejo específico de errores relacionados con la gestión de citas

## Entidades del Sistema

### 1. Entidades Principales

#### Hospital
**Ubicación**: `src/entidades/Hospital.java`
**Propósito**: Entidad contenedora principal del sistema

**Atributos**:
- `nombre` (String, final): Nombre del hospital
- `direccion` (String, final): Dirección física
- `telefono` (String, final): Número de contacto
- `departamentos` (List<Departamento>): Departamentos del hospital
- `pacientes` (List<Paciente>): Pacientes registrados

**Relaciones**:
- **1:N** con Departamento (Un hospital tiene múltiples departamentos)
- **1:N** con Paciente (Un hospital atiende múltiples pacientes)

**Métodos Clave**:
- `agregarDepartamento(Departamento)`: Establece relación bidireccional
- `agregarPaciente(Paciente)`: Registra paciente en el hospital

#### Persona (Clase Abstracta)
**Ubicación**: `src/entidades/Persona.java`
**Propósito**: Clase base para entidades que representan personas

**Atributos**:
- `nombre` (String, final): Nombre de la persona
- `apellido` (String, final): Apellido
- `dni` (String, final): Documento Nacional de Identidad (7-8 dígitos)
- `fechaNacimiento` (LocalDate, final): Fecha de nacimiento
- `tipoSangre` (TipoSangre, final): Tipo sanguíneo

**Validaciones**:
- DNI: Formato `\d{7,8}` (7 u 8 dígitos)
- Campos no nulos ni vacíos
- Cálculo automático de edad

#### Paciente
**Ubicación**: `src/entidades/Paciente.java`
**Herencia**: Extiende de `Persona`

**Atributos Adicionales**:
- `historiaClinica` (HistoriaClinica, final): Historia médica del paciente
- `telefono` (String, final): Contacto telefónico
- `direccion` (String, final): Dirección de residencia
- `hospital` (Hospital): Hospital al que pertenece
- `citas` (List<Cita>): Historial de citas médicas

**Relaciones**:
- **N:1** con Hospital (Múltiples pacientes por hospital)
- **1:1** con HistoriaClinica (Cada paciente tiene una historia única)
- **1:N** con Cita (Un paciente puede tener múltiples citas)

#### Medico
**Ubicación**: `src/entidades/Medico.java`
**Herencia**: Extiende de `Persona`

**Atributos Adicionales**:
- `matricula` (Matricula, final): Matrícula profesional
- `especialidad` (EspecialidadMedica, final): Especialidad médica
- `departamento` (Departamento): Departamento al que pertenece
- `citas` (List<Cita>): Citas programadas

**Relaciones**:
- **N:1** con Departamento (Múltiples médicos por departamento)
- **1:1** con Matricula (Cada médico tiene una matrícula única)
- **1:N** con Cita (Un médico puede atender múltiples citas)

#### Departamento
**Ubicación**: `src/entidades/Departamento.java`
**Propósito**: Organización por especialidades médicas

**Atributos**:
- `nombre` (String, final): Nombre del departamento
- `especialidad` (EspecialidadMedica, final): Especialidad del departamento
- `hospital` (Hospital): Hospital al que pertenece
- `medicos` (List<Medico>): Médicos asignados
- `salas` (List<Sala>): Salas del departamento

**Relaciones**:
- **N:1** con Hospital (Múltiples departamentos por hospital)
- **1:N** con Medico (Un departamento tiene múltiples médicos)
- **1:N** con Sala (Un departamento maneja múltiples salas)

**Regla de Negocio**: La especialidad del departamento debe coincidir con la especialidad de los médicos asignados.

#### Sala
**Ubicación**: `src/entidades/Sala.java`
**Propósito**: Espacios físicos para consultas médicas

**Atributos**:
- `numero` (String, final): Identificador único de la sala
- `tipo` (String, final): Tipo de sala (consulta, cirugía, etc.)
- `departamento` (Departamento, final): Departamento propietario
- `citas` (List<Cita>): Citas programadas en la sala

**Relaciones**:
- **N:1** con Departamento (Múltiples salas por departamento)
- **1:N** con Cita (Una sala puede tener múltiples citas)

#### Cita
**Ubicación**: `src/entidades/Cita.java`
**Propósito**: Representa una cita médica programada

**Atributos**:
- `paciente` (Paciente, final): Paciente de la cita
- `medico` (Medico, final): Médico asignado
- `sala` (Sala, final): Sala donde se realizará
- `fechaHora` (LocalDateTime, final): Fecha y hora programada
- `costo` (BigDecimal, final): Costo de la consulta
- `estado` (EstadoCita): Estado actual de la cita
- `observaciones` (String): Notas adicionales

**Relaciones**:
- **N:1** con Paciente (Múltiples citas por paciente)
- **N:1** con Medico (Múltiples citas por médico)
- **N:1** con Sala (Múltiples citas por sala)

**Reglas de Negocio**:
- No se pueden programar citas en el pasado
- Separación mínima de 2 horas entre citas del mismo médico/sala
- La especialidad del médico debe coincidir con el departamento de la sala
- El costo debe ser mayor que cero

#### HistoriaClinica
**Ubicación**: `src/entidades/HistoriaClinica.java`
**Propósito**: Registro médico completo del paciente

**Atributos**:
- `numeroHistoria` (String, final): Identificador único (HC-DNI-AÑO)
- `paciente` (Paciente, final): Paciente propietario
- `fechaCreacion` (LocalDateTime, final): Fecha de creación
- `diagnosticos` (List<String>): Historial de diagnósticos
- `tratamientos` (List<String>): Tratamientos aplicados
- `alergias` (List<String>): Alergias conocidas

**Relaciones**:
- **1:1** con Paciente (Cada paciente tiene una historia única)

### 2. Entidades de Soporte

#### Matricula
**Ubicación**: `src/entidades/Matricula.java`
**Propósito**: Validación de matrícula profesional médica

**Atributos**:
- `numero` (String, final): Número de matrícula

**Validaciones**:
- Formato: `MP-\d{4,6}` (Ejemplo: MP-12345)

#### CitaException
**Ubicación**: `src/servicio/CitaException.java`
**Propósito**: Excepción personalizada para errores de negocio en citas

**Uso**:
- Errores de validación en programación de citas
- Conflictos de disponibilidad
- Incompatibilidad de especialidades
- Errores en persistencia CSV

#### CitaManager
**Ubicación**: `src/servicio/CitaManager.java`
**Propósito**: Gestor central de citas médicas

**Funcionalidades**:
- Programación de citas con validaciones completas
- Indexación múltiple (por paciente, médico, sala)
- Verificación de disponibilidad
- Persistencia en formato CSV
- Thread-safety con ConcurrentHashMap

**Algoritmos de Validación**:
- Disponibilidad temporal: Ventana de 2 horas entre citas
- Compatibilidad de especialidades
- Validación de fechas futuras

### 3. Enumeraciones

#### EspecialidadMedica
**Ubicación**: `src/entidades/EspecialidadMedica.java`
**Valores**:
- CARDIOLOGIA, NEUROLOGIA, PEDIATRIA
- TRAUMATOLOGIA, GINECOLOGIA, UROLOGIA
- OFTALMOLOGIA, DERMATOLOGIA, PSIQUIATRIA
- MEDICINA_GENERAL, CIRUGIA_GENERAL, ANESTESIOLOGIA

#### TipoSangre
**Ubicación**: `src/entidades/TipoSangre.java`
**Valores**: A+, A-, B+, B-, AB+, AB-, O+, O-

#### EstadoCita
**Ubicación**: `src/entidades/EstadoCita.java`
**Estados**: PROGRAMADA, EN_CURSO, COMPLETADA, CANCELADA, NO_ASISTIO

## Diagrama de Relaciones

```
Hospital (1) ──────────── (N) Departamento (1) ──────────── (N) Sala
    │                              │                              │
    │                              │                              │
    │                         (1)  │  (N)                        │
    │                              │                              │
    │                           Medico ──────────────────────────┐
    │                              │                              │
    │                              │                              │
(1) │ (N)                         │                              │
    │                              │ (N)                          │ (N)
    │                              │                              │
Paciente (1) ──── (1) HistoriaClinica     │                      │
    │                                      │                      │
    │                                      │                      │
    │ (1)                                  │                      │
    │                                      │                      │
    └──────────────── (N) Cita (N) ───────┴──────────────────────┘
```

## Persistencia de Datos

### Formato CSV
- **Archivo**: `citas_hospital.csv`
- **Estructura**: DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora,Costo,Estado,Observaciones
- **Serialización**: Método `toCsvString()` en clase Cita
- **Deserialización**: Método estático `fromCsvString()` con resolución de referencias

### Estrategias de Indexación
- **Por Paciente**: `Map<Paciente, List<Cita>>`
- **Por Médico**: `Map<Medico, List<Cita>>`
- **Por Sala**: `Map<Sala, List<Cita>>`

## Validaciones y Reglas de Negocio

### Validaciones de Entrada
1. **Strings**: No nulos, no vacíos después de trim()
2. **DNI**: Formato numérico de 7-8 dígitos
3. **Matrícula**: Formato MP-NNNN(N)(N)
4. **Fechas**: No permitidas en el pasado para citas
5. **Costos**: Valores positivos mayores que cero

### Reglas de Compatibilidad
1. **Especialidad-Departamento**: Médicos solo pueden trabajar en departamentos de su especialidad
2. **Departamento-Sala**: Salas pertenecen exclusivamente a un departamento
3. **Cita-Especialidad**: Solo se permiten citas entre médicos y salas del mismo departamento

### Reglas de Disponibilidad
1. **Separación Temporal**: Mínimo 2 horas entre citas del mismo médico
2. **Ocupación de Sala**: Mínimo 2 horas entre citas en la misma sala
3. **Unicidad**: No duplicación de citas en mismo momento

## Consideraciones de Diseño

### Thread Safety
- Uso de `ConcurrentHashMap` para colecciones compartidas
- Preparación para acceso concurrente futuro
- Operaciones atómicas en actualizaciones de índices

### Immutabilidad
- Atributos core marcados como `final`
- Listas expuestas como `Collections.unmodifiableList()`
- Validación en constructores

### Extensibilidad
- Uso de interfaces (`CitaService`)
- Jerarquía de herencia (`Persona`)
- Enumeraciones extensibles para nuevas especialidades/tipos

### Manejo de Errores
- Excepción personalizada `CitaException`
- Validación temprana con `Objects.requireNonNull()`
- Mensajes de error descriptivos

## Casos de Uso Principales

### 1. Registrar Paciente
**Flujo**:
1. Crear instancia de Paciente con datos personales
2. Sistema valida DNI (7-8 dígitos) y campos obligatorios
3. Sistema genera automáticamente HistoriaClinica con formato "HC-{DNI}-{AÑO}"
4. Agregar paciente al hospital mediante `hospital.agregarPaciente(paciente)`
5. Sistema establece relación bidireccional Hospital ↔ Paciente

**Resultado**: Paciente registrado con historia clínica activa

### 2. Asignar Médico a Departamento
**Flujo**:
1. Crear instancia de Medico con especialidad específica
2. Sistema valida matrícula (formato MP-NNNNN)
3. Agregar médico al departamento mediante `departamento.agregarMedico(medico)`
4. Sistema valida que `medico.especialidad == departamento.especialidad`
5. Sistema establece relación bidireccional Departamento ↔ Medico

**Resultado**: Médico asignado a departamento compatible

### 3. Programar Cita Médica
**Flujo**:
1. Invocar `citaManager.programarCita(paciente, medico, sala, fechaHora, costo)`
2. Sistema valida fecha futura y costo positivo
3. Sistema verifica disponibilidad del médico (ventana de 2 horas)
4. Sistema verifica disponibilidad de la sala (ventana de 2 horas)
5. Sistema valida compatibilidad de especialidades (médico ↔ sala.departamento)
6. Crear instancia de Cita con estado PROGRAMADA
7. Actualizar índices de CitaManager (por paciente, médico, sala)
8. Agregar cita a las listas de paciente, médico y sala

**Resultado**: Cita programada y registrada en todos los índices

### 4. Gestionar Historia Clínica
**Flujo**:
1. Obtener historia clínica mediante `paciente.getHistoriaClinica()`
2. Agregar diagnósticos mediante `historiaClinica.agregarDiagnostico(diagnostico)`
3. Agregar tratamientos mediante `historiaClinica.agregarTratamiento(tratamiento)`
4. Agregar alergias mediante `historiaClinica.agregarAlergia(alergia)`
5. Sistema valida que los datos no sean nulos ni vacíos

**Resultado**: Historia clínica actualizada con información médica

### 5. Consultar Agenda
**Flujo**:
1. **Por Paciente**: `citaManager.getCitasPorPaciente(paciente)` → O(1)
2. **Por Médico**: `citaManager.getCitasPorMedico(medico)` → O(1)
3. **Por Sala**: `citaManager.getCitasPorSala(sala)` → O(1)
4. Sistema retorna lista inmutable de citas

**Resultado**: Lista de citas filtrada según criterio

### 6. Persistir Datos (CSV)
**Flujo de Guardado**:
1. Invocar `citaManager.guardarCitas("citas_hospital.csv")`
2. Sistema itera todas las citas
3. Para cada cita, invocar `cita.toCsvString()`
4. Escribir línea CSV en archivo

**Flujo de Carga**:
1. Invocar `citaManager.cargarCitas(archivo, mapaPacientes, mapaMedicos, mapaSalas)`
2. Sistema lee línea por línea del archivo CSV
3. Para cada línea, invocar `Cita.fromCsvString(linea, maps...)`
4. Sistema resuelve referencias (paciente, médico, sala) mediante DNI/número
5. Reconstruir índices de CitaManager
6. Agregar citas a entidades relacionadas

**Resultado**: Datos persistidos/recuperados exitosamente

## Detalles de Implementación

### Validaciones en CitaManager

#### Validación Temporal
```java
private void validarCita(LocalDateTime fechaHora, BigDecimal costo) throws CitaException {
    if (fechaHora.isBefore(LocalDateTime.now())) {
        throw new CitaException("No se puede programar una cita en el pasado.");
    }
    if (costo.compareTo(BigDecimal.ZERO) <= 0) {
        throw new CitaException("El costo debe ser mayor que cero.");
    }
}
```

#### Validación de Disponibilidad
```java
private boolean esMedicoDisponible(Medico medico, LocalDateTime fechaHora) {
    List<Cita> citasExistentes = citasPorMedico.get(medico);
    if (citasExistentes != null) {
        for (Cita citaExistente : citasExistentes) {
            // Diferencia absoluta en horas
            long horasDiferencia = Math.abs(
                Duration.between(citaExistente.getFechaHora(), fechaHora).toHours()
            );
            if (horasDiferencia < 2) {
                return false; // Conflicto
            }
        }
    }
    return true;
}
```

#### Validación de Especialidad
```java
if (!medico.getEspecialidad().equals(sala.getDepartamento().getEspecialidad())) {
    throw new CitaException(
        "La especialidad del médico no coincide con el departamento de la sala."
    );
}
```

### Indexación en CitaManager

**Estructuras de Datos**:
```java
private final List<Cita> citas = new ArrayList<>();
private final Map<Paciente, List<Cita>> citasPorPaciente = new ConcurrentHashMap<>();
private final Map<Medico, List<Cita>> citasPorMedico = new ConcurrentHashMap<>();
private final Map<Sala, List<Cita>> citasPorSala = new ConcurrentHashMap<>();
```

**Actualización de Índices**:
```java
private void actualizarIndicePaciente(Paciente paciente, Cita cita) {
    citasPorPaciente.computeIfAbsent(paciente, k -> new ArrayList<>()).add(cita);
}
```

**Ventajas**:
- Consultas en tiempo constante O(1)
- Thread-safety con ConcurrentHashMap
- Sincronización automática con lista principal

### Serialización CSV

**Formato de Línea**:
```
DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora(ISO-8601),Costo,Estado,Observaciones
```

**Ejemplo Real**:
```csv
11111111,12345678,CARD-101,2025-09-30T10:00:00,150000.00,COMPLETADA,Paciente con antecedentes de hipertensión
```

**Manejo de Comas en Observaciones**:
- Guardar: Reemplazar `,` por `;` en observaciones
- Cargar: Reemplazar `;` por `,` al deserializar

## Métricas del Sistema

### Complejidad Temporal
- **Programar Cita**: O(n) donde n = citas del médico + citas de la sala
- **Consultar Citas por Entidad**: O(1) gracias a indexación
- **Guardar Citas**: O(n) donde n = total de citas
- **Cargar Citas**: O(n*m) donde n = líneas CSV, m = operaciones de resolución

### Complejidad Espacial
- **Lista Principal**: O(n) donde n = total de citas
- **Índices**: O(3n) = O(n) (tres índices con mismas citas)
- **Total**: O(4n) = O(n)

### Escalabilidad
- **Capacidad**: Sistema preparado para miles de citas sin degradación
- **Concurrencia**: ConcurrentHashMap permite acceso simultáneo seguro
- **Persistencia**: Formato CSV ligero y portable

## Ejecución del Sistema

### Compilación
```bash
# Desde el directorio raíz del proyecto
javac -d out src/*.java src/entidades/*.java src/servicio/*.java
```

### Ejecución
```bash
java -cp out Main
```

### Salida Esperada
El programa Main ejecuta automáticamente:
1. ✅ Inicialización de Hospital Central con 3 departamentos
2. ✅ Registro de 3 médicos especialistas
3. ✅ Registro de 3 pacientes con historias clínicas
4. ✅ Programación de 3 citas médicas
5. ✅ Consultas del sistema (departamentos, personal, citas)
6. ✅ Guardado/carga de citas en CSV
7. ✅ Validaciones de reglas de negocio (errores controlados)
8. ✅ Estadísticas finales del sistema

## Patrones y Buenas Prácticas Aplicadas

### SOLID Principles
- **S** (Single Responsibility): Cada clase tiene una responsabilidad clara
- **O** (Open/Closed): Enums permiten extensión sin modificación
- **L** (Liskov Substitution): Paciente y Medico sustituyen a Persona correctamente
- **I** (Interface Segregation): CitaService define contrato específico
- **D** (Dependency Inversion): CitaManager depende de abstracciones (interface)

### Otros Principios
- **DRY**: Clase Persona evita duplicación en Paciente y Medico
- **Fail-Fast**: Validaciones tempranas con Objects.requireNonNull()
- **Defensive Copying**: Listas retornadas como Collections.unmodifiableList()
- **Null Safety**: Validación exhaustiva de nulos en constructores

## Posibles Extensiones

### Funcionalidades Adicionales
1. **Recordatorios**: Sistema de notificaciones para citas próximas
2. **Cancelaciones**: Flujo completo de cancelación con políticas
3. **Reprogramación**: Cambio de fecha/hora con validaciones
4. **Búsqueda Avanzada**: Filtros por fecha, especialidad, estado
5. **Reportes**: Estadísticas de ocupación, productividad, ingresos
6. **Historial de Cambios**: Audit log de modificaciones de citas

### Mejoras Técnicas
1. **Base de Datos**: Migración a PostgreSQL/MySQL
2. **API REST**: Exposición de servicios mediante Spring Boot
3. **UI Web**: Frontend con React/Angular
4. **Autenticación**: Sistema de usuarios y roles (médicos, recepcionistas, admin)
5. **Testing**: JUnit + Mockito para tests unitarios
6. **CI/CD**: Pipeline de integración continua

## Conclusión

El Sistema de Gestión Hospitalaria implementa una arquitectura sólida que balancea simplicidad y robustez. La combinación de patrones de diseño, validaciones exhaustivas y manejo de relaciones bidireccionales proporciona una base confiable para operaciones hospitalarias críticas.

**Aspectos Destacados**:
- ✅ Separación clara de responsabilidades (entidades vs. servicios)
- ✅ Validaciones robustas en múltiples niveles
- ✅ Indexación eficiente para consultas rápidas
- ✅ Thread-safety preparada para concurrencia
- ✅ Persistencia simple pero efectiva (CSV)
- ✅ Código mantenible y extensible

La preparación para concurrencia mediante ConcurrentHashMap y la estrategia de persistencia CSV hacen del sistema una solución práctica y escalable, lista para evolucionar hacia implementaciones más complejas con bases de datos relacionales o arquitecturas distribuidas.
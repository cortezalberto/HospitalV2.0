# Sistema de Gestión Hospitalaria - Enunciado del Ejercicio

## Contexto del Problema

El **Hospital Central** necesita modernizar su sistema de gestión y ha contratado su empresa de desarrollo para crear un **Sistema de Gestión Hospitalaria** integral. Actualmente, el hospital maneja sus operaciones de forma manual, lo que genera ineficiencias, errores en la programación de citas, y dificultades para mantener historias clínicas actualizadas.

El hospital cuenta con múltiples departamentos especializados, cada uno con su propio personal médico y salas específicas. La dirección del hospital requiere un sistema que no solo automatice la gestión de citas, sino que también garantice la integridad de los datos médicos y proporcione herramientas de análisis para la toma de decisiones administrativas.

**Problemáticas Actuales del Hospital:**
- Conflictos de horarios en la programación de citas
- Dificultad para rastrear historias clínicas de pacientes
- Incompatibilidad entre especialidades médicas y salas disponibles
- Falta de reportes estadísticos para análisis de operaciones
- Pérdida de información por manejo manual de registros

## Objetivo General

Desarrollar una aplicación Java robusta que modele un sistema hospitalario completo, implementando:
- **Buenas prácticas de POO**: Herencia, polimorfismo, encapsulación
- **Patrones de diseño**: Service, Strategy, Template Method
- **Gestión de datos**: Persistencia, validaciones, integridad referencial
- **Arquitectura escalable**: Separación de responsabilidades, thread-safety

## Competencias a Evaluar

### Técnicas
- Programación Orientada a Objetos avanzada
- Implementación de patrones de diseño
- Manejo de excepciones y validaciones
- Persistencia de datos y serialización
- Arquitectura de software en capas

### Profesionales
- Análisis de requerimientos complejos
- Modelado de dominios de negocio
- Documentación técnica
- Resolución de problemas algorítmicos
- Consideraciones de escalabilidad y mantenibilidad

## Requerimientos Funcionales

### 1. Gestión de Entidades Principales

#### 1.1 Hospital
- **Atributos obligatorios**:
  - `nombre` (String, final): Denominación oficial del hospital
  - `direccion` (String, final): Dirección física completa
  - `telefono` (String, final): Número de contacto principal
  - `departamentos` (List<Departamento>): Colección de departamentos médicos
  - `pacientes` (List<Paciente>): Registro de pacientes del hospital

- **Funcionalidades detalladas**:
  - **Gestión de Departamentos**:
    - Método `agregarDepartamento(Departamento)` con validación de duplicados
    - Establecimiento automático de relación bidireccional Hospital ↔ Departamento
    - Acceso de solo lectura a la lista de departamentos
  - **Registro de Pacientes**:
    - Método `agregarPaciente(Paciente)` con validación de DNI único
    - Asignación automática del hospital al paciente
    - Generación automática de historia clínica
  - **Validaciones**: Todos los campos String deben ser no nulos y no vacíos

**Ejemplo de implementación esperada:**
```java
Hospital hospital = new Hospital("Hospital Central", "Av. Libertador 1234", "011-4567-8901");
// hospital.agregarDepartamento(cardiologia); // Establece relación bidireccional
```

#### 1.2 Departamento
- **Atributos obligatorios**:
  - `nombre` (String, final): Nombre descriptivo del departamento
  - `especialidad` (EspecialidadMedica, final): Especialidad médica específica
  - `hospital` (Hospital): Hospital al que pertenece (relación bidireccional)
  - `medicos` (List<Medico>): Médicos asignados al departamento
  - `salas` (List<Sala>): Salas administradas por el departamento

- **Funcionalidades detalladas**:
  - **Gestión de Médicos**:
    - Método `agregarMedico(Medico)` con validación de especialidad compatible
    - Solo permite médicos cuya especialidad coincida con la del departamento
    - Establecimiento automático de relación bidireccional
  - **Gestión de Salas**:
    - Método `crearSala(String numero, String tipo)` que retorna la sala creada
    - Asignación automática del departamento a la sala
    - Validación de números de sala únicos dentro del departamento
  - **Restricciones de Negocio**:
    - Cardiólogos solo en departamento de Cardiología
    - Pediatras solo en departamento de Pediatría
    - etc.

**Ejemplo de implementación esperada:**
```java
Departamento cardiologia = new Departamento("Cardiología", EspecialidadMedica.CARDIOLOGIA);
cardiologia.agregarMedico(cardiologo); // Valida que cardiologo.especialidad == CARDIOLOGIA
Sala consultorio = cardiologia.crearSala("CARD-101", "Consultorio");
```

#### 1.3 Personas del Sistema

##### Clase Base: Persona (Abstracta)
- **Atributos protegidos (final)**:
  - `nombre` (String): Nombre de la persona
  - `apellido` (String): Apellido de la persona
  - `dni` (String): Documento Nacional de Identidad (7-8 dígitos)
  - `fechaNacimiento` (LocalDate): Fecha de nacimiento
  - `tipoSangre` (TipoSangre): Tipo sanguíneo (enum)

- **Métodos públicos obligatorios**:
  - `getNombre()`, `getApellido()`, `getDni()`: Getters básicos
  - `getFechaNacimiento()`, `getTipoSangre()`: Getters de datos médicos
  - `getNombreCompleto()`: Retorna "nombre apellido"
  - `getEdad()`: Calcula edad actual basada en fechaNacimiento
  - `toString()`: Representación textual completa

- **Validaciones implementadas**:
  - DNI: Regex `\d{7,8}` (exactamente 7 u 8 dígitos)
  - Strings: No nulos, no vacíos después de `trim()`
  - Fechas: No nulas, fechas válidas
  - Uso de `Objects.requireNonNull()` para null-safety

**Ejemplo de constructor esperado:**
```java
public Persona(String nombre, String apellido, String dni,
               LocalDate fechaNacimiento, TipoSangre tipoSangre) {
    this.nombre = validarString(nombre, "El nombre no puede ser nulo ni vacío");
    this.dni = validarDni(dni);
    // ... más validaciones
}
```

##### Paciente (hereda de Persona)
- **Atributos adicionales (final)**:
  - `telefono` (String): Número de contacto del paciente
  - `direccion` (String): Dirección de residencia
  - `historiaClinica` (HistoriaClinica): Historia médica personal (creada automáticamente)
  - `hospital` (Hospital): Hospital donde está registrado
  - `citas` (List<Cita>): Historial de citas médicas

- **Funcionalidades específicas**:
  - **Constructor**: Crea automáticamente la historia clínica al instanciar
  - **Gestión de Hospital**: Método `setHospital()` con relación bidireccional
  - **Gestión de Citas**: Método `addCita()` para agregar citas al historial
  - **Acceso de Solo Lectura**: `getCitas()` retorna lista inmutable

**Ejemplo de implementación esperada:**
```java
Paciente paciente = new Paciente("María", "López", "12345678",
                                LocalDate.of(1985, 12, 5), TipoSangre.A_POSITIVO,
                                "011-1111-1111", "Calle Falsa 123");
// La historia clínica se crea automáticamente en el constructor
assert paciente.getHistoriaClinica().getNumeroHistoria().startsWith("HC-12345678");
```

##### Médico (hereda de Persona)
- **Atributos adicionales (final)**:
  - `matricula` (Matricula): Matrícula profesional (clase separada con validación)
  - `especialidad` (EspecialidadMedica): Especialidad médica específica
  - `departamento` (Departamento): Departamento donde trabaja
  - `citas` (List<Cita>): Agenda de citas programadas

- **Funcionalidades específicas**:
  - **Validación de Matrícula**: Formato obligatorio "MP-" seguido de 4-6 dígitos
  - **Asignación de Departamento**: Método `setDepartamento()` con validación de especialidad
  - **Gestión de Citas**: Método `addCita()` para agregar citas a la agenda
  - **Restricción de Especialidad**: Solo puede trabajar en departamento compatible

**Ejemplo de implementación esperada:**
```java
Medico cardiologo = new Medico("Carlos", "González", "87654321",
                              LocalDate.of(1975, 5, 15), TipoSangre.A_POSITIVO,
                              "MP-12345", EspecialidadMedica.CARDIOLOGIA);
// Solo puede ser asignado a departamento de cardiología
cardiologia.agregarMedico(cardiologo); // ✓ Válido
pediatria.agregarMedico(cardiologo);   // ✗ Lanza excepción
```

#### 1.4 Historia Clínica
- **Atributos obligatorios (final)**:
  - `numeroHistoria` (String): Identificador único generado automáticamente
  - `paciente` (Paciente): Paciente propietario de la historia
  - `fechaCreacion` (LocalDateTime): Timestamp de creación automática
  - `diagnosticos` (List<String>): Lista de diagnósticos médicos
  - `tratamientos` (List<String>): Lista de tratamientos aplicados
  - `alergias` (List<String>): Lista de alergias conocidas

- **Funcionalidades detalladas**:
  - **Generación Automática de ID**: Formato "HC-{DNI}-{AÑO}"
    - Ejemplo: "HC-12345678-2024"
  - **Gestión de Diagnósticos**:
    - `agregarDiagnostico(String)`: Valida que no sea nulo/vacío
    - `getDiagnosticos()`: Retorna lista inmutable
  - **Gestión de Tratamientos**:
    - `agregarTratamiento(String)`: Valida que no sea nulo/vacío
    - `getTratamientos()`: Retorna lista inmutable
  - **Gestión de Alergias**:
    - `agregarAlergia(String)`: Valida que no sea nulo/vacío
    - `getAlergias()`: Retorna lista inmutable
  - **Relación 1:1**: Cada paciente tiene exactamente una historia clínica

**Ejemplo de implementación esperada:**
```java
// Se crea automáticamente en el constructor de Paciente
HistoriaClinica historia = paciente.getHistoriaClinica();
historia.agregarDiagnostico("Hipertensión arterial");
historia.agregarTratamiento("Enalapril 10mg");
historia.agregarAlergia("Penicilina");

// El número se genera automáticamente: "HC-12345678-2024"
assert historia.getNumeroHistoria().equals("HC-" + paciente.getDni() + "-" + LocalDateTime.now().getYear());
```

#### 1.5 Sala
- **Atributos obligatorios (final)**:
  - `numero` (String): Identificador único de la sala (ej: "CARD-101", "PED-201")
  - `tipo` (String): Tipo de sala (ej: "Consultorio", "Quirófano", "Emergencias")
  - `departamento` (Departamento): Departamento propietario (relación inmutable)
  - `citas` (List<Cita>): Agenda de citas programadas en la sala

- **Funcionalidades específicas**:
  - **Pertenencia Exclusiva**: Una sala pertenece a un solo departamento
  - **Agenda de Citas**: Método `addCita()` para agregar citas
  - **Acceso de Solo Lectura**: `getCitas()` retorna lista inmutable
  - **Validaciones**: Número y tipo no nulos ni vacíos
  - **Nomenclatura Sugerida**:
    - Cardiología: "CARD-XXX"
    - Pediatría: "PED-XXX"
    - Traumatología: "TRAUMA-XXX"

**Ejemplo de implementación esperada:**
```java
// Creada desde el departamento
Sala consultorio = cardiologia.crearSala("CARD-101", "Consultorio");
Sala quirofano = cardiologia.crearSala("CARD-102", "Quirófano");

// Validación automática en constructor
assert consultorio.getDepartamento().equals(cardiologia);
assert consultorio.getNumero().equals("CARD-101");
```

#### 1.6 Cita Médica
- **Atributos obligatorios (final para core, mutables para estado)**:
  - `paciente` (Paciente, final): Paciente de la cita
  - `medico` (Medico, final): Médico asignado
  - `sala` (Sala, final): Sala donde se realizará
  - `fechaHora` (LocalDateTime, final): Fecha y hora programada
  - `costo` (BigDecimal, final): Costo de la consulta
  - `estado` (EstadoCita): Estado actual (mutable)
  - `observaciones` (String): Notas médicas (mutable)

- **Ciclo de Vida de Estados**:
  - **PROGRAMADA** → **EN_CURSO** → **COMPLETADA**
  - **PROGRAMADA** → **CANCELADA**
  - **PROGRAMADA** → **NO_ASISTIO**
  - Estado inicial siempre: `EstadoCita.PROGRAMADA`

- **Funcionalidades específicas**:
  - **Gestión de Estado**: `setEstado(EstadoCita)` con validación
  - **Observaciones**: `setObservaciones(String)` acepta null (convierte a "")
  - **Serialización CSV**: `toCsvString()` genera línea CSV
  - **Deserialización CSV**: `fromCsvString(String, Maps...)` método estático
  - **Validaciones Core**: Todos los objetos no nulos, fechas futuras, costos positivos

- **Formato CSV Específico**:
  ```
  DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora,Costo,Estado,Observaciones
  12345678,87654321,CARD-101,2024-01-15T10:00:00,150000.00,COMPLETADA,Control rutinario
  ```

**Ejemplo de implementación esperada:**
```java
Cita cita = new Cita(paciente, medico, sala,
                    LocalDateTime.of(2024, 12, 15, 10, 0),
                    new BigDecimal("150000.00"));

assert cita.getEstado() == EstadoCita.PROGRAMADA; // Estado inicial
cita.setEstado(EstadoCita.COMPLETADA);
cita.setObservaciones("Paciente con antecedentes de hipertensión");

// Serialización
String csv = cita.toCsvString();
// "12345678,87654321,CARD-101,2024-12-15T10:00:00,150000.00,COMPLETADA,Paciente con antecedentes de hipertensión"
```

### 2. Gestión de Citas (Service Pattern)

#### 2.1 Interface CitaService
**Signatura obligatoria de métodos**:
```java
public interface CitaService {
    // Operación principal: programar cita con validaciones completas
    Cita programarCita(Paciente paciente, Medico medico, Sala sala,
                      LocalDateTime fechaHora, BigDecimal costo) throws CitaException;

    // Consultas por entidad (retornan listas inmutables)
    List<Cita> getCitasPorPaciente(Paciente paciente);
    List<Cita> getCitasPorMedico(Medico medico);
    List<Cita> getCitasPorSala(Sala sala);

    // Persistencia (manejo de excepciones estándar)
    void guardarCitas(String filename) throws IOException;
    void cargarCitas(String filename, Map<String, Paciente> pacientes,
                    Map<String, Medico> medicos, Map<String, Sala> salas)
            throws IOException, ClassNotFoundException, CitaException;
}
```

#### 2.2 Implementación CitaManager
- **Estructuras de Datos Obligatorias**:
  - `List<Cita> citas`: Lista principal de todas las citas
  - `Map<Paciente, List<Cita>> citasPorPaciente`: Índice para consultas por paciente
  - `Map<Medico, List<Cita>> citasPorMedico`: Índice para consultas por médico
  - `Map<Sala, List<Cita>> citasPorSala`: Índice para consultas por sala
  - **Obligatorio**: Usar `ConcurrentHashMap` para thread-safety

- **Algoritmo de Validación `programarCita()`**:
  1. **Validar datos básicos**: fecha futura, costo positivo
  2. **Verificar disponibilidad médico**: no hay citas en ventana de ±2 horas
  3. **Verificar disponibilidad sala**: no hay citas en ventana de ±2 horas
  4. **Validar especialidad**: `medico.especialidad == sala.departamento.especialidad`
  5. **Crear cita** y actualizar todos los índices
  6. **Actualizar entidades**: agregar cita a paciente, médico y sala

- **Algoritmo de Disponibilidad** (médico y sala):
  ```java
  private boolean esMedicoDisponible(Medico medico, LocalDateTime fechaHora) {
      List<Cita> citasExistentes = citasPorMedico.get(medico);
      if (citasExistentes != null) {
          for (Cita citaExistente : citasExistentes) {
              // Calcular diferencia en horas entre fechas
              if (Math.abs(Duration.between(citaExistente.getFechaHora(), fechaHora).toHours()) < 2) {
                  return false; // Conflicto: menos de 2 horas de separación
              }
          }
      }
      return true;
  }
  ```

- **Persistencia CSV**:
  - **Guardar**: Iterar `citas` y escribir `cita.toCsvString()` por línea
  - **Cargar**: Leer línea por línea, usar `Cita.fromCsvString()` con maps de resolución
  - **Reconstrucción**: Limpiar todas las estructuras, reconstruir índices
  - **Manejo de Errores**: `CitaException` para errores de formato/referencias

## Requerimientos No Funcionales

### 3. Reglas de Negocio (Obligatorias)

#### 3.1 Validaciones de Citas
- **Validación Temporal**:
  ```java
  if (fechaHora.isBefore(LocalDateTime.now())) {
      throw new CitaException("No se puede programar una cita en el pasado.");
  }
  ```

- **Validación de Disponibilidad Médica**:
  - **Regla**: Separación mínima de 2 horas entre citas del mismo médico
  - **Lógica**: `|fechaNueva - fechaExistente| >= 2 horas`
  - **Ejemplo**: Si médico tiene cita a las 10:00, no puede tener otra hasta las 12:00

- **Validación de Disponibilidad de Sala**:
  - **Regla**: Separación mínima de 2 horas entre citas en la misma sala
  - **Lógica**: `|fechaNueva - fechaExistente| >= 2 horas`
  - **Razón**: Tiempo para limpieza, preparación y desinfeccción

- **Validación de Compatibilidad de Especialidad**:
  ```java
  if (!medico.getEspecialidad().equals(sala.getDepartamento().getEspecialidad())) {
      throw new CitaException("La especialidad del médico no coincide con el departamento de la sala.");
  }
  ```
  - **Cardiólogo** solo puede atender en salas del **Departamento de Cardiología**
  - **Pediatra** solo puede atender en salas del **Departamento de Pediatría**
  - etc.

- **Validación Económica**:
  ```java
  if (costo.compareTo(BigDecimal.ZERO) <= 0) {
      throw new CitaException("El costo debe ser mayor que cero.");
  }
  ```

#### 3.2 Validaciones de Datos (Implementación Obligatoria)

**Método de Validación de Strings** (usar en todas las clases):
```java
private String validarString(String valor, String mensajeError) {
    Objects.requireNonNull(valor, mensajeError);
    if (valor.trim().isEmpty()) {
        throw new IllegalArgumentException(mensajeError);
    }
    return valor;
}
```

**Validación de DNI** (usar en clase Persona):
```java
private String validarDni(String dni) {
    Objects.requireNonNull(dni, "El DNI no puede ser nulo");
    if (!dni.matches("\\d{7,8}")) {
        throw new IllegalArgumentException("El DNI debe tener 7 u 8 dígitos");
    }
    return dni;
}
```

**Validación de Matrícula** (usar en clase Matricula):
```java
private String validarMatricula(String numero) {
    Objects.requireNonNull(numero, "El número de matrícula no puede ser nulo");
    if (!numero.matches("MP-\\d{4,6}")) {
        throw new IllegalArgumentException("Formato de matrícula inválido. Debe ser como MP-12345");
    }
    return numero;
}
```

**Validaciones de Referencias** (usar en métodos de carga CSV):
- Verificar que paciente exista en mapa antes de crear cita
- Verificar que médico exista en mapa antes de crear cita
- Verificar que sala exista en mapa antes de crear cita
- Lanzar `CitaException` con mensaje específico si falta alguna referencia

### 4. Patrones de Diseño a Implementar (Obligatorios)

#### 4.1 Service Pattern
- **Propósito**: Encapsular lógica de negocio compleja
- **Interface `CitaService`**:
  - Define **contratos** de operaciones (qué hace)
  - **No implementa** lógica (solo firmas de métodos)
  - Permite **intercambio** de implementaciones
  - **Ubicación**: Paquete `servicio`

- **Implementación `CitaManager`**:
  - **Implementa** toda la lógica de negocio (cómo lo hace)
  - **Gestiona** estructuras de datos internas
  - **Valida** reglas de negocio antes de operar
  - **Mantiene** consistencia de datos
  - **Ubicación**: Paquete `servicio`

**Beneficios del Patrón**:
- **Separación**: Lógica vs. Presentación
- **Testabilidad**: Fácil crear mocks de `CitaService`
- **Mantenibilidad**: Cambios en lógica no afectan presentación

#### 4.2 Strategy Pattern (mediante Enums)
- **Enumeración `TipoSangre`**:
  - Encapsula **descripción** de cada tipo ("A+", "B-", etc.)
  - Método `getDescripcion()` para representación amigable
  - **Evita** strings mágicos y errores de tipeo

- **Enumeración `EspecialidadMedica`**:
  - Define **especialidades válidas** del hospital
  - Método `getDescripcion()` para nombres completos
  - **Garantiza** consistencia en todo el sistema

- **Enumeración `EstadoCita`**:
  - Define **estados válidos** y transiciones
  - Evita estados inválidos como "En Progreso" vs "EN_CURSO"
  - **Facilita** validaciones de ciclo de vida

**Implementación Obligatoria**:
```java
public enum TipoSangre {
    A_POSITIVO("A+"), A_NEGATIVO("A-"),
    B_POSITIVO("B+"), B_NEGATIVO("B-"),
    AB_POSITIVO("AB+"), AB_NEGATIVO("AB-"),
    O_POSITIVO("O+"), O_NEGATIVO("O-");

    private final String descripcion;

    TipoSangre(String descripcion) {
        this.descripcion = descripcion;
    }

    public String getDescripcion() {
        return descripcion;
    }
}
```

#### 4.3 Template Method (mediante Herencia)
- **Clase Abstracta `Persona`**:
  - Define **estructura común** para todas las personas
  - Implementa **comportamiento compartido** (getters, validaciones)
  - **Fuerza** implementación de validaciones en constructor
  - **Proporciona** métodos utilitarios (`getNombreCompleto()`, `getEdad()`)

- **Clases Concretas `Paciente` y `Medico`**:
  - **Extienden** comportamiento base de `Persona`
  - **Agregan** atributos específicos de su rol
  - **Mantienen** consistencia en validaciones
  - **Reutilizan** lógica común sin duplicación

**Beneficios del Patrón**:
- **DRY**: Don't Repeat Yourself - no duplicar validaciones
- **Consistencia**: Todas las personas siguen mismas reglas
- **Mantenibilidad**: Cambios en validaciones se propagan automáticamente

### 5. Persistencia de Datos (Implementación Detallada)

#### 5.1 Formato CSV Estricto
**Estructura Obligatoria** (sin espacios adicionales):
```
DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora,Costo,Estado,Observaciones
12345678,87654321,CARD-101,2024-01-15T10:00:00,150000.00,COMPLETADA,Control rutinario
23456789,98765432,PED-201,2024-01-16T14:30:00,80000.00,EN_CURSO,Vacunas
```

**Método `toCsvString()` en Cita**:
```java
public String toCsvString() {
    return String.format("%s,%s,%s,%s,%s,%s,%s",
            paciente.getDni(),
            medico.getDni(),
            sala.getNumero(),
            fechaHora.toString(),  // ISO-8601 format
            costo.toString(),
            estado.name(),         // Enum name
            observaciones.replaceAll(",", ";"));  // Escape commas
}
```

**Método `fromCsvString()` estático en Cita**:
```java
public static Cita fromCsvString(String csvString,
                                Map<String, Paciente> pacientes,
                                Map<String, Medico> medicos,
                                Map<String, Sala> salas) throws CitaException {
    String[] values = csvString.split(",");
    if (values.length != 7) {
        throw new CitaException("Formato de CSV inválido para Cita: " + csvString);
    }

    // Resolver referencias o lanzar CitaException si no existen
    Paciente paciente = pacientes.get(values[0]);
    if (paciente == null) {
        throw new CitaException("Paciente no encontrado: " + values[0]);
    }
    // ... similar para medico y sala

    // Parsear fecha, costo, estado
    LocalDateTime fechaHora = LocalDateTime.parse(values[3]);
    BigDecimal costo = new BigDecimal(values[4]);
    EstadoCita estado = EstadoCita.valueOf(values[5]);
    String observaciones = values[6].replaceAll(";", ",");  // Unescape

    Cita cita = new Cita(paciente, medico, sala, fechaHora, costo);
    cita.setEstado(estado);
    cita.setObservaciones(observaciones);
    return cita;
}
```

**Manejo de Errores Obligatorio**:
- `CitaException` para errores de formato CSV
- `CitaException` para referencias no encontradas
- `IOException` para errores de archivo
- **Logs de error** informativos con línea problemática

#### 5.2 Indexación para Rendimiento
**Estructuras Obligatorias en CitaManager**:
```java
public class CitaManager implements CitaService {
    private final List<Cita> citas = new ArrayList<>();

    // Índices para consultas O(1) en lugar de O(n)
    private final Map<Paciente, List<Cita>> citasPorPaciente = new ConcurrentHashMap<>();
    private final Map<Medico, List<Cita>> citasPorMedico = new ConcurrentHashMap<>();
    private final Map<Sala, List<Cita>> citasPorSala = new ConcurrentHashMap<>();
}
```

**Actualización de Índices** (llamar en `programarCita()`):
```java
private void actualizarIndicePaciente(Paciente paciente, Cita cita) {
    List<Cita> citasPaciente = citasPorPaciente.get(paciente);
    if (citasPaciente == null) {
        citasPaciente = new ArrayList<>();
        citasPorPaciente.put(paciente, citasPaciente);
    }
    citasPaciente.add(cita);
}
// ... métodos similares para médico y sala
```

**Ventajas de la Indexación**:
- **Consultas rápidas**: O(1) vs O(n) en búsquedas
- **Escalabilidad**: Eficiente con miles de citas
- **Thread-safety**: `ConcurrentHashMap` permite acceso concurrente
- **Consistencia**: Índices siempre sincronizados con datos principales

## Enumeraciones Requeridas (Implementación Exacta)

### 6.1 TipoSangre
```java
public enum TipoSangre {
    A_POSITIVO("A+"),
    A_NEGATIVO("A-"),
    B_POSITIVO("B+"),
    B_NEGATIVO("B-"),
    AB_POSITIVO("AB+"),
    AB_NEGATIVO("AB-"),
    O_POSITIVO("O+"),
    O_NEGATIVO("O-");

    private final String descripcion;

    TipoSangre(String descripcion) {
        this.descripcion = descripcion;
    }

    public String getDescripcion() {
        return descripcion;
    }
}
```

### 6.2 EspecialidadMedica
```java
public enum EspecialidadMedica {
    CARDIOLOGIA("Cardiología"),
    NEUROLOGIA("Neurología"),
    PEDIATRIA("Pediatría"),
    TRAUMATOLOGIA("Traumatología"),
    GINECOLOGIA("Ginecología"),
    UROLOGIA("Urología"),
    OFTALMOLOGIA("Oftalmología"),
    DERMATOLOGIA("Dermatología"),
    PSIQUIATRIA("Psiquiatría"),
    MEDICINA_GENERAL("Medicina General"),
    CIRUGIA_GENERAL("Cirugía General"),
    ANESTESIOLOGIA("Anestesiología");

    private final String descripcion;

    EspecialidadMedica(String descripcion) {
        this.descripcion = descripcion;
    }

    public String getDescripcion() {
        return descripcion;
    }
}
```

### 6.3 EstadoCita
```java
public enum EstadoCita {
    PROGRAMADA("Programada"),
    EN_CURSO("En Curso"),
    COMPLETADA("Completada"),
    CANCELADA("Cancelada"),
    NO_ASISTIO("No Asistió");

    private final String descripcion;

    EstadoCita(String descripcion) {
        this.descripcion = descripcion;
    }

    public String getDescripcion() {
        return descripcion;
    }
}
```

**Notas de Implementación**:
- **Obligatorio**: Todas las enums deben tener método `getDescripcion()`
- **Naming**: Usar SNAKE_CASE para constantes, camelCase para descripciones
- **Consistencia**: Mantener el patrón en todas las enumeraciones
- **Uso**: Preferir enum sobre strings en toda la aplicación

## Casos de Uso a Implementar

### 7. Demostración del Sistema

#### 7.1 Inicialización
- Crear hospital con información básica
- Establecer 3 departamentos: Cardiología, Pediatría, Traumatología
- Crear salas por departamento con diferentes tipos

#### 7.2 Configuración de Personal
- Registrar 3 médicos especialistas (uno por departamento)
- Asignar médicos a sus departamentos correspondientes
- Validar compatibilidad especialidad-departamento

#### 7.3 Registro de Pacientes
- Registrar 3 pacientes con perfiles diferentes
- Generar historias clínicas automáticamente
- Poblar historias con diagnósticos, tratamientos y alergias

#### 7.4 Gestión de Citas
- Programar 3 citas médicas en fechas futuras
- Asignar diferentes estados a las citas
- Agregar observaciones médicas relevantes

#### 7.5 Consultas del Sistema
- Mostrar información completa del hospital
- Listar departamentos con personal y salas
- Mostrar pacientes con sus historias clínicas
- Presentar agenda de citas programadas

#### 7.6 Persistencia
- Guardar citas en archivo CSV
- Cargar citas desde archivo
- Verificar integridad de datos cargados

#### 7.7 Validaciones
- Probar restricción de fechas pasadas
- Probar validación de costos negativos
- Probar incompatibilidad de especialidades
- Mostrar mensajes de error apropiados

#### 7.8 Estadísticas
- Contadores generales del sistema
- Distribución de pacientes por tipo sanguíneo
- Distribución de recursos por especialidad

## Entregables

### 8. Estructura de Archivos

#### 8.1 Organización por Paquetes (Implementada)
```
HospitalconBUilder-main/
├── src/
│   ├── entidades/          # Modelo de dominio
│   │   ├── Persona.java (abstracta)
│   │   ├── Paciente.java
│   │   ├── Medico.java
│   │   ├── Hospital.java
│   │   ├── Departamento.java
│   │   ├── Sala.java
│   │   ├── Cita.java
│   │   ├── HistoriaClinica.java
│   │   ├── Matricula.java
│   │   ├── TipoSangre.java (enum)
│   │   ├── EspecialidadMedica.java (enum)
│   │   └── EstadoCita.java (enum)
│   ├── servicio/           # Lógica de negocio
│   │   ├── Citaservice.java (interface)
│   │   ├── CitaManager.java
│   │   └── CitaException.java
│   ├── Main.java          # Aplicación principal
│   ├── README.md          # Documentación del usuario
│   ├── descripcion.md     # Documentación técnica del sistema
│   └── enunciado.md       # Este archivo
├── out/                   # Directorio de compilación
├── .idea/                 # Configuración IntelliJ IDEA
├── CLAUDE.md              # Instrucciones para desarrollo asistido
├── Hospi.iml              # Módulo IntelliJ IDEA
└── citas_hospital.csv     # Archivo de persistencia de citas
```

#### 8.2 Archivos Adicionales Implementados
- `descripcion.md`: Documentación técnica completa del sistema con:
  - Arquitectura detallada y patrones de diseño
  - Detalles de implementación con ejemplos de código
  - Casos de uso con flujos paso a paso
  - Análisis de complejidad (Big-O)
  - Principios SOLID aplicados
  - Posibles extensiones futuras
- `README.md`: Guía de usuario con instrucciones de compilación
- `user-stories.md`: **[NUEVO]** Historias de usuario completas:
  - 12 historias de usuario (HU-01 a HU-12)
  - Criterios de aceptación detallados por historia
  - Reglas de negocio (RN-XX.X) trazables
  - Matriz de trazabilidad HU → Clases
  - Organización por épicas (4 épicas)
  - Estimaciones y prioridades
  - Glosario de términos
- `UmlHospital`: **[NUEVO]** Diagrama PlantUML profesional:
  - Todas las clases con atributos y métodos
  - Relaciones completas (herencia, composición, asociación)
  - Anotaciones de patrones de diseño
  - Validaciones y formatos documentados
  - Leyenda con arquitectura y tecnologías
- `CLAUDE.md`: Instrucciones para desarrollo asistido con Claude Code
- `Hospi.iml`: Configuración del módulo IntelliJ IDEA con Lombok 1.18.38
- `citas_hospital.csv`: Archivo de persistencia generado automáticamente

### 9. Criterios de Evaluación

#### 9.1 Implementación (40%)
- Correcta implementación de todas las clases
- Aplicación apropiada de herencia y polimorfismo
- Implementación de interfaces y patrones de diseño
- Manejo correcto de excepciones

#### 9.2 Validaciones (25%)
- Implementación de todas las reglas de negocio
- Validación robusta de datos de entrada
- Manejo apropiado de casos de error
- Mensajes de error informativos

#### 9.3 Funcionalidad (20%)
- Ejecución exitosa de todos los casos de uso
- Persistencia correcta de datos
- Consultas eficientes del sistema
- Integridad de relaciones entre entidades

#### 9.4 Código y Documentación (15%)
- Código limpio y bien estructurado
- Nomenclatura consistente y descriptiva
- Comentarios apropiados en código complejo
- Documentación técnica completa

## Bonus Opcionales

### 10. Mejoras Adicionales (Puntos Extra)

#### 10.1 Interfaz de Usuario
- Implementar menú interactivo por consola
- Permitir operaciones CRUD básicas
- Navegación intuitiva entre funcionalidades

#### 10.2 Validaciones Avanzadas
- Validación de horarios de trabajo médico
- Restricciones de días/horarios por especialidad
- Alertas de conflictos de agenda

#### 10.3 Reportes
- Reporte de citas por período
- Estadísticas de ocupación de salas
- Análisis de productividad por médico

#### 10.4 Persistencia Avanzada
- Soporte para múltiples formatos (JSON, XML)
- Backup automático de datos
- Versionado de archivos de datos

## Notas Importantes

1. **Thread Safety**: El sistema debe prepararse para acceso concurrente futuro
2. **Inmutabilidad**: Los atributos core deben ser inmutables cuando sea apropiado
3. **Null Safety**: Uso extensivo de `Objects.requireNonNull()`
4. **Colecciones**: Exposición de listas como `Collections.unmodifiableList()`
5. **Separación de Responsabilidades**: Clara distinción entre modelo, servicio y presentación

## Cronograma de Desarrollo Sugerido

### Etapa 1: Análisis y Diseño (2-3 horas)
- **Análisis de Requerimientos** (30 min): Leer enunciado, identificar entidades
- **Diseño de Clases** (60 min): Diagrama UML, relaciones, atributos
- **Diseño de Arquitectura** (45 min): Estructura de paquetes, patrones
- **Planificación de Implementación** (30 min): Orden de desarrollo, dependencias

### Etapa 2: Implementación Base (4-5 horas)
- **Enumeraciones** (30 min): TipoSangre, EspecialidadMedica, EstadoCita
- **Clases de Apoyo** (45 min): Matricula, CitaException
- **Clase Persona y Derivadas** (90 min): Persona abstracta, Paciente, Medico
- **Entidades Principales** (120 min): Hospital, Departamento, Sala, HistoriaClinica

### Etapa 3: Lógica de Negocio (3-4 horas)
- **Cita con Validaciones** (90 min): Clase Cita, serialización CSV
- **Service Pattern** (60 min): Interface CitaService
- **CitaManager Básico** (90 min): Implementación sin persistencia
- **Validaciones Complejas** (60 min): Disponibilidad, especialidades

### Etapa 4: Persistencia y Main (2-3 horas)
- **Serialización CSV** (60 min): Implementar toCsvString y fromCsvString
- **Persistencia Completa** (45 min): Guardar/cargar con manejo de errores
- **Programa Principal** (90 min): Main con todos los casos de uso
- **Casos de Validación** (30 min): Pruebas de errores

### Etapa 5: Pruebas y Refinamiento (2-3 horas)
- **Pruebas Unitarias** (60 min): Validar cada funcionalidad
- **Pruebas de Integración** (45 min): Flujo completo del sistema
- **Debug y Correcciones** (60 min): Resolver bugs encontrados
- **Optimización** (30 min): Mejorar rendimiento, limpieza de código

### Etapa 6: Documentación (1-2 horas)
- **Comentarios de Código** (30 min): Javadoc, comentarios complejos
- **README** (30 min): Instrucciones de compilación y ejecución
- **Documentación Técnica** (45 min): Patrones usados, decisiones de diseño
- **Revisión Final** (15 min): Verificar completitud

## Estrategias de Desarrollo

### Desarrollo Incremental
1. **Compilar frecuentemente**: Cada 30 minutos máximo
2. **Probar inmediatamente**: No acumular código sin probar
3. **Refactorizar temprano**: No dejar "código temporal"
4. **Validar continuamente**: Ejecutar casos de prueba básicos

### Gestión de Tiempo
- **Time-boxing**: Límites estrictos por etapa
- **Priorización**: Funcionalidad core antes que bonus
- **Checkpoints**: Revisión cada 2 horas
- **Buffer**: 20% extra para imprevistos

### Recursos de Apoyo
- **Java Documentation**: Para APIs específicas
- **Stack Overflow**: Para problemas puntuales
- **IDE Features**: Auto-completion, refactoring tools
- **Version Control**: Git para checkpoints importantes

## Checklist de Entrega

### Funcionalidad Mínima Viable
- [ ] Todas las clases compilan sin errores
- [ ] Programa Main ejecuta completamente
- [ ] Se pueden crear hospitales, médicos, pacientes
- [ ] Se pueden programar citas con validaciones básicas
- [ ] Persistencia CSV funciona (guardar/cargar)
- [ ] Validaciones rechazan datos inválidos

### Funcionalidad Completa
- [ ] Todas las reglas de negocio implementadas
- [ ] Manejo robusto de excepciones
- [ ] Estadísticas y reportes funcionando
- [ ] Código bien estructurado y documentado
- [ ] Casos de prueba exitosos
- [ ] Rendimiento aceptable con datos de prueba

### Excelencia
- [ ] Código ejemplar sin duplicación
- [ ] Manejo elegante de casos edge
- [ ] Documentación técnica completa
- [ ] Funcionalidades bonus implementadas
- [ ] Optimizaciones de rendimiento
- [ ] Arquitectura extensible y mantenible

**Total Estimado**: 13-18 horas (según experiencia)
**Tiempo Mínimo Realista**: 10 horas (desarrollador experimentado)
**Tiempo Máximo Recomendado**: 25 horas (incluye aprendizaje y experimentación)

---

## ¡Consejos Finales para el Éxito!

1. **Lee TODO el enunciado antes de empezar** - Los detalles importan
2. **Implementa incrementalmente** - No intentes todo a la vez
3. **Valida temprano y frecuentemente** - Cada función debe funcionar antes de continuar
4. **No reinventes la rueda** - Usa las APIs de Java apropiadamente
5. **Mantén la calidad** - Es mejor código simple que funcione que código complejo que falle
6. **Documenta mientras desarrollas** - No dejes la documentación para el final
7. **Prueba con datos realistas** - Los casos edge revelan bugs ocultos
8. **Refactoriza con confianza** - El código limpio es más importante que la rapidez

**¡Buena suerte con la implementación del Sistema de Gestión Hospitalaria!**
**¡Demuestra tu dominio de Java y los patrones de diseño!**
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Building and Running
- **Compile (with packages)**: `javac -d out src/*.java src/entidades/*.java src/servicio/*.java`
- **Run**: `java -cp out Main`
- **Clean**: Windows: `rmdir /s out` | Linux/Mac: `rm -rf out/*`
- **IDE**: Project configured for IntelliJ IDEA with module file `Hospi.iml` (recommended method)

### Dependencies
- **Lombok**: Version 1.18.38 (configured in Hospi.iml as compile-time annotation processor)
- **Java Version**: Java 8+ compatible

### Project Structure
```
src/
├── entidades/          # Domain model (12 classes + 3 enums)
├── servicio/           # Business logic layer (interface + implementation + exception)
├── Main.java           # Demo application entry point
├── UmlHospital         # PlantUML class diagram (complete system)
├── README.md           # User documentation
├── descripcion.md      # Technical documentation
├── enunciado.md        # Project specifications
└── user-stories.md     # User stories with traceability
```

## Architecture and Structure

### Core Domain Model
This is a hospital management system built around these main entities:

#### Hospital Management Hierarchy
- **Hospital**: Central entity containing departments and patients
- **Departamento**: Specialized medical departments (Cardiología, Pediatría, Traumatología)
- **Sala**: Treatment rooms/offices within departments
- **Medico**: Doctors with specializations and professional licenses (Matricula)
- **Paciente**: Patients with medical histories and contact information
- **Persona**: Base class for Medico and Paciente

#### Appointment System
- **CitaManager**: Main service implementing CitaService interface for appointment management
- **Cita**: Appointment entities linking patients, doctors, rooms, and schedules
- **EstadoCita**: Appointment states (PROGRAMADA, EN_CURSO, COMPLETADA, CANCELADA)

#### Medical Records
- **HistoriaClinica**: Medical history tracking diagnoses, treatments, and allergies
- **EspecialidadMedica**: Medical specializations enum
- **TipoSangre**: Blood type classifications

### Key Design Patterns
- **Service Pattern**: CitaService (interface) defines contract, CitaManager implements business logic
- **Strategy Pattern**: Enums (TipoSangre, EspecialidadMedica, EstadoCita) encapsulate type-specific behavior
- **Template Method**: Persona abstract class provides common structure for Medico and Paciente
- **Manager Pattern**: CitaManager centralizes appointment logic with validation and persistence

### Validation Rules
- **Appointment Scheduling**: Cannot schedule in the past, requires positive cost
- **Doctor Availability**: 2-hour minimum gap between appointments
- **Room Availability**: 2-hour minimum gap between room usage
- **Specialty Matching**: Doctor specialty must match department of assigned room

### Data Management
- **In-Memory Storage**: Uses concurrent maps for fast lookups by patient, doctor, and room
- **CSV Persistence**: Appointments can be saved/loaded from CSV files
- **Immutable Core**: Final fields for essential entity data with controlled mutability

### Entry Point
- **Main.java**: Comprehensive demonstration including:
  - Hospital and department setup
  - Doctor and patient registration
  - Appointment scheduling with different specialties
  - Data persistence testing
  - Validation rule demonstrations
  - System statistics reporting

## Development Notes

### Entity Relationships
- Bidirectional associations managed carefully to prevent memory leaks
- Hospital owns departments and patients
- Departments contain doctors and rooms
- Appointments create cross-references between all entities
- **Important**: When adding a Medico to a Departamento, specialty must match (`medico.especialidad == departamento.especialidad`)

### Key Implementation Details
- **HistoriaClinica**: Auto-generated with format "HC-{DNI}-{AÑO}" when Paciente is created
- **Matricula Validation**: Must follow pattern "MP-\d{4,6}" (e.g., MP-12345)
- **DNI Validation**: Must be 7-8 digits only
- **Cita Indexing**: Triple-indexed by Paciente, Medico, and Sala for O(1) lookups
- **CSV Format**: `DNI_Paciente,DNI_Medico,Numero_Sala,FechaHora,Costo,Estado,Observaciones`

### Concurrency Support
- ConcurrentHashMap used in CitaManager for thread-safe appointment indexing
- Collections returned as unmodifiable views to prevent external modification
- System prepared for concurrent access (use `citaManager.getCitasPorXXX()` methods safely)

### Error Handling
- **CitaException** (in servicio/ package): Thrown for appointment-related business rule violations
- Comprehensive validation at entity creation and state transitions
- Fail-fast validation using `Objects.requireNonNull()` in constructors
- All Strings validated as non-null and non-empty after trim()

### Working with Citas
When programming a cita, CitaManager validates:
1. FechaHora is in the future
2. Costo is positive (> 0)
3. Medico has no appointments within 2 hours
4. Sala has no appointments within 2 hours
5. Medico specialty matches Sala's department specialty

### CSV Persistence
- Saving: `citaManager.guardarCitas("filename.csv")` serializes all appointments
- Loading: `citaManager.cargarCitas(filename, pacientesMap, medicosMap, salasMap)` requires entity resolution maps
- Commas in observations are escaped (replaced with semicolons)

### Code Annotations with User Stories
Key classes include JavaDoc comments linking code to user stories:
- `[HU-XX]` tags reference specific user stories from user-stories.md
- `RN-XX.X` tags reference business rules within each user story
- Example in CitaManager.java:
  ```java
  // [HU-07] RN-07.1: Validar fecha futura
  // [HU-08] RN-08.1: Validar disponibilidad del médico
  ```
- This provides traceability from requirements to implementation
- See Hospital.java and CitaManager.java for examples of annotated code

## Documentation

### UML Diagram
- **File**: `src/UmlHospital` (PlantUML format)
- **Contents**: Complete class diagram with all entities, relationships, methods, and design patterns
- **Visualization**: Use PlantUML tools (online editor, VS Code extension, IntelliJ plugin)
- **Features**:
  - Package organization (entidades/, servicio/)
  - All class attributes and methods
  - Validation rules and formats documented
  - Notes explaining design patterns
  - Comprehensive legend with architecture overview

### Additional Documentation
- **src/README.md**: User guide with compilation instructions and project overview
- **src/descripcion.md**: Detailed technical documentation including:
  - Architecture and design patterns
  - Implementation details with code examples
  - Case studies and workflows
  - Complexity analysis
  - SOLID principles application
- **src/enunciado.md**: Original project specifications and requirements
- **src/user-stories.md**: Complete user stories documentation including:
  - 12 user stories with acceptance criteria
  - Business rules (RN-XX.X) for each story
  - Traceability matrix linking stories to classes
  - Epic organization and glossary
  - Technical tasks and priority levels
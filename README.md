# Gestión de Vacaciones – Chatbot en Python

**Automatización de procesos administrativos mediante programación y modelado BPMN 2.0.**

Proyecto desarrollado como Trabajo Práctico Integrador de la materia Organización Empresarial de la Tecnicatura Universitaria en Programación a Distancia de la Universidad Tecnológica Nacional (UTN).

## Descripción del proyecto

El proyecto propone una solución para automatizar la gestión de solicitudes de vacaciones de una empresa ficticia denominada TechSolutions S.A.

El proceso original se realizaba manualmente mediante correos electrónicos y validaciones del área de Recursos Humanos.

Como propuesta de mejora, se diseñó un chatbot que permite consultar los días disponibles de vacaciones y evaluar solicitudes mediante reglas de negocio.

La solución se desarrolló en Python y utiliza un archivo CSV como fuente de datos simulada.

## Objetivos

- Analizar un proceso administrativo y detectar oportunidades de mejora.
- Modelar el proceso actual (AS-IS) y el proceso optimizado (TO-BE).
- Diseñar un flujo automatizado para la gestión de vacaciones.
- Implementar validaciones y reglas de negocio.
- Aplicar fundamentos de programación para resolver un problema organizacional.
- Documentar el desarrollo y utilizar GitHub para el control de versiones.

## Funcionalidades implementadas

- Solicitud y validación del número de legajo.
- Búsqueda de empleados en un archivo CSV.
- Consulta de días de vacaciones disponibles.
- Validación de cantidades numéricas.
- Control de cantidades negativas o iguales a cero.
- Evaluación del saldo disponible.
- Aprobación o rechazo de solicitudes.
- Actualización del saldo durante la ejecución del programa.
- Manejo de errores de entrada.

## Demostración del funcionamiento

### 1. Solicitud aprobada
![Solicitud aprobada](capturas_chatbot/01_solicitud_aprobada.png)

### 2. Solicitud rechazada
![Solicitud rechazada](capturas_chatbot/02_solicitud_rechazada.png)

### 3. Empleado inexistente
![Empleado inexistente](capturas_chatbot/03_empleado_inexistente.png)

### 4. Validación de datos
![Validación de datos](capturas_chatbot/04_validacion_datos.png)

### 5. Empleado sin días disponibles
![Saldo cero](capturas_chatbot/05_saldo_cero.png)

## 📸 Demostración del funcionamiento

A continuación se presentan diferentes escenarios de ejecución del chatbot, mostrando las validaciones y respuestas implementadas.

### 1. Solicitud de vacaciones aprobada

El sistema verifica que el empleado tenga días disponibles y aprueba la solicitud cuando cumple las reglas de negocio.

![Solicitud aprobada](chatbot/capturas_chatbot/01_solicitud_aprobada.png)

### 2. Solicitud rechazada por saldo insuficiente

El chatbot identifica cuando la cantidad de días solicitados supera el saldo disponible.

![Solicitud rechazada](chatbot/capturas_chatbot/02_solicitud_rechazada.png)

### 3. Validación de empleado inexistente

El sistema verifica la existencia del legajo ingresado antes de continuar con el proceso.

![Empleado inexistente](chatbot/capturas_chatbot/03_empleado_inexistente.png)

### 4. Validación de datos ingresados

Se contemplan entradas inválidas y cantidades de días que no cumplen las condiciones establecidas.

![Validación de datos](chatbot/capturas_chatbot/04_validacion_datos.png)

### 5. Empleado sin días disponibles

El sistema identifica cuando un empleado no dispone de días de vacaciones para solicitar.

![Saldo cero](chatbot/capturas_chatbot/05_saldo_cero.png)


## Tecnologías y herramientas

| Tecnología | Aplicación |
|---|---|
| Python | Desarrollo de la lógica del chatbot |
| CSV | Almacenamiento simulado de empleados |
| Git | Control de versiones |
| GitHub | Gestión del repositorio |
| Draw.io | Modelado de procesos |
| Bizagi Modeler | Diagramas BPMN 2.0 |

## Arquitectura y funcionamiento

El programa se organiza mediante funciones que separan las principales responsabilidades:

1. `cargar_empleados()`: carga los registros del archivo CSV.
2. `buscar_empleado()`: localiza un empleado por su legajo.
3. `solicitar_legajo()`: solicita y valida el ingreso del legajo.
4. `solicitar_dias()`: solicita y valida la cantidad de días.
5. `actualizar_saldo()`: modifica el saldo del empleado en memoria.
6. `ejecutar_bot()`: coordina el flujo principal del sistema.

La lógica utiliza estructuras condicionales y ciclos para controlar las decisiones y validaciones del proceso.

## Reglas de negocio

- El legajo debe existir en el registro de empleados.
- El empleado debe tener días disponibles.
- La cantidad solicitada debe ser un número entero positivo.
- Los días solicitados no pueden superar el saldo disponible.
- Cuando la solicitud cumple las condiciones, se aprueba y se descuenta el saldo en memoria.

## Modelado de procesos BPMN

Como parte del análisis organizacional se diseñaron dos modelos:

- **AS-IS:** representa el proceso manual de solicitud de vacaciones.
- **TO-BE:** representa la propuesta de automatización mediante el chatbot.

Los diagramas se encuentran incluidos en la documentación del proyecto.

## Ejecución del proyecto

### Requisitos

- Python instalado.
- Git (opcional, para clonar el repositorio).

### Instalación

Clonar el repositorio:

```bash
git clone https://github.com/MayPalacios401/TPI-Organizacion-Empresarial.git
```

Ingresar a la carpeta del chatbot:

```bash
cd TPI-Organizacion-Empresarial/chatbot
```

Ejecutar:

```bash
python chatbot_vacaciones.py
```

El archivo `empleados.csv` debe permanecer en la misma carpeta que el programa.

No se requieren dependencias externas para la versión actual.

## Escenarios contemplados

| Escenario | Resultado |
|---|---|
| Legajo válido | Se consulta el saldo |
| Legajo inexistente | Se informa el error |
| Entrada no numérica | Se solicita un valor válido |
| Saldo en cero | Se finaliza el proceso |
| Cantidad negativa o cero | Se solicita una cantidad válida |
| Saldo insuficiente | Se rechaza la solicitud |
| Saldo suficiente | Se aprueba y descuenta el saldo |

## Limitaciones y mejoras futuras

La versión desarrollada corresponde a una simulación funcional por consola.

Como posibles evoluciones se identifican:

- Implementar persistencia de los cambios en el archivo CSV.
- Incorporar una máquina de estados explícita.
- Permitir reintentos ante solicitudes rechazadas.
- Validar el estado activo del empleado.
- Integrar el chatbot con Telegram mediante una API.
- Incorporar una base de datos relacional.
- Desarrollar pruebas automatizadas.

## Aprendizajes

Este proyecto permitió integrar conocimientos de programación con análisis de procesos empresariales.

Se trabajó sobre la identificación de problemas operativos, el diseño de una propuesta de mejora, la traducción de reglas de negocio a código y la documentación de una solución tecnológica.

También permitió comprender la importancia de mantener coherencia entre el modelado de procesos, las reglas de negocio y la implementación.

## Documentación

El repositorio incluye:

- Documentación completa del Trabajo Práctico Integrador.
- Diagramas BPMN AS-IS y TO-BE.
- Base de datos simulada.
- Código fuente del chatbot.
- Material de consulta y documentación del proceso.

## Autores

- Mayra Palacios
- Ammiel Vainstein

**Carrera:** Tecnicatura Universitaria en Programación a Distancia – UTN.

**Materia:** Organización Empresarial.

**Año:** 2026.


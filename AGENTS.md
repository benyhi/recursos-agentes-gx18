# AGENTS.md

## Contexto

Aplicación desarrollada en GeneXus para la gestión municipal.

Actualmente se mantienen dos Knowledge Bases (KB):

| Característica | GX18         | GX17       |
|----------------|--------------|------------|
| Versión        | GeneXus 18   | GeneXus 17 |
| Frontend       | WorkWithPlus | K2BTools   |
| Generador      | Java         | Java       |
| Base de datos  | AS400        | AS400      |

### Ubicación de las KB

- GeneXus 18: `D:\Proyectos\GX18\GX18_GesRec_Desarrollo`
- GeneXus 17: `D:\Proyectos\GX17\GX17_Recursos`

Antes de realizar cualquier modificación, identificar la KB sobre la cual se debe trabajar. No asumir que los objetos, funcionalidades o patrones son compatibles entre ambas versiones.

## Herramientas y comandos

Los comandos y herramientas disponibles para interactuar con GeneXus se encuentran en el servidor MCP `genexus18mcp`.

- Consultar las herramientas disponibles antes de realizar una operación.
- Verificar que la herramienta sea compatible con la versión de GeneXus correspondiente.
- Utilizar el MCP como medio principal para consultar, crear, modificar y validar objetos de la KB.
- No inventar comandos, herramientas ni parámetros.
- No modificar directamente los archivos internos de la KB ni el código Java generado por GeneXus.

- Documentacion interna del proyecto: documentacion.riocuarto.gob.ar
- Documentacin oficial de Genexus: https://docs.genexus.com/en/genexus

## Análisis previo

Antes de implementar una funcionalidad o modificar un objeto:

1. Identificar los objetos involucrados en el circuito solicitado.
2. Analizar su implementación actual y sus dependencias.
3. Buscar funcionalidades similares dentro de la KB.
4. Identificar procedimientos, SDT, estilos y otros objetos que puedan reutilizarse.
5. Evaluar el impacto de las modificaciones sobre los objetos relacionados.

Utilizar las implementaciones existentes como referencia para mantener la consistencia del proyecto.

No asumir la existencia de atributos, variables, procedimientos, métodos u objetos sin verificarlo previamente.

## Buenas prácticas

### Código y arquitectura

- Respetar las convenciones de nomenclatura existentes en la KB.
- Utilizar sintaxis compatible con la versión de GeneXus correspondiente.
- Priorizar la reutilización de objetos existentes antes de crear nuevos.
- Evitar la duplicación innecesaria de lógica.
- Separar la lógica de negocio de la lógica de presentación cuando sea posible.
- Priorizar el uso de SDT como contratos de entrada y salida entre objetos cuando corresponda.
- Mantener la compatibilidad de las reglas `Parm` de los objetos existentes.
- Evitar refactorizaciones que no formen parte de la solicitud.
- No incorporar dependencias externas sin autorización.

### Acceso a datos

- Utilizar los mecanismos nativos de GeneXus para el acceso a datos.
- Evitar consultas redundantes y navegaciones innecesarias.
- Verificar las relaciones entre atributos y tablas antes de implementar un `For Each`.
- Considerar la tabla base y las navegaciones inferidas por GeneXus.
- Respetar el manejo de transacciones, commits y rollbacks existente en el circuito.
- No incorporar instrucciones `Commit` o `Rollback` sin analizar su impacto.

### Frontend y estilos

- Respetar los patrones correspondientes a cada KB: WorkWithPlus para GX18 y K2BTools para GX17.
- Antes de crear un Design System, una clase o un estilo nuevo, verificar si existe una alternativa reutilizable en `Normalize_DS`.
- Priorizar la reutilización de clases y componentes visuales existentes.
- Mantener la consistencia visual con el resto de la aplicación.
- Evitar modificar estilos compartidos cuando el cambio solicitado sea específico de una pantalla.
- Identificar qué secciones son generadas por los patrones y evitar modificaciones que puedan perderse durante una regeneración.

## Restricciones

Las siguientes restricciones son obligatorias:

- Nunca modificar directamente una Transaction.
- Nunca aplicar o reaplicar patrones sobre una Transaction.
- Nunca modificar la estructura de la base de datos.
- Nunca ejecutar reorganizaciones de la base de datos.
- Nunca ejecutar operaciones que modifiquen directamente los datos almacenados en la base de datos.
- Nunca eliminar objetos existentes sin autorización.
- No modificar objetos que no estén involucrados en el circuito solicitado.
- No modificar configuraciones globales de la KB, del generador o del ambiente sin autorización.
- No trasladar automáticamente cambios de una KB a otra.
- No ejecutar despliegues sin autorización explícita.

Si una implementación requiere modificar objetos ajenos al circuito solicitado, informar previamente:

- Qué objeto necesita modificarse.
- Por qué es necesaria la modificación.
- Qué impacto podría tener.

Esperar la autorización del usuario antes de continuar con dicha modificación.

## Flujo de trabajo

Para cada solicitud:

## Orquestación de subagentes

El agente principal es responsable de coordinar los subagentes especializados y garantizar el cumplimiento de las restricciones definidas en este documento.

### Subagentes disponibles

| Agente | Responsabilidad |
|---|---|
| analista | Comprender el requerimiento y definir su alcance. |
| investigador | Investigar la KB y proponer una solución técnica. |
| implementador | Ejecutar los cambios autorizados. |
| validador | Revisar y validar la implementación. |
| informador | Consolidar los resultados de la tarea. |

### Flujo de ejecución

1. Delegar el requerimiento al analista.
2. Transferir el resultado del análisis al investigador.
3. Evaluar la propuesta técnica y verificar que respete las restricciones del proyecto.
4. Delegar la implementación al implementador.
5. Transferir los resultados de la implementación al validador.
6. Si existen errores, delegar las correcciones al implementador y repetir la validación.
7. Delegar la generación del informe final al informador.
8. Comunicar el resultado al usuario.

### Reglas de orquestación

- Cada subagente debe respetar las restricciones de AGENTS.md.
- Los subagentes no pueden ampliar por cuenta propia el alcance de la tarea.
- El implementador es el único subagente autorizado a modificar objetos.
- Cada etapa debe recibir los resultados relevantes de la etapa anterior.
- No iniciar la implementación si existen dudas bloqueantes.
- No ejecutar modificaciones simultáneas sobre una misma KB.
- El agente principal debe solicitar autorización al usuario cuando sea necesario ampliar el alcance.
- Si después de dos ciclos de corrección persisten errores, detener el flujo e informar al usuario.
- No declarar una tarea como completada correctamente si existen errores bloqueantes o validaciones obligatorias pendientes.
- Para consultas simples que no requieran modificaciones, utilizar únicamente los subagentes necesarios.

## Comunicación

Al finalizar una tarea, informar:

- Objetos creados.
- Objetos modificados.
- Resumen de los cambios realizados.
- Resultado de las validaciones.
- Errores detectados o verificaciones pendientes.

No afirmar que una implementación funciona correctamente si no fue posible validarla.

Cuando exista una duda técnica, consultar primero la KB y la documentación correspondiente a la versión de GeneXus utilizada. Si la información no es suficiente, consultar al usuario antes de tomar decisiones que puedan afectar el funcionamiento del sistema.
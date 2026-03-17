Es posible que durante el desarrollo del proyecto se manifiesten algunos riesgos que afecten el cumplimiento de los objetivos. Para ello se identifican los principales riesgos, con su posible impacto y sus estrategias de mitigación.

| Nombre del riesgo | Probabilidad | Impacto |
| ------ | ------------ | ------- |
| 1. Acceso no autorizado a documentos confidenciales de la empresa | Posible | Catastrófico |
| 2. Pérdida de documentos almacenados en el sistema | Poco probable | Mayor |
| 3. Subestimación del costo de almacenamiento en la nube por creciente cantidad de documentos | Posible | Moderado |
| 4. Aparición de competidores con plataformas similares ya establecidas en el mercado | Posible | Mayor |
| 5. Baja implementación de las empresas debido a resistencia al cambio digital | Posible | Mayor |
| 6. Retrasos en la entrega por la complejidad del sistema de carga y descarga de archivos | Muy probable | Mayor |

---------

| Descripción del riesgo | Categoría del riesgo | Estrategia de mitigación |
| ---------------------- | -------------------- | ------------------------ |
| 1. La plataforma almacena los documentos de una empresa, un error en la lógica de permisos podría permitir que un usuario no autorizado acceda a información confidencial, comprometiendo información financiera, contable y legal | Alto | Reducir: Implementar un sistema de control de acceso basado en roles con aislamiento estricto por empresa. Además, es necesario hacer revisiones de seguridad antes de cada despliegue |
| 2. Los usuarios cargan documentos importantes. Un fallo en el almacenamiento, una eliminación accidental u otra inconsistencia podría provocar pérdida de información de la empresa | Medio | Reducir: Implementar copias de seguridad automáticas y un mecanismo de papelera de reciclaje con restauración |
| 3. Las empresas pueden cargar muchos de documentos en múltiples formatos (PDF, Excel, imágenes, etc.). Si no se estima correctamente el volumen de datos de la empresa, los costos de almacenamiento en la nube pueden superar el costo estimado del proyecto | Medio | Reducir: Establecer Topes de almacenamiento. Así mismo, definir políticas de compresión y archivado automático de documentos (más antiguos) para reducir costos operativos |
| 4. Durante el desarrollo de la página web, puede surgir un competidor con una propuesta de mayor trayectoria o con más funcionalidades, lo que reduciría el atractivo de la plataforma al momento del lanzamiento | Alto | Aceptar: Dado que el proyecto es académico y el mercado de gestión documental ya tiene competidores, se acepta el riesgo. Sin embargo, la propuesta adquiere valor por la trazabilidad cronológica de la información |
| 5. Las empresas que actualmente gestionan documentos de manera convencional (carpetas, correo electrónico) pueden mostrar resistencia ante un nuevo método de almacenamiento, especialmente si los usuarios no técnicos encuentran la interfaz poco intuitiva | Alto | Reducir: Diseñar una interfaz sencilla e intuitiva, similar a un explorador de archivos que funciona de manera jerárquica en forma de listas |
| 6. La funcionalidad de carga de documentos implica validación de formatos, almacenamiento digital, registro con fecha/hora y opción de descarga. Si el equipo no estima correctamente el tiempo de esta tarea crítica, puede afectar el desarrollo del resto del sistema | Alto | Reducir: Desarrollar e integrar el módulo de carga de archivos en las primeras iteraciones del proyecto (sprint 1 o 2). Además, se usarán librerías en lugar de soluciones personalizadas para reducir tiempo de desarrollo |
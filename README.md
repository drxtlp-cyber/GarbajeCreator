> ## ⚠️ Aviso legal y técnico (Disclaimer)
>
> Esta herramienta/script de generación de datos sintéticos o basura está diseñada **exclusivamente para entornos de desarrollo, pruebas (QA), benchmarks o simulación de carga** en servidores SQL **No debe ejecutarse bajo ninguna circunstancia** en servidores de producción, réplicas activas sin aislamiento ni bases de datos con información real o sensible
>
> ### Riesgos conocidos
> El uso de este generador puede provocar:
> * Degradación severa de rendimiento y latencia
> * Saturación de I/O y crecimiento acelerado de archivos de datos y logs (`transaction log`)
> * Bloqueos (`locks`/`deadlocks`) y fragmentación de índices
> * Agotamiento de espacio en disco o interrupciones del servicio
> * Corrupción lógica o pérdida de datos operativos si se ejecuta sobre esquemas compartidos o con permisos elevados
>
> ### Exención de responsabilidad
> Este software se entrega **"tal cual" (AS-IS)**, sin garantías explícitas ni implícitas de idoneidad, integridad o reversibilidad El autor o responsable no asume responsabilidad por daños directos, indirectos, caídas del sistema, costos de recuperación ni incumplimientos normativos derivados de su ejecución
>
> ### Requisitos mínimos antes de ejecutar
> - [ ] Contar con respaldo verificable y probado (además de plan de rollback)
> - [ ] Validar conexión, base de datos destino, filtros y límites de filas/tamaño (`TOP`, `BATCH_SIZE`, transacciones)
> - [ ] Restringir la ejecución a cuentas con privilegios mínimos y ventanas de mantenimiento autorizadas

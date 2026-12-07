# Evaluación Final Transversal — Monitoreo y Observabilidad

**Estudiante:** Antonia Pérez  
**Asignatura:** ADY1103  
**Empresa:** ContaCloud SpA — Contabilidad  
**Fecha de implementación:** 8 de diciembre de 2026

## Declaración de uso de IA

Se utilizó ChatGPT como apoyo para interpretar la pauta, preparar comandos de AWS y Python, resolver problemas de conexión, generar la configuración de dashboards y redactar este informe a partir de las evidencias obtenidas durante el laboratorio. La ejecución de las pruebas se realizó en AWS Academy. Los resultados pendientes no se presentan como ejecutados.

## 1. Introducción

ContaCloud SpA corresponde al rubro de contabilidad. Para este caso se considera un servicio transaccional que procesa operaciones contables y de auditoría, incluyendo los cierres contables masivos. La continuidad del servicio es importante porque las interrupciones afectan el procesamiento de operaciones y pueden generar pérdidas económicas.

En esta evaluación se implementó una solución de observabilidad en AWS Academy que integra el monitoreo de infraestructura, negocio y costos. Se utilizó el simulador oficial del docente para reproducir un incidente crítico de nivel 1 y analizar cómo se comportan las métricas ante una falla.

## 2. Planteamiento del problema

Según el post-mortem de referencia, el incidente se originó por una resolución DNS lenta hacia un proveedor externo de autorizaciones. Los reintentos sin límite provocaron acumulación de hilos y descriptores de archivos. Como consecuencia, aumentaron la latencia y las respuestas HTTP 5xx. Los clientes reportaron el problema antes de que el equipo técnico lo detectara.

El escenario de referencia comienza con tres minutos de operación normal, continúa con ocho minutos de incidente y termina con tres minutos de recuperación. La tasa de errores habitual es cercana al 0,5% y durante el máximo del incidente alcanza aproximadamente el 35%.

| Indicador | Objetivo de referencia | Impacto |
|---|---|---|
| SLA de disponibilidad mensual | 99% | Consumo del presupuesto de error |
| SLO de errores 5xx | Máximo 1% por minuto | Superación del umbral |
| SLO de latencia p95 | Máximo 1 segundo | Aumento del tiempo de respuesta |

Estos objetivos provienen del post-mortem. En mi EP1 (07/09/2026, sección 3.5 y 3.6, p. 7) definí SLO de disponibilidad 99,5% y SLA 99%, SLO de rendimiento de 95% de solicitudes en ≤1,5 s y SLA de 90% bajo 2 s, SLO de éxito de negocio 99% y SLA 98%. El Error Budget es 0,5% de peticiones totales. La disponibilidad EP1 considera respuestas 2xx/3xx sobre todas las solicitudes. El complemento de 5xx es un indicador distinto. Los buckets disponibles (1 y 2,5 s) no permiten contar exactamente solicitudes bajo 1,5 o 2 s. El p95 interpolado es un indicador aproximado, no prueba directa del SLA de latencia. El post-mortem usa 1 s como referencia adicional. La disponibilidad que aparece en los dashboards representa una ventana de observación, no una medición mensual del SLA.

El impacto financiero del post-mortem para Contabilidad es de USD 28.720 por incidente: USD 24.000 por 300 operaciones no completadas con ticket promedio de USD 80, USD 4.000 por penalidades y USD 720 por recuperación de cuatro personas durante tres horas a USD 60 por hora.

## 3. Objetivos de la observabilidad

El objetivo general es detectar oportunamente el deterioro del servicio y entregar información que permita al equipo técnico y a la gerencia tomar decisiones.

- Centralizar métricas y logs del simulador y de EC2.
- Identificar problemas de DNS, latencia y agotamiento de recursos mediante PromQL.
- Detectar automáticamente el aumento de errores y notificar al soporte mediante SNS.
- Visualizar el impacto de la falla sobre las transacciones y analizar el costo de la operación.
- Justificar la inversión en monitoreo frente a las pérdidas del post-mortem.

## 4. Desarrollo de la solución

La solución utiliza una instancia Ubuntu Server 24.04 LTS de tipo t3.small en us-east-1. Prometheus y Grafana se desplegaron en contenedores Docker con red de host. El simulador actúa como exporter propio y publica métricas en el puerto 8000. CloudWatch Agent centraliza logs y métricas de memoria y disco. La CPU real de EC2 se obtiene de las métricas nativas de AWS.

```mermaid
flowchart TD
  S[Simulador EFT] -->|metrics 8000| P[Prometheus 9090]
  P --> G[Grafana 3000]
  S -->|logs JSON| A[CloudWatch Agent]
  A --> L[CloudWatch Logs]
  L --> F[Filtro métrico ERROR]
  F --> M[EventosIncidente]
  M --> AL[CloudWatch Alarm]
  AL --> N[SNS correo]
  S -->|Métricas de API| C[CloudWatch Metrics]
  E[EC2 CPU memoria disco] --> C
  I[Inyector FinOps] --> C
  C --> G
  L --> D[Dashboard CloudWatch]
  M --> D
```

La arquitectura aprovecha LabInstanceProfile y LabRole para autenticarse ante AWS sin guardar claves de acceso en el código. El grupo de seguridad restringe Grafana y Prometheus a la IP autorizada. SSH desde el computador presentó timeout y se resolvió el acceso administrativo mediante EC2 Instance Connect, agregando su lista de prefijos regional para el puerto 22. No se identificó la causa exacta del timeout original. Se utilizó CloudShell y un bucket S3 para transferir los archivos oficiales.

### 6.1 Métricas de infraestructura

Prometheus 2.45.0 y Grafana 10.0.3 fueron desplegados usando Docker Compose. La configuración de Prometheus pasó la validación de promtool. El intervalo de recolección es de 15 segundos y la retención es de 15 días. Los targets `prometheus` y `simulador_negocio` aparecieron en estado UP.

![Targets UP](evidencias/prometheus/targets-up.png)

Consultas utilizadas en el dashboard de infraestructura:

```promql
max by (rubro) (max_over_time(process_fds_open[5m]))
```
Permite identificar el máximo de descriptores abiertos en los últimos cinco minutos y conservar evidencia de una fuga aunque el proceso comience a recuperarse.

```promql
histogram_quantile(0.95, sum by (le,endpoint) (rate(http_request_duration_seconds_bucket[5m])))
```
Calcula el percentil 95 de latencia por endpoint usando los buckets del histograma. Permite diferenciar las rutas de auditoría y contabilidad.

```promql
max by (rubro) (process_threads)
```
Permite detectar la acumulación de hilos, que aumentaron de aproximadamente 20 a 85.

Las tres consultas se ejecutaron en Prometheus. Los descriptores subieron de unos 200 a 1.100 y el p95 de 2,3 a 4,7 segundos. Los gráficos muestran recuperación. El aviso de desfase de reloj de 88 segundos limita la precisión de la comparación temporal.

![Descriptores](evidencias/prometheus/descriptores.png)
![Latencia](evidencias/prometheus/latencia-p95.png)
![Hilos](evidencias/prometheus/hilos.png)

![Infraestructura durante el incidente](evidencias/dashboards/infraestructura-1.png)

![Memoria, disco y CPU real](evidencias/dashboards/infraestructura-2.png)

Durante la prueba se observaron aproximadamente 1.100 descriptores abiertos, p95 cercano a 4,7 segundos y DNS de 371 ms en una captura y 176 ms en otra. La CPU simulada del proceso llegó cerca del 95%, mientras la memoria real de EC2 fue de 25% y el disco de 26,1%. Esto demuestra que las métricas sintéticas del incidente no deben confundirse con saturación real del servidor que aloja el laboratorio.

### 6.2 Instrumentación y logs

El simulador se ejecutó en una sesión tmux con el rubro 5, el archivo `escenario_eft.json`, la opción `--cloudwatch` y la región us-east-1. Genera métricas Prometheus, eventos JSON en `sre_transactions.log` y métricas de API en `SRELab/BusinessAPI`. Se verificaron las métricas de memoria y disco de `SRELab/EC2` y las métricas de API para `/api/audit` y `/api/ledger`.

El archivo `agente.json` reproduce la configuración oficial utilizada en el laboratorio:

| Clave | Función |
|---|---|
| agent | Configuración general del agente |
| metrics_collection_interval | Recolección cada 60 segundos |
| run_as_user | Ejecución como root |
| metrics / namespace | Agrupa métricas en SRELab/EC2 |
| append_dimensions / InstanceId | Identifica la instancia de origen |
| metrics_collected / mem / measurement | Recoge mem_used_percent |
| disk / measurement / resources | Recoge used_percent del disco raíz |
| logs / logs_collected / files / collect_list | Define archivos que se despachan a CloudWatch |
| file_path | Ruta absoluta del log transaccional |
| log_group_name | Grupo /sre-lab/transacciones |
| log_stream_name | Stream identificado por la instancia |
| retention_in_days | Retención de logs de siete días |

Grafana quedó conectado a Prometheus mediante localhost:9090 y a CloudWatch mediante AWS SDK Default en us-east-1. La prueba de conexión de CloudWatch confirmó acceso a las API de métricas y logs.

![Fuentes de datos](evidencias/dashboards/fuentes.png)
![Conexión CloudWatch](evidencias/dashboards/conexion-cloudwatch.png)

### 6.3 Alarmas, notificaciones y umbrales

Una métrica es un valor medido. Un umbral es el límite que activa una condición de alerta. Un SLO define el nivel de servicio esperado y un SLA representa un acuerdo de servicio.

Se creó el filtro `errores-5xx-eft` con patrón `{ $.level = "ERROR" }`, que incrementa la métrica `EventosIncidente` en `SRELab/Incidente`. La alarma `alarma-errores-incidente-eft` utiliza la suma por minuto y se activa cuando el resultado es mayor o igual a 12. El tema SNS `Alertas-Criticas-SRE` tiene una suscripción por correo confirmada.

El valor de 12 corresponde al 1% de 1.200 peticiones por minuto en el escenario de referencia. Se mantiene como umbral de incidente crítico vinculado al SLA de disponibilidad del 99% y al objetivo 5xx del post-mortem, no como equivalente al SLO completo de EP1. El SLO de 99,5% deja 0,5% de error total (incluye 4xx). Se propone advertencia a 0,5% de 5xx y seguimiento independiente de respuestas 2xx/3xx. La línea base de 0,352% queda por debajo de ambos umbrales. En la operación normal se esperan aproximadamente seis errores por minuto. El umbral absoluto depende del tráfico efectivo, por lo que Grafana complementa el monitoreo con una tasa relativa.

La alerta visual de Grafana se configuró con la consulta siguiente:

```promql
sum by (rubro) (rate(http_requests_total{status_code=~"5.."}[5m]))
/
sum by (rubro) (rate(http_requests_total[5m]))
```

Se seleccionó Reduce Last, Threshold IS ABOVE 0.01, evaluación cada minuto y persistencia de dos minutos. La vista previa obtuvo 0,02342 (2,342%) y mostró Firing. La regla guardada pasó de Normal a Pending y Firing durante la segunda ejecución. La línea base medida fue 0,352% antes del reinicio. El estado Firing se registró a las 07:36 hora local. El valor 1 de la expresión C es booleano y no equivale a una tasa de errores.

![Línea base](evidencias/alertas/linea-base.png)
![Normal](evidencias/alertas/grafana-normal.png)
![Firing](evidencias/alertas/grafana-firing.png)

![Vista previa de la alerta](evidencias/alertas/preview-grafana.png)
![Intervalo de evaluación](evidencias/alertas/evaluacion-grafana.png)

La alarma de AWS cambió automáticamente de OK a ALARM el 7 de diciembre de 2026 a las 09:37:19 UTC (06:37:19 en Chile), al registrar 20 eventos en un minuto frente a un umbral de 12. Esto representa una superación de 66,7% del umbral. Se recibió el correo SNS correspondiente. La alarma retornó a OK a las 09:48:19 UTC, luego de 11 minutos en ALARM. Esto no equivale necesariamente al MTTR. Más tarde se recibió otra alerta por 13 eventos en un minuto, posible fluctuación normal. Se propone evaluar una condición de persistencia o una tasa relativa sin modificar la prueba realizada.

![Recuperación](evidencias/alertas/recuperacion.png)

![Alarma activa](evidencias/alertas/alarma-activa.png)
![Correo SNS](evidencias/alertas/correo-sns.png)

### 6.4 Estrategia FinOps

Se aplicaron las etiquetas oficiales `Project=ADY1103-EFT`, `Rubro=Contabilidad`, `Environment=Produccion` y `Owner=Antonia-Perez` mediante AWS CLI y boto3. El resultado de terminal confirmó éxito para instancia, Security Group, EBS, grupo de logs, SNS y las dos alarmas. El resultado final de describe-tags verificó las etiquetas EC2 y get-bucket-tagging confirmó las de S3 (Environment=Lab por ser transferencia temporal). [Ver resultado](evidencias/infraestructura/tags-verificados.txt). El filtro métrico no admite etiquetas propias. El rol no permite activar etiquetas de asignación de costos en Billing.

El inyector publicó 3.744 puntos de 12 series durante 13 días. La dimensión Region es sa-east-1 y las métricas se almacenan en us-east-1. El tiempo se representa por registros horarios, el producto por Service y la región por Region. Rubro y Environment separan el negocio y los ambientes.

| Ambiente | Costo simulado (USD) |
|---|---:|
| Producción | 1.272,82 |
| Desarrollo | 229,32 |
| Total del resumen CLI | 1.502,15 |

![Resumen preliminar, anterior a la conciliación](evidencias/costos/resumen-finops.png)

EC2 Producción acumula USD 729,20, con promedio horario de USD 2,337 y máximo de USD 5,768 (2,47 veces la media). El tramo elevado del 30 de noviembre al 4 de diciembre coincide aproximadamente con el periodo de cierre contable. No debe confundirse con la anomalía puntual de ocho horas. El código oficial configura para Contabilidad una anomalía EC2 Produccion de factor 1,8 durante ocho horas. La reconstrucción de la semilla `ContaCloud SpA|Contabilidad` y una generación que termina a las 09:00 UTC del 7 de diciembre ubica el bloque esperado entre 26/11/2026 10:00 UTC y 26/11/2026 18:00 UTC (reconstrucción del modelo: las 12 sumas por serie y el total de USD 1.502,1451 redondean exactamente a los valores de CLI. Falta contrastar los puntos horarios con CloudWatch). El gráfico final de Grafana para 14 días muestra USD 1,50K, coherente por redondeo con USD 1.502,15 del resumen de 13 días. Los resúmenes anteriores eran parciales, sin causa confirmada. El total modelado proyectado a 30 días es USD 3.466,50. No es facturación real.

[Resumen final transcrito](evidencias/costos/resumen-final.txt)

La reconstrucción compara dos ejecuciones locales del inyector oficial con semilla y fecha de fin fijas, con y sin anomalía. Estima un sobrecosto de USD 10,5318 durante el bloque, un 80% sobre el costo base del mismo horario. No es un costo medido de la cuenta.

![Reconstrucción de anomalía](evidencias/costos/anomalia-modelo.png)
[Detalle de cálculo](evidencias/costos/anomalia-modelo.txt)

Se configuró `alarma-costo-eft` sobre EC2 Produccion, dimensión sa-east-1, suma de 86.400 segundos y umbral USD 60 diarios. Pasó de INSUFFICIENT_DATA a OK. El presupuesto modelado propuesto es USD 1.800 mensuales, frente a una proyección de USD 1.682,77 (729,20 / 13 × 30), con margen aproximado de 7%. No representa el presupuesto real de la instancia de monitoreo ni AWS Budgets.

![Alarma de presupuesto](evidencias/costos/alarma-presupuesto.png)

### Estimación del entorno de observabilidad

Escenario mensual teórico en us-east-1, sin aplicar capa gratuita, créditos ni impuestos. Se supone una instancia encendida 730 horas, 20 GiB gp3, una IPv4 pública, 26 métricas personalizadas (12 de FinOps, 11 de API y negocio, 2 de EC2 y una del filtro), 2 alarmas estándar, 20 GB de logs ingeridos y hasta 5 GB-mes almacenados por la retención de siete días. Se presupuestan 10 GB consultados por Logs Insights, 100 correos SNS, 100 publicaciones y un dashboard de CloudWatch. No se incluyen llamadas API adicionales, tráfico saliente, créditos de CPU ni almacenamiento temporal S3. Estos cargos variables podrían incrementar el resultado. Grafana y Prometheus no tienen licencia adicional en este despliegue.

| Concepto | Cálculo | USD/mes |
|---|---|---:|
| EC2 t3.small | 730 × 0,0208 | 15,184 |
| EBS gp3 | 20 × 0,08 | 1,60 |
| IPv4 | 730 × 0,005 | 3,65 |
| Métricas personalizadas | 26 × 0,30 | 7,80 |
| Ingesta de logs | 20 × 0,50 | 10,00 |
| Almacenamiento de logs | 5 × 0,03 | 0,15 |
| Logs Insights | 10 × 0,005 | 0,05 |
| Alarmas | 2 × 0,10 | 0,20 |
| Dashboard CloudWatch | 1 × 3 | 3,00 |
| SNS | 100 × 0,50/1.000.000 + 100 × 2/100.000 | 0,00205 |
| Total estimado | | **41,64** |

Fuentes de tarifas de referencia utilizadas para el escenario del 7 de diciembre de 2026 (cargos estimados, no facturación consultada): [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/), [EBS](https://aws.amazon.com/ebs/general-purpose/), [VPC](https://aws.amazon.com/vpc/pricing/), [SNS](https://aws.amazon.com/sns/faqs/). Tarifa EC2 observada en la consola al crear t3.small. El volumen de logs y las consultas son supuestos de planificación, no consumo medido.

Costo anual aproximado USD 499,63 antes de cargos variables. El post-mortem estima USD 28.720 por incidente y tres al año, exposición USD 86.160. Si se logra evitar el 10% de esas pérdidas, el beneficio bruto hipotético sería USD 8.616 al año, aproximadamente 17,2 veces el costo anual estimado. El punto de equilibrio sería mitigar cerca del 0,58% de la exposición anual. No es un ahorro garantizado. El costo del entorno y la telemetría del negocio son magnitudes diferentes.

Como segunda alternativa, un ahorro hipotético del 20% sobre EC2 Producción modelado (USD 1.682,77/mes) equivale a USD 336,55/mes. Se requiere prueba de carga y verificación de SLO antes de reducir capacidad. Como optimización, una instancia de desarrollo que pase de 730 a 220 horas mensuales ahorraría 510 × 0,0208 = USD 10,61 en cómputo, cerca del 25,5% del costo mensual de referencia del entorno. El ahorro excluye costos persistentes y no es una reducción medida. No se propone apagar el monitoreo de producción.

### 6.5 Evidencias dinámicas

Se verificaron los cuatro dashboards y se grabaron evidencias durante la segunda ejecución. Los clips fueron extraídos de la grabación original y recortados para reducir esperas y excluir la vista de correo. No se modificaron las mediciones. El clip de costos refleja la ventana previa al disparo, no una variación financiera causada por el incidente. El video de infraestructura dura aproximadamente 14 segundos y se complementa con capturas de los paneles inferiores. Los costos históricos no cambian causalmente durante el incidente, pero las mermas sí.

- [Video de infraestructura](evidencias/dashboards/infraestructura.mp4)
- [Video de negocio](evidencias/dashboards/negocio.mp4)
- [Video de costos](evidencias/dashboards/costos.mp4)
- [Video de CloudWatch](evidencias/dashboards/cloudwatch.mp4)
- [Video de alerta Grafana](evidencias/dashboards/alerta-grafana.mp4)

![Dashboard unificado](evidencias/dashboards/cloudwatch.png)

CloudWatch muestra seis widgets, con Logs Insights, EventosIncidente, estado de alarma y métricas de latencia, errores y disponibilidad por endpoint. El pico aproximado fue 436 eventos por minuto. Los widgets inferiores están parcialmente cortados en la captura.

### 6.6 Requisitos mínimos de los dashboards

Infraestructura tiene ocho paneles de CPU del proceso, descriptores, latencia p95, hilos, DNS, CPU de EC2, memoria y disco. Negocio tiene cuatro paneles de resultados transaccionales, conversión, tasa de errores y disponibilidad estimada. Costos tiene cuatro paneles de historia financiera, costo por serie, costo del período y mermas. Se utilizaron series de tiempo, medidores, estadísticas y barras.

![Negocio durante el incidente](evidencias/dashboards/negocio.png)

En la captura de negocio se observan 632 transacciones exitosas, aproximadamente 1.490 intentadas, 862 mermas, conversión de 42,3% y errores HTTP 5xx de 32,1%. El complemento de errores se aproxima al 67,9% de respuestas sin 5xx, que no debe confundirse con el SLA mensual ni con la tasa de conversión.

![Costos y pérdidas](evidencias/dashboards/costos.png)

El dashboard financiero mostró 1.030 mermas en una captura inicial y 3.770 aproximadamente en la captura final, para ventanas móviles diferentes. No se multiplican estas mermas por el ticket promedio para calcular el impacto oficial, porque el post-mortem señala que el simulador reproduce el comportamiento y no los montos. La pérdida de referencia es USD 28.720. El agregado del costo total se corrigió y muestra un único valor. La referencia económica se incluye en este informe y en la presentación. Falta comprobar que esté visible en el panel. Se corrigieron los colores de transacciones y los umbrales de disponibilidad, negocio y latencia según EP1. Los umbrales financieros visuales son referencias exploratorias, no presupuestos por servicio. El presupuesto operativo se controla mediante la alarma diaria.

![Costos corregidos](evidencias/dashboards/costos-final.png) 

**Actualización posterior a la EP1.** Se ajustó disponibilidad a 2xx/3xx y colores a 99%/99,5%, éxito de negocio a 98%/99% y p95 a 1,5/2 s (el segundo es referencia operativa). El panel de 5xx conserva 1% crítico y 0,5% advertencia. Las dos ejecuciones quedan visibles en el histórico. La última captura muestra éxito de negocio 85,2%, 5xx 0,563%, DNS 14,1 ms, 20 hilos, memoria 25,3% y disco 26,3%. Aunque el incidente agudo cedió, los SLO originales siguen incumplidos. El p95 normal estimado de ~2,3 s excede el objetivo de 1,5 s. La disponibilidad técnica cae cerca de 59–60% en los incidentes y vuelve a ~94%, todavía bajo 99,5%. La EP1 ya evidenciaba un punto ciego de memoria, resuelto en esta EFT mediante el agente.

![Negocio actualizado](evidencias/dashboards/negocio-ep1.png)
![Infraestructura actualizada](evidencias/dashboards/infraestructura-ep1.png)
![Recursos EC2](evidencias/dashboards/infraestructura-ep1-ec2.png)
![Ingesta exporter](evidencias/prometheus/ingesta-exporter.png)

### 6.7 Justificación de la arquitectura y trazabilidad

Se eligió Prometheus porque permite consultar las métricas del proceso mediante PromQL y Grafana porque permite correlacionarlas visualmente con negocio y costos. CloudWatch centraliza los logs y facilita transformar eventos en métricas y alarmas. SNS entrega la notificación al equipo técnico. La telemetría de FinOps permite analizar el gasto sin depender de Billing en el laboratorio.

Según el post-mortem, el DNS lento y la acumulación de recursos del proceso anteceden al aumento de errores y al deterioro del negocio. Una respuesta temprana podría limitar las mermas y evitar escalamiento o reintentos innecesarios. La relación con costos es una hipótesis operativa basada en el caso, no una correlación temporal medida entre las dos simulaciones.

### Trazabilidad de la métrica personalizada

**01.** El log JSON registra eventos ERROR del simulador. La captura muestra la lista filtrada, no un evento completamente desplegado.

![Evidencia 01](evidencias/trazabilidad/01-eventos-error.png)

**02.** El grupo recibe los eventos en un stream identificado por la instancia y tiene retención de siete días.

![Evidencia 02](evidencias/trazabilidad/02-grupo-logs.png)

**03.** El filtro reconoce el campo level ERROR y agrega un valor 1 a EventosIncidente.

![Evidencia 03](evidencias/trazabilidad/03-filtro.png)

**04.** La métrica muestra el aumento de errores por minuto y el retorno a régimen normal.

![Evidencia 04](evidencias/trazabilidad/04-metrica.png)

**05.** La alarma compara el valor agregado con 12 eventos y entra en ALARM. La evidencia disponible muestra la lista de alarmas, no el detalle con gráfico simultáneo.

![Evidencia 05](evidencias/trazabilidad/05-alarma.png)

**06.** SNS entrega el correo automático con el cambio OK a ALARM y el valor medido.

![Evidencia 06](evidencias/trazabilidad/06-sns.png)

## 5. Conclusiones

La implementación permitió detectar un incidente simulado y comprobar que una alarma de CloudWatch puede enviar una notificación automática al equipo de soporte. Los dashboards muestran cómo se deteriora el proceso de negocio y permiten distinguir este comportamiento de la utilización real de la instancia. La observabilidad aporta información útil para tomar decisiones antes de que el impacto aumente, aunque no evita por sí sola la causa raíz. Se recomienda complementar el monitoreo con límites de reintentos, tiempos de espera y procedimientos de recuperación.

La inversión puede justificarse frente a la exposición económica del post-mortem, bajo los supuestos de costo y mitigación explicitados. Los límites de la evidencia se declaran para no confundir simulación con resultados productivos.
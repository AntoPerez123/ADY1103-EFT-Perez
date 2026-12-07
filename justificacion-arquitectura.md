# Justificación de la arquitectura y costos

**Estudiante:** Antonia Pérez  
**Empresa y rubro:** ContaCloud SpA — Contabilidad

## 1. Problema
El DNS lento del proveedor de autorizaciones genera reintentos y acumulación de recursos del proceso. El post-mortem fija 1% de errores 5xx y p95 de 1 s. La EP1 establece disponibilidad SLO 99,5% / SLA 99%, rendimiento SLO 95% en ≤1,5 s / SLA 90% bajo 2 s y éxito de negocio SLO 99% / SLA 98%. El incidente afecta estos objetivos. La disponibilidad de EP1 cuenta 2xx/3xx sobre el total y no equivale al complemento de 5xx. El post-mortem registra USD 28.720 de pérdidas por incidente.

## 2. Herramienta por función
| Función | Herramienta | Indicador | Justificación |
|---|---|---|---|
| Infraestructura | Prometheus, CloudWatch Agent y EC2 | 1, 3, 4 | Separa las señales simuladas del proceso del uso real de la instancia. |
| Visualización | Grafana | 13 | Integra señales de proceso, negocio y costos. |
| Logs | CloudWatch Agent y Logs | 6, 14 | Centraliza eventos JSON para su análisis. |
| Métrica personalizada | Filtro métrico | 6, 7, 14 | Convierte eventos ERROR en una serie cuantificable. |
| Alarma | CloudWatch y SNS | 7, 10 | Se comprobó el envío automático de correo al superar el umbral. |
| Costos | Inyector y CloudWatch | 9, 15, 16 | Permite analizar costos simulados sin Billing. |
| Atribución | Tags | 8 | Identifica recursos por proyecto y rubro. |
| Presupuesto | Alarma UnblendedCost | 9, 16 | Control diario de gasto modelado, alarma creada y en OK. |

## 3. Umbrales
| Indicador | Referencia EP1 y post-mortem | Umbral | Justificación |
|---|---|---|---|
| Errores CloudWatch | SLA 99% y referencia 5xx 1% | 12/min | 1% de 1.200 peticiones de referencia. SLO 99,5% exige además vigilar errores totales. |
| Errores Grafana | SLO 99,5% / SLA 99%, referencia 5xx 1% | 0,01 durante 2 min | Línea base 0,352%. Umbral crítico relativo, no sustituye el SLI 2xx/3xx. Advertencia visual 0,5%. |
| Costo diario | USD 1.800 mensuales | USD 60 diarios | Proyección EC2 producción de USD 1.682,77 por mes, con margen aproximado del 7%. |

## 4. Costos y relación costo-beneficio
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

## 5. Limitaciones y riesgos
| Limitación | Impacto | Probabilidad | Mitigación |
|---|---|---|---|
| Sin Billing ni Cost Explorer | No se conoce gasto real | Alta | Usar precios públicos y datos modelados. |
| Costos simulados | No representan factura | Alta | Diferenciar simulación y gasto real. |
| Stack en una EC2 | Punto único de falla | Media | En producción separar monitoreo y aplicación. |
| HTTP en laboratorio | Tráfico sin cifrar | Alta | Restringir origen y utilizar TLS en producción. |

## 6. Conclusión
La arquitectura detecta el deterioro del servicio a partir de métricas y logs. Permite priorizar acciones de recuperación y evaluar la inversión frente a pérdidas potenciales. En producción se consideraría separar el stack, habilitar TLS y definir alta disponibilidad de acuerdo con el SLA.

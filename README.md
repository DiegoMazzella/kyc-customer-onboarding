# KYC Customer Onboarding & Due Diligence
**Simulador de apertura de expedientes KYC y revisión documental de clientes** · Excel + Markdown

> ⚠️ **Proyecto de aprendizaje.** Todos los clientes, documentos y datos son **100 % ficticios**. No se ha usado información real. No es asesoramiento legal ni la política de ninguna entidad real.

**English summary:** A hands-on KYC onboarding simulator built in Excel. It records customer data, controls the document checklist, documents the analyst's review and produces a justified outcome (Approved / Pending Information / Escalated / Rejected) for eight fictitious cases. It keeps *documentation gaps* separate from *risk signals*, and shows how a false positive and a PEP are handled. The next project, [`aml-customer-risk-assessment`](../aml-customer-risk-assessment), rates the risk of the same customers.

## Resumen del proyecto
Herramienta que simula el trabajo de un analista KYC cuando recibe solicitudes de apertura: registrar al cliente, controlar la documentación, revisar el expediente y dejar una decisión justificada y trazable.

## Objetivo
Demostrar, con casos prácticos, que sé gestionar un expediente KYC de principio a fin: identificar, verificar, detectar incoherencias, documentar y decidir, **diferenciando una carencia documental de una señal de riesgo**.

## Alcance
Un libro de Excel con seis hojas:

| Hoja | Contenido |
|---|---|
| `00_Read_Me` | Cómo usarlo, leyenda de colores y limitaciones |
| `01_Customer_Data` | Datos de 8 clientes ficticios (personas físicas y jurídicas) |
| `02_Document_Checklist` | Estado de cada documento y cálculo de la completitud; control de caducidad del documento de identidad |
| `03_KYC_Review` | Cinco preguntas de revisión, tipo de hallazgo, observaciones y resultado sugerido por reglas |
| `04_Case_Summary` | Decisión final del analista con justificación, siguiente paso y panel de resultados |
| `05_Rules_Glossary` | Definiciones, el único parámetro editable y contexto normativo |

## Qué aporta frente a una simple lista de control
- **Resultado sugerido por reglas, decisión final del analista.** Si el analista decide algo distinto de la regla, la hoja lo marca como *Analyst override* y exige justificarlo (caso CUST-008).
- **Hallazgo = carencia documental o señal de riesgo.** Un documento pendiente no implica sospecha.
- **Control automático de caducidad** del documento de identidad frente a la fecha de solicitud.
- **Coherencia perfil-actividad:** compara los ingresos declarados con los movimientos previstos (CUST-006).
- **Listas desplegables y formatos condicionales** para evitar errores de introducción.

## Metodología
Resumida en [`methodology.md`](methodology.md).

## Casos de ejemplo y resultados
| Cliente (ficticio) | Situación | Resultado |
|---|---|---|
| CUST-001 | Expediente completo y coherente | **Approved** |
| CUST-002 | Autónomo sin justificante de ingresos (carencia documental) | **Pending Information** |
| CUST-003 | Documento de identidad caducado | **Pending Information** |
| CUST-004 | Alerta de cribado por homonimia, descartada con dos identificadores | **Approved** (falso positivo documentado) |
| CUST-005 | Persona con responsabilidad pública (PEP) | **Escalated** (diligencia reforzada) |
| CUST-006 | Movimientos previstos de 60.000 € con ingresos de 1.800 €, sin explicación | **Escalated** (señal de riesgo) |
| CUST-007 | Sociedad con estructura simple y titulares reales verificados | **Approved** |
| CUST-008 | Titular real sin identificar tras tres requerimientos | **Rejected** (decisión del analista distinta de la sugerida) |

Resultado global: 3 aprobados, 2 pendientes, 2 escalados, 1 rechazado.

![Case summary](screenshots/04_case_summary.png)
![KYC review](screenshots/03_kyc_review.png)

## Cómo usarlo
1. Abre `templates/kyc_review_template.xlsx` (vacío, con 25 filas preparadas) o `data/sample_customers.xlsx` (con los 8 casos).
2. Rellena las celdas amarillas; las grises son fórmulas.
3. Mantén al mismo cliente en la misma fila en todas las hojas.

## Herramientas
Excel (fórmulas `IF`, `COUNTIF`, `INDEX`, validación de datos, formato condicional), Markdown y GitHub. La metodología, los casos y las reglas son del autor; **las hojas de cálculo se construyeron con ayuda de una herramienta de IA** a partir de ese diseño, y las fórmulas son sencillas y revisables.

## Limitaciones
- Ejercicio didáctico: no sustituye la política, las herramientas de cribado ni las aprobaciones de una entidad real.
- El cribado se simula con un campo de resultado: no se consultan listas reales.
- El único umbral numérico (relación ingresos/movimientos previstos) es un supuesto del ejercicio.

## Language

This project is developed and documented in English to reflect the terminology commonly used in international KYC/AML and financial crime compliance environments, while making it accessible to a broader professional audience.

All customer data and scenarios used in this project are fictional and intended exclusively for educational and portfolio purposes.
## Autor
**Diego Hugo Ramallo Mazzella** · Economista · Máster en Finanzas · [LinkedIn](https://www.linkedin.com/in/diego-hugoramallo-mazzella-30693b124)

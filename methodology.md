# Metodología: revisión de un expediente KYC

> Metodología simplificada y didáctica. No corresponde a la política de ninguna entidad real. Verifica la normativa vigente (en España, Ley 10/2010 y su reglamento, RD 304/2014).

## 1. Flujo de trabajo
1. **Registro del cliente** (`01`): identidad, actividad, origen de fondos declarado, ingresos y movimientos previstos, canal, condición de PEP y resultado del cribado.
2. **Control documental** (`02`): cada documento tiene un estado (*Received, Pending, Verified, N/A*). La completitud es `documentos verificados ÷ documentos exigibles`.
3. **Revisión** (`03`): cinco preguntas, clasificación del hallazgo y observaciones del analista.
4. **Decisión** (`04`): la regla sugiere un resultado; el analista decide y lo justifica.

## 2. Carencia documental vs. señal de riesgo
| | Carencia documental | Señal de riesgo |
|---|---|---|
| Qué es | Falta, caducidad o ilegibilidad de un documento | Algo en el perfil o la actividad que no encaja o figura en la lista de riesgos |
| Ejemplo | Autónomo sin justificante de ingresos | Movimientos previstos 33 veces superiores a los ingresos declarados |
| Se resuelve con | Pedir el documento | Análisis, explicación y, en su caso, escalado |
| Implica sospecha | **No** | No necesariamente, pero requiere análisis |

## 3. Las cinco preguntas de revisión
1. ¿La identidad ha sido verificada?
2. ¿Los datos declarados son coherentes entre sí?
3. ¿La actividad económica está suficientemente justificada?
4. ¿Se han identificado inconsistencias?
5. ¿Hace falta información adicional?

## 4. Regla del resultado sugerido
- **Escalated** si hay alguna de estas condiciones: coincidencia de cribado confirmada o sin resolver, cliente PEP, hallazgo de tipo *Risk signal* o *Both*, o relación movimientos/ingresos por encima del umbral.
- **Pending Information** si no hay motivo de escalado pero la completitud es inferior al 100 %, la identidad no está verificada, la actividad no está justificada, se necesita información adicional o el documento de identidad ha caducado.
- **Approved** en el resto de casos.
- **Rejected** nunca lo sugiere la regla: es siempre una decisión motivada del analista (por ejemplo, cuando no se puede completar la diligencia debida).

## 5. Buenas prácticas reflejadas en el ejercicio
- **Falsos positivos de cribado:** se resuelven comparando al menos dos identificadores (fecha de nacimiento, número de documento) y se documentan.
- **PEP:** es un factor de riesgo que exige medidas reforzadas, no un indicio de irregularidad.
- **Trazabilidad:** cada decisión incluye autor, fecha, justificación y siguiente paso.
- **Confidencialidad:** cuando se escala o se rechaza, no se informa al cliente del análisis.
- **Rechazo:** si la diligencia debida no puede completarse, no se establece la relación de negocio.

## 6. Qué demuestra este proyecto
Identificación y verificación del cliente, control documental, detección de incoherencias, documentación de hallazgos y trazabilidad de una revisión.

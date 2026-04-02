# Feedback Creativo: Email Journeys Payphone Business
**Fecha:** 2 de abril, 2026
**Revisado por:** Val Infante (CGO)
**Documento evaluado:** `Biz_BienvActReact.pdf` — 11 emails (Bienvenida 5, Activacion 3, Reactivacion 3)

---

## LO QUE FUNCIONA BIEN

**Brand consistency** — Los 11 emails mantienen una identidad visual coherente: logo Payphone naranja arriba, hero image con personas reales, badges de tarjetas (Visa/MC/Diners/Discover), footer dark con links. Bien ejecutado.

**Fotografia** — Alineada con el brand book: personas reales, ambientes calidos, negocios reales (panaderia, tienda, cafe). No se siente stock generico. Buena diversidad de perfiles.

**Tono de copy** — Conversacional, empatico, sin ser corporativo. "Vamos directo al grano" (E2) y "no queremos llenarte de mensajes" (R3) son buenos ejemplos de respeto al usuario.

**Estructura de CTAs** — Primary naranja + secondary outline en casi todos. Buena jerarquia visual.

---

## PROBLEMAS CRITICOS

### 1. Hero images repetitivas y genericas
Los 11 emails usan el mismo formato: persona sonriente con laptop + badges de tarjetas. Despues del 3er email, el usuario ya no registra la imagen — se vuelve "wallpaper". Especialmente grave en Reactivacion donde necesitas romper el patron para recapturar atencion.

**Recomendacion:** Variar formatos visuales — usar ilustraciones en algunos, screenshots del producto en otros, o eliminar el hero en emails cortos (Activacion A1 no necesita hero gigante para decir "pide tu kit").

### 2. Activacion A1 es un desperdicio
El email mas importante del journey (celebracion del 1er cobro) es el mas debil visualmente. Solo muestra un sticker del logo Payphone con fondo naranja y un parrafo de texto con CTA "Quiero mi kit gratuito". No celebra nada — no hay confetti visual, no muestra el monto cobrado, no hay refuerzo emocional del logro.

**Recomendacion:** Este email deberia gritar "LO LOGRASTE". Mostrar el monto real del cobro ({{amount}}), un badge de "Primer Cobro Completado", y recien despues el upsell del kit.

### 3. Reactivacion R2 y R3 — CTAs debiles e identicos
Ambos usan "Necesitas ayuda con tus cobros?" como CTA principal. Es pasivo, no motiva accion, y es el mismo boton repetido. Un usuario dormant de 35+ dias no va a hacer click en "necesito ayuda" — no siente que tenga un problema.

**Recomendacion:** R2 deberia tener "Quiero volver a cobrar" como primary CTA. R3 deberia diferenciarse completamente — quizas un CTA de encuesta ("Cuentanos que paso, 30 segundos").

### 4. Email E5 (Bienvenida cierre) es demasiado corto y debil
Es el ultimo email antes de que el usuario se pierda y pase a Reactivacion. Tiene solo 4 lineas de copy y dos CTAs genericos. Deberia ser el email con mas urgencia y valor del journey completo — en cambio se siente como un afterthought.

### 5. Falta "Hola {{Name}}" en varios emails
E1 y E2 no tienen personalizacion visible — saltan directo al contenido. E3, E4, E5 si usan "Hola Name,". Inconsistente.

### 6. Footer identico en los 11 emails
"Nuestras Soluciones / Para Personas / Para Negocios / Ayuda al Cliente / Darse de baja" — Esta bien como estandar pero es una oportunidad perdida. En Activacion podrias linkear a features avanzadas. En Reactivacion podrias linkear a soporte directo.

---

## PROBLEMAS DE DISENO

| Issue | Emails afectados | Severidad |
|-------|-----------------|-----------|
| Hero image ocupa 60%+ del viewport — el mensaje real queda below the fold en movil | Todos | **Alta** |
| Subject lines sin personalizacion (no {{Name}}, no {{business_name}}) | Todos | Media |
| Preheader text es descriptivo pero no genera curiosidad | Todos | Media |
| Tipografia del body text se ve muy pequena vs. el hero gigante — proporcion desbalanceada | E1, E4, R1 | Media |
| Social proof (E4) usa 4 testimonios en grid 2x2 — en movil se vuelve dificil de leer | E4 | Media |
| E2 tiene screenshots del producto muy pequenos para verse en movil | E2 | **Alta** |
| Activacion A3 mezcla 3 canales (QR, Link, Boton) con fotos que se ven casi iguales | A3 | Baja |

---

## RECOMENDACIONES PRIORITARIAS

### 1. Reducir hero images al 30-40% del viewport
El mensaje principal debe verse sin scroll en movil. El hero actual es lindo pero no comunica — es decorativo.

### 2. Redisenar Activacion A1 como email de celebracion real
Monto cobrado prominente, badge visual, confetti/ilustracion, y despues el upsell del kit como beneficio secundario.

### 3. Diferenciar los CTAs de Reactivacion R2 y R3
Cada email necesita un CTA unico que refleje una estrategia diferente (social proof vs. tranquilidad vs. diagnostico).

### 4. Agregar un progress indicator visual en Bienvenida E1-E5
Algo como "Paso 1 de 3" o una barra de progreso sutil para que el usuario sepa cuanto falta para activarse.

### 5. A/B test de subjects con y sin personalizacion
"Hola {{Name}}, tu primer cobro..." vs. el subject actual generico.

---

## VEREDICTO GENERAL

**7/10** — Base solida de brand, fotografia y tono. Pero el diseno es demasiado homogeneo (todos los emails se ven iguales), los CTAs de Reactivacion son debiles, y el email de celebracion del 1er cobro (el momento mas importante del lifecycle) esta sub-aprovechado.

---

## PROXIMOS PASOS

- [ ] Revisar este feedback con equipo creativo (Pablo Suarez)
- [ ] Priorizar rediseno de Activacion A1 (celebracion 1er cobro)
- [ ] Proponer variantes de hero images para A/B test
- [ ] Implementar personalizacion {{Name}} en todos los emails
- [ ] Crear CTAs diferenciados para R2 y R3
- [ ] Testear reduccion de hero image en E1 y medir scroll depth

---

*Feedback generado el 2 de abril, 2026 — Val Infante, CGO Payphone*

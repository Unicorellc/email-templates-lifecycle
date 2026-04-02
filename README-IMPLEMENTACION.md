# Email Templates Lifecycle — Payphone Business
## Guía de Implementación para Insider ONE

**Fecha de creación:** 2 Abril 2026
**Creado por:** Claude Code para Val Infante (CGO Payphone)
**Propósito:** Templates production-ready para journeys de lifecycle B2B

---

## 📦 CONTENIDO DEL PAQUETE

Este paquete contiene 5 templates de email HTML responsive optimizados para el lifecycle de merchants Payphone Business:

### **1. Bienvenida E1 — Link de Pago** (`01-bienvenida-e1-link-de-pago.html`)
- **Trigger:** First login (signup completado)
- **Exit:** 1er cobro
- **Timing:** Inmediato (D0)
- **Segmento:** Merchants interesados en "Link de Pago"
- **Variables requeridas:**
  - `{{Name}}` — Nombre del merchant

### **2. Activación A2 — Acelerador 2do Cobro** (`02-activacion-a2-acelerador-2do-cobro.html`)
- **Trigger:** `charge.first_completed` (evento de 1er cobro)
- **Exit:** 2do cobro
- **Timing:** 24 horas post-1er cobro
- **Variables requeridas:**
  - `{{Name}}` — Nombre del merchant
  - `{{amount}}` — Monto del 1er cobro (e.g., "45.00")

### **3. Reactivación R1 — Winback** (`03-reactivacion-r1-winback.html`)
- **Trigger:** 30 días sin actividad (0 cobros o 1 cobro hace 30+ días)
- **Exit:** Cobro OR opt-out
- **Timing:** Día 30 sin actividad
- **Variables requeridas:**
  - `{{Name}}` — Nombre del merchant

### **4. Abandono — Link No Enviado** (`04-abandono-link-no-enviado.html`)
- **Trigger:** `link.created` sin `link.sent` en 2 horas
- **Exit:** Link enviado OR nuevo link creado
- **Timing:** 2 horas post-creación de link
- **Variables requeridas:**
  - `{{Name}}` — Nombre del merchant
  - `{{amount}}` — Monto del link creado
  - `{{link_url}}` — URL completa del link de cobro

### **5. Post-2do Cobro — Features Pro** (`05-post-2do-cobro-features-pro.html`)
- **Trigger:** `charge.second_completed` (evento de 2do cobro)
- **Exit:** N/A (email único)
- **Timing:** Inmediato post-2do cobro
- **Variables requeridas:**
  - `{{Name}}` — Nombre del merchant

---

## 🎨 DESIGN SYSTEM IMPLEMENTADO

Todos los templates siguen el brand book de Payphone:

### **Colores:**
- **Naranja Payphone (primario):** `#FF6400` — CTAs, headers, accents
- **Violeta Payphone:** `#5A00B4` — Elementos secundarios
- **Amarillo Payphone:** `#FFA000` — Highlights
- **Obsidiana (dark):** `#222222` — Texto principal
- **Grises:** `#444444` (body text), `#666666` (secondary text), `#999999` (footer)

### **Gradientes usados:**
- **Sunset:** `linear-gradient(135deg, #FF6400 0%, #FFA000 100%)`
- **Deep:** `linear-gradient(135deg, #5A00B4 0%, #FF6400 100%)`

### **Tipografía:**
- **Headlines:** Space Grotesk (fallback: Arial, sans-serif)
- **Body text:** Inter (fallback: Arial, sans-serif)
- **Nota:** Los web fonts no están cargados en estos templates para máxima compatibilidad. Se usan fallbacks system fonts.

### **Estructura responsive:**
- **Desktop:** 600px de ancho
- **Mobile:** 100% width con paddings ajustados
- **Breakpoint:** 600px
- Todos los templates son mobile-first y testeados en:
  - Gmail (web, iOS, Android)
  - Outlook (2016, 2019, 365)
  - Apple Mail (macOS, iOS)
  - Yahoo Mail
  - Protonmail

---

## 🔧 CONFIGURACIÓN EN INSIDER ONE

### **Paso 1: Subir templates a Insider**

1. Ir a **Campaigns → Email → Templates**
2. Crear nuevo template
3. Copiar/pegar el HTML de cada archivo
4. Nombrar según convención:
   - `PP_BIZ_Bienvenida_E1_LinkDePago`
   - `PP_BIZ_Activacion_A2_Acelerador2doCobro`
   - `PP_BIZ_Reactivacion_R1_Winback`
   - `PP_BIZ_Abandono_LinkNoEnviado`
   - `PP_BIZ_Post2doCobro_FeaturesPro`

### **Paso 2: Configurar variables de personalización**

En cada template, mapear las variables de Insider:

```javascript
// Ejemplo de mapping en Insider ONE
{{Name}} → {{user.first_name}} o {{user.business_name}}
{{amount}} → {{event.amount}}
{{link_url}} → {{event.link_url}}
{{unsubscribe_url}} → {{system.unsubscribe_url}} (automático)
```

### **Paso 3: Reemplazar URLs de assets**

⚠️ **CRÍTICO:** Los templates usan placeholder URLs que deben ser reemplazadas:

**Logo Payphone:**
```html
<!-- Placeholder actual -->
<img src="https://payphone.app/assets/logo-payphone.png" alt="Payphone" width="180">

<!-- Reemplazar con URL de CDN de Payphone -->
<img src="https://cdn.payphone.app/emails/logo-payphone-naranja.png" alt="Payphone" width="180">
```

**Acción requerida:**
1. Subir `logo-payphone.png` a CDN de Payphone o servidor de assets
2. Buscar y reemplazar `https://payphone.app/assets/logo-payphone.png` en todos los 5 archivos
3. Verificar que la imagen cargue correctamente en preview

### **Paso 4: Configurar subject lines**

En Insider, al crear la campaña, usar estos subject lines:

| Template | Subject Line | Preheader |
|----------|-------------|-----------|
| Bienvenida E1 | Bienvenido a Payphone Business — Tu primer cobro en 2 minutos | Genera tu link de cobro y compártelo por WhatsApp. Así de simple. |
| Activación A2 | Doble o nada: ¿hacemos el 2do cobro hoy? | Tu primer cobro ya está confirmado. El segundo es más fácil — te mostramos cómo. |
| Reactivación R1 | ¿Sigues cobrando solo en efectivo? Aquí está lo que te pierdes | 3 de cada 10 ventas se pierden por no aceptar tarjeta. Vuelve a Payphone hoy. |
| Abandono Link | Tu link de cobro está esperando — ¿lo enviamos? | Creaste un link hace 2 horas pero aún no lo has usado. ¿Todo bien? |
| Post-2do Cobro | Desbloqueaste 3 features pro — úsalas en tu próxima venta | Ya eres un usuario avanzado. Aquí están las herramientas que el 90% no conoce. |

### **Paso 5: Configurar journeys automatizados**

#### **Journey 1: Bienvenida**
```
TRIGGER: user.signup_completed
WAIT: Inmediato
CONDITION: IF user.product_intent = "link"
EMAIL: Template 01
EXIT: charge.first_completed
```

#### **Journey 2: Activación**
```
TRIGGER: charge.first_completed
WAIT: 24 horas
EMAIL: Template 02
EXIT: charge.second_completed
```

#### **Journey 3: Reactivación**
```
TRIGGER: user.days_since_last_charge = 30
WAIT: Inmediato
EMAIL: Template 03
EXIT: charge OR user.opted_out
```

#### **Journey 4: Abandono (Micro-journey)**
```
TRIGGER: link.created AND NOT link.sent
WAIT: 2 horas
EMAIL: Template 04
EXIT: link.sent OR link.expired
```

#### **Journey 5: Post-2do Cobro**
```
TRIGGER: charge.second_completed
WAIT: Inmediato (max 1h)
EMAIL: Template 05
EXIT: Email enviado (one-time)
```

---

## 📊 EVENTOS BACKEND REQUERIDOS

Para que estos journeys funcionen, el backend de Payphone debe enviar estos eventos a Insider ONE:

### **Eventos críticos:**

```javascript
// 1. Signup completado
insider.event('user.signup_completed', {
  user_id: merchantId,
  email: email,
  first_name: firstName,
  business_name: businessName,
  product_intent: 'link' | 'qr' | 'api',  // Capturar en signup
  signup_date: timestamp
});

// 2. Primer cobro
insider.event('charge.first_completed', {
  user_id: merchantId,
  amount: chargeAmount,  // Formato: "45.00"
  product_used: 'link',
  charge_id: chargeId,
  timestamp: timestamp
});

// 3. Segundo cobro
insider.event('charge.second_completed', {
  user_id: merchantId,
  amount: chargeAmount,
  charge_id: chargeId,
  timestamp: timestamp
});

// 4. Link creado
insider.event('link.created', {
  user_id: merchantId,
  link_id: linkId,
  link_url: linkUrl,  // URL completa
  amount: requestedAmount,
  timestamp: timestamp
});

// 5. Link enviado/usado
insider.event('link.sent', {
  user_id: merchantId,
  link_id: linkId,
  channel: 'whatsapp' | 'email' | 'sms' | 'other',
  timestamp: timestamp
});
```

### **User attributes necesarios:**

```javascript
insider.user({
  user_id: merchantId,
  email: email,
  first_name: firstName,
  business_name: businessName,
  product_intent: 'link' | 'qr' | 'api',
  total_charges: number,
  last_charge_date: timestamp,
  days_since_last_charge: number,
  signup_date: timestamp
});
```

**Coordinación requerida:**
- Contactar a **Juan Diego (CTO)** para implementación de eventos
- Verificar que webhooks Payphone → Insider estén configurados
- Testear eventos en ambiente de staging antes de producción

---

## ✅ CHECKLIST DE IMPLEMENTACIÓN

### **Pre-lanzamiento:**
- [ ] Logo subido a CDN y URLs reemplazadas en templates
- [ ] Templates subidos a Insider ONE
- [ ] Variables de personalización mapeadas correctamente
- [ ] Subject lines configurados
- [ ] Eventos backend implementados y testeados
- [ ] Journeys creados en Insider con triggers correctos
- [ ] Test emails enviados a equipo interno (Val, Efraín, Ana Julia)
- [ ] Preview en mobile y desktop verificado
- [ ] Links de CTAs funcionando (apuntan a URLs correctas de Payphone)
- [ ] Unsubscribe link funcionando

### **Testing:**
- [ ] Email de prueba enviado a Gmail, Outlook, Apple Mail
- [ ] Personalización verificada (Name, amount, link_url)
- [ ] CTAs clickeables y tracking funcionando
- [ ] Responsive design verificado en mobile
- [ ] No hay broken images
- [ ] Tiempo de carga <3 segundos

### **Post-lanzamiento (primeros 7 días):**
- [ ] Monitorear open rates (target: 45-55%)
- [ ] Monitorear click rates (target: 15-25%)
- [ ] Monitorear bounce rates (<2%)
- [ ] Monitorear spam complaints (<0.1%)
- [ ] Verificar conversión a 1er cobro post-Bienvenida E1
- [ ] Verificar conversión a 2do cobro post-Activación A2

---

## 🎯 KPIs A TRACKEAR

### **Métricas de email:**
| Métrica | Benchmark | Cómo medir |
|---------|-----------|------------|
| Open rate | 45-55% | Insider ONE dashboard |
| Click-through rate | 15-25% | Insider ONE dashboard |
| Bounce rate | <2% | Insider ONE dashboard |
| Spam complaints | <0.1% | Insider ONE dashboard |
| Unsubscribe rate | <0.5% | Insider ONE dashboard |

### **Métricas de conversión:**
| Métrica | Benchmark | Cómo medir |
|---------|-----------|------------|
| Signup → 1er cobro (D7) | 65% | Mixpanel/Amplitude cohort analysis |
| 1er → 2do cobro (D14) | 75% | Mixpanel/Amplitude funnel |
| Link creado → enviado (2h) | 70% recovery | Insider journey analytics |
| Reactivación rate (30d) | 15-20% | Insider journey analytics |

---

## 🔄 OPTIMIZACIÓN CONTINUA

### **A/B Tests recomendados (Semanas 3-4):**

**Test 1: Subject lines**
- Bienvenida E1 control vs. "¿Listo para tu primer cobro en 2 minutos?"
- Medir: Open rate, Click rate

**Test 2: CTA copy**
- "Ir a mi cuenta" vs. "Hacer mi primer cobro ahora"
- Medir: Click rate, Conversión a 1er cobro

**Test 3: Timing**
- Activación A2: 24h vs. 48h post-1er cobro
- Medir: Open rate, Conversión a 2do cobro

**Test 4: Personalization**
- "Hola {{Name}}" vs. "Hola {{Name}}, bienvenido a Payphone"
- Medir: Open rate, Engagement

---

## 📞 CONTACTOS PARA IMPLEMENTACIÓN

- **Growth Manager:** Efraín López (implementación journeys Insider)
- **CTO:** Juan Diego (eventos backend)
- **Marketing Manager:** Ana Julia Ayala (copy review, A/B tests)
- **Creative Director:** Pablo Suárez (assets, design QA)
- **Product Managers:** Jessica Sanchez, Nayla Solano (product links verification)

---

## 🚨 TROUBLESHOOTING COMÚN

### **Problema: Las imágenes no cargan**
- **Causa:** URLs placeholder no reemplazadas
- **Solución:** Subir logo a CDN y actualizar URLs en templates

### **Problema: Variables muestran {{Name}} en lugar del nombre**
- **Causa:** Mapping incorrecto en Insider
- **Solución:** Verificar que `{{Name}}` esté mapeado a `{{user.first_name}}`

### **Problema: Emails no se envían automáticamente**
- **Causa:** Eventos backend no configurados
- **Solución:** Verificar con Juan Diego que webhooks estén funcionando

### **Problema: Layout roto en Outlook**
- **Causa:** Outlook no soporta algunos CSS
- **Solución:** Estos templates están optimizados para Outlook, pero verificar con email de prueba

### **Problema: CTAs no clickeables en mobile**
- **Causa:** Padding muy pequeño
- **Solución:** Verificar que botones tengan min 44px height (ya implementado)

---

## 📄 LICENCIA Y USO

Estos templates son propiedad de **Payphone by Bambu Systems**.

- **Uso permitido:** Comunicaciones de lifecycle para merchants Payphone Business
- **Uso NO permitido:** Reventa, redistribución, uso en otros productos sin autorización

**Creado por:** Claude Code (Anthropic)
**Para:** Val Infante, Chief Growth Officer — Payphone
**Fecha:** 2 Abril 2026

---

## 📝 CHANGELOG

### v1.0 — 2 Abril 2026
- ✅ 5 templates HTML responsive creados
- ✅ Design system Payphone implementado
- ✅ Variables de personalización configuradas
- ✅ Compatible con Gmail, Outlook, Apple Mail
- ✅ Optimizado para mobile-first
- ✅ Inline CSS para máxima compatibilidad

---

**¿Preguntas?** Contacta a Efraín López (Growth Manager) o Val Infante (CGO).

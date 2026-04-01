# Documento intermediário — Book Appointment (arnoldlopez.net)

Ponto de partida para o redesign. Fonte: `index.html` (Elementor + Gravity Forms).

**SEO / meta (referência)**

- **Título:** Houston Injury, Criminal & Immigration Lawyer | Arnold R. Lopez  
- **Descrição:** Need help with injury, immigration, or criminal defense in Houston? Get trusted legal support. Call (713) 695-2000. Se habla español.

---

# HERO

## Copy

**H1:** Arnold Lopez: Expert Legal Services in Houston, TX

**Subtítulo:** Specializing in Criminal Law & Litigation, Immigration & Personal Injury in Houston

**CTAs**

- Schedule Online → âncora `#contact-form`
- Call Now: (713) 695-2000 → `tel:7136952000`

**Imagem:** retrato “Meet Arnold Lopez” (lado direito no desktop).

## Layout

```
+------------------------------------------------------------------+
|  [fundo com overlay]                                              |
|  +---------------------------+  +------------------------------+  |
|  | H1 (Arnold Lopez...)      |  |                              |  |
|  | Subtítulo (especialidades)|  |     [FOTO — Arnold Lopez]    |  |
|  |                           |  |                              |  |
|  | [Schedule Online] [Call]  |  |                              |  |
|  +---------------------------+  +------------------------------+  |
+------------------------------------------------------------------+
     ~50% texto                          ~50% imagem
```

*(Mobile: empilha — texto em cima, imagem abaixo; botões em linha ou coluna conforme breakpoint.)*

---

# SOBRE O ESCRITÓRIO + FORMULÁRIO DE CONSULTA

**ID / âncora:** `#contact-form` (divisor superior/inferior em “tilt” no HTML original).

## Copy

**Rótulo do divisor:** About Arnold Lopez Attorney At Law

**H2:** Expert Legal Attorney in Houston

**Corpo (intro):**  
Welcome to Arnold Lopez Attorney At Law, a trusted and respected law firm serving the legal needs of individuals and families in Houston, Texas, and beyond. Led by lead attorney Arnold Lopez, our firm is dedicated to providing expert legal advocacy and personalized solutions across a spectrum of practice areas.

**H3:** A Commitment to Excellence  
At Arnold Lopez Attorney At Law, we pride ourselves on our unwavering commitment to excellence in legal representation. With years of experience and a deep understanding of the law, our team of attorneys is equipped to handle even the most complex legal matters with skill and precision.

**H3:** Client-Centered Approach  
At Arnold Lopez Attorney At Law, we understand that every case is unique, and every client deserves personalized attention and care. We take the time to listen to our clients, understand their needs and concerns, and develop tailored legal strategies designed to achieve the best possible outcome.

**Coluna do formulário — H2:** Schedule A Consultation

**Formulário (Gravity Forms — formulário 2)**

- Legenda obrigatória: `"*"` indicates required fields  
- Campos visíveis ao usuário:
  - Full Name * (placeholder: Full Name *)
  - Email * (placeholder: Email *)
  - Phone * (placeholder: Phone *) — máscara `(999) 999-9999` no JS
  - Select Service — opções: Criminal Defense | Immigration | Personal Injury | Civil Law | Family Law (placeholder: Select Service *)
  - Tell Us About Your Case (textarea)
  - CAPTCHA (reCAPTCHA)
- **Submit** (valor do botão: Submit)

*(Honeypot oculto “Name” para validação — não exibir no novo design como campo visível.)*

## Layout

```
+------------------------------------------------------------------+
|  ~~ divisores tilt topo/base ~~                                   |
|  +------------------------------+  +---------------------------+  |
|  | [About Arnold Lopez...]      |  | Schedule A Consultation   |  |
|  |                              |  |                           |  |
|  | H2 Expert Legal Attorney...  |  | [Nome] [Email]            |  |
|  | parágrafos + H3 + H3         |  | [Phone] [Select Service]  |  |
|  |                              |  | [Tell us — textarea]      |  |
|  |                              |  | [CAPTCHA]                 |  |
|  |                              |  | [Submit]                  |  |
|  +------------------------------+  +---------------------------+  |
+------------------------------------------------------------------+
```

---

# PERFIL DO ADVOGADO (BIO ESTENDIDA)

## Copy

**Bloco esquerdo (sobre a foto / cartão):**

- **H2:** Arnold Lopez  
- **Subtítulo:** Lead Attorney  
- **Linha de especialidade:** Specializing in Criminal Law & Litigation, Immigration & Personal Injury  

*(Mesma imagem do hero em coluna dedicada.)*

**Coluna direita — biografia:**

Arnold Lopez is more than just a skilled attorney; he is a dedicated advocate for his clients’ rights and a respected figure in the legal community. With a passion for justice and a commitment to excellence, Arnold has built a reputation for providing expert legal representation and personalized solutions to individuals and families in Houston, Texas, and beyond.

**H3:** Experience and Expertise  
Arnold’s journey in the legal profession began with a steadfast determination to make a positive difference in people’s lives. After earning his law degree from a prestigious institution, he quickly gained invaluable experience working in various legal settings, honing his skills in litigation, negotiation, and client advocacy.

**H3:** A Compassionate Approach  
What sets Arnold apart is not just his legal expertise but also his compassionate approach to client representation. He understands that navigating the legal system can be intimidating and overwhelming, especially during challenging times. That’s why he takes the time to listen to his clients, understand their unique circumstances, and provide them with the support and guidance they need every step of the way.

**H3:** A Trusted Attorney  
Over the years, Arnold has earned the trust and respect of his clients, colleagues, and peers in the legal community. His dedication to his clients’ causes, his unwavering commitment to justice, and his track record of success have solidified his reputation as a trusted advocate for those in need.

## Layout

```
+------------------------------------------------------------------+
|  +------------------------+  +--------------------------------+  |
|  | [overlay de fundo]     |  | Parágrafos longos + H3 + H3    |  |
|  | [FOTO — mesmo asset]   |  | + H3                           |  |
|  |                        |  |                                |  |
|  | [cartão / stack:]      |  |                                |  |
|  |  Arnold Lopez          |  |                                |  |
|  |  Lead Attorney         |  |                                |  |
|  |  Especialidades (1 ln) |  |                                |  |
|  +------------------------+  +--------------------------------+  |
+------------------------------------------------------------------+
```

---

# ÁREAS DE ATUAÇÃO — INTRODUÇÃO

## Copy

**Rótulo do divisor:** Ready to Protect Your Rights

**H2:** Our Areas of Expertise: Specializations at Arnold Lopez Attorney At Law

**Parágrafo:**  
Explore our comprehensive range of legal expertise, covering criminal defense, immigration, personal injury, civil law, and family matters. At Arnold Lopez Attorney At Law, we’re here to provide tailored solutions for your legal needs.

## Layout

```
+------------------------------------------------------------------+
|  ~~ tilt topo ~~                                                 |
|  +--------------------------------------------------------------+|
|  | [Ready to Protect Your Rights]                               ||
|  | H2 (Our Areas of Expertise...)                               ||
|  | Parágrafo introdutório                                       ||
|  +--------------------------------------------------------------+|
+------------------------------------------------------------------+
```

---

# ÁREAS DE ATUAÇÃO — GRID (ICON BOXES)

## Copy

**Linha 1 (3 colunas)**

1. **Criminal Defense**  
   From minor infractions to serious felonies, we provide aggressive defense strategies to protect the rights and freedoms of our clients.

2. **Immigration**  
   We provide compassionate guidance and effective representation for individuals and families navigating complex immigration law to find solutions.

3. **Civil Law**  
   We manage diverse civil legal cases, such as contract and property disputes, offering comprehensive solutions for our clients' legal needs.

**Linha 2 (2 colunas)**

4. **Personal Injury**  
   In cases of injury caused by another's negligence, we stand ready to support you in seeking rightful justice and compensation for your losses.

5. **Family Law**  
   From divorce and child custody to adoption and paternity issues, we provide compassionate advocacy for families facing legal challenges.

## Layout

```
+------------------------------------------------------------------+
|  +----------------+ +----------------+ +----------------+        |
|  | [ícone]        | | [ícone]        | | [ícone]        |        |
|  | Criminal       | | Immigration    | | Civil Law      |        |
|  | Descrição...   | | Descrição...   | | Descrição...   |        |
|  +----------------+ +----------------+ +----------------+        |
|                                                                   |
|  +---------------------------+ +---------------------------+      |
|  | [ícone] Personal Injury   | | [ícone] Family Law        |      |
|  | Descrição...              | | Descrição...              |      |
|  +---------------------------+ +---------------------------+      |
+------------------------------------------------------------------+
     (3 cols desktop → empilha no mobile; segunda linha 2 cols)
```

---

# DEPOIMENTOS (WIDGET EXTERNO)

## Copy

**Rótulo do divisor:** What Our Clients Says *(grafia original no site)*

**H2:** Client Testimonials: Hear From Those We've Helped

**Conteúdo dinâmico:** shortcode / TrustIndex (`loader.js` — avaliações Google). No HTML estático não há texto de depoimentos embutido; o bloco é preenchido por script.

## Layout

```
+------------------------------------------------------------------+
|  ~~ tilt topo e base ~~                                          |
|  +--------------------------------------------------------------+|
|  | [What Our Clients Says]                                    ||
|  | H2 Client Testimonials...                                  ||
|  | +----------------------------------------------------------+ |
|  | | [IFRAME / widget TrustIndex — avaliações em tempo real]   | |
|  | +----------------------------------------------------------+ |
|  +--------------------------------------------------------------+|
+------------------------------------------------------------------+
```

---

# CTA FINAL — AGENDAR CONSULTA

## Copy

**Rótulo do divisor:** Ready to Protect Your Rights

**H2:** Schedule A Consultation Today

**Parágrafo:**  
If you’re facing a legal issue, we’re here to help. Contact Arnold Lopez Attorney At Law today to schedule a consultation with one of our experienced attorneys. Let us put our knowledge, skill, and dedication to work for you.

**Botão:** Schedule Now → `#contact-form`

## Layout

```
+------------------------------------------------------------------+
|  ~~ tilt topo e base ~~                                          |
|  +--------------------------------------------------------------+|
|  | [Ready to Protect Your Rights]                               ||
|  | H2 Schedule A Consultation Today                               ||
|  | Parágrafo de fechamento                                        ||
|  |                                                                ||
|  |              [ Schedule Now ]                                ||
|  +--------------------------------------------------------------+|
+------------------------------------------------------------------+
```

---

# ELEMENTOS GLOBAIS (FORA DO FLUXO PRINCIPAL)

## Tradução (GTranslate)

- Widget fixo canto superior direito: alternância **English** / **Spanish** (bandeiras).

## Scripts de rastreamento

- Google Tag Manager, gtag, CallRail (`window.crwpVer`), etc. — manter decisão no redesign (consentimento / performance).

---

# MAPA DE ROLAGEM (ORDEM DAS DOBRAS)

1. Hero  
2. Sobre o escritório + formulário (âncora `#contact-form`)  
3. Perfil / bio estendida (Arnold Lopez)  
4. Intro “Areas of Expertise”  
5. Grid de 5 especialidades  
6. Depoimentos (widget)  
7. CTA final “Schedule A Consultation Today”  

---

*Gerado como documento intermediário para redesign; ajustar copy e nomenclatura de seções conforme nova IA de conteúdo.*

# Referência de construção — Landing Page Estância do Lago

> Benchmark analisado: **Beach Park** (beachpark.com.br). O objetivo NÃO é replicar a stack
> de um resort, e sim **copiar a estrutura de conversão** e executá-la enxuta, no tamanho de
> uma ME. Documento de trabalho — data: 04/08/2026.

---

## 1. O que DÁ pra copiar do Beach Park (e como adaptar)

| Padrão do Beach Park | Como vira na Estância |
|---|---|
| **Hero com vídeo de fundo** (`<video autoplay loop muted playsinline>`) | Vídeo curto do lago/drone, **leve e otimizado** (poster + loop de poucos segundos), pra abrir em <2,5 s no 4G de Marabá. O deles é 1920 px; o nosso tem que ser enxuto. |
| **Bloco de reserva em destaque** ("Faça sua reserva agora") | Mantém o destaque, mas troca o motor hoteleiro por **capta-e-agenda via WhatsApp / IA do Lago**. Sem PMS. |
| **Grid de "Vantagens" com ícones** | Seção "o que tem pra fazer" (lago, piscina, playground, quiosques). |
| **Galeria em slider** | Fotos e reels reais — munição já existe (reel de 738 mil views). |
| **"Como chegar" com mapa** | Mapa + Praia do Geladinho + *"dá pra vir de carro comum"* (informação de conversão). |
| **Chat de atendimento** (Asksuite / SmartTalks) | Substituído pela **"IA do Lago"** custom — melhor que plugin genérico de hotelaria. |
| **Botão flutuante de contato** | WhatsApp flutuante (implementado na landing). |
| **SEO estruturado** (Yoast, canonical, dados estruturados) | Disciplina copiada: `title`/`description` + schema LocalBusiness pro Google. |

## 2. O que NÃO dá certo pra Estância (não copiar)

- **Motor de reservas hoteleiro** (Infotravel / PMWeb / "Motor Niara") — a Estância não é hotel;
  reserva é lead no CRM, não booking engine.
- **Peso enterprise**: 239 imagens + CloudFront/AWS. A vantagem da Estância é ser **leve**.
- **Zoo de rastreamento** (Meta, TikTok, Pinterest, Kwai, Trackier, Affilired, Salesforce).
  Começar só com **GTM + GA4 + pixel da Meta**; o resto é overkill.
- **Multi-subdomínio** (travel., ingresso., pacotes., resorts.) e **Bedrock/Composer** —
  arquitetura de multi-produto de resort. A Estância é **uma página só**.
- **Weglot multilíngue** — o público é o Brasil; pt-BR basta no começo.

**Resumo:** copiamos a estrutura de conversão e o hero com vídeo; descartamos a infra de resort
(PMS, CDN pesada, rastreamento em excesso, multi-site).

---

## 3. Wireframe — estrutura de seções da landing

Azul = herdado do Beach Park · Verde = específico da Estância.

| # | Seção | Origem | Função na conversão |
|---|-------|--------|---------------------|
| — | **Barra fixa** (logo + WhatsApp) | Beach Park | CTA de contato sempre visível |
| 1 | **Hero com vídeo do lago** + headline "Onde o dia rende." | Beach Park | Prova + promessa em 3 segundos |
| 2 | **Fatos rápidos** (Sáb/Dom · R$ 30 · como chegar · cozinha) | Estância | Responde as dúvidas antes de rolar |
| 3 | **Quando abre / Quanto custa** (incluso × à parte) | Estância | Preço visível = elimina a pergunta pública |
| 4 | **O que tem pra fazer** (grid: lago, piscina, playground, quiosques) | Beach Park | Mostra o "cabe todo mundo" |
| 5 | **O que tem pra comer** (cardápio do banco) | Estância | Galinha caipira como diferencial |
| 6 | **Galeria** (fotos/reels reais, slider) | Beach Park | Transforma alcance em desejo |
| 7 | **Dá pra fazer festa aqui** (eventos + formulário → CRM) | Estância | A linha de maior margem, capta-e-agenda |
| 8 | **Como chegar** (mapa + Praia do Geladinho) | Beach Park | Remove a última fricção |
| 9 | **Prova social** (Google 4,0 · 46 mil · 738 mil views) | Estância | Confiança |
| 10 | **Chamada final** (WhatsApp) | Beach Park | Conversão |
| — | **Rodapé** (contato, CNPJ, privacidade/LGPD) | Estância | Legal + institucional |
| — | **Flutuantes**: WhatsApp + IA do Lago | Estância | Atendimento sempre a um toque |

---

## 4. Identidade aplicada na landing

Amostrada do documento de marca (paleta pixel a pixel do selo):

| Cor | Código | Uso |
|---|---|---|
| Verde Estância | `#0C3C00` | Institucional: títulos, fundos sólidos |
| Dourado Sol | `#FCC018` | Acento/botão sobre o verde (nunca texto sobre claro) |
| Creme do Selo | `#FCF0D8` | Fundo alternativo, cartelas |
| Azul Lago Texto | `#1B6C93` | Links, subtítulos |
| Dourado Texto | `#8A5D00` | Texto dourado legível sobre claro |
| Grafite | `#241F1A` | Texto corrido |
| Branco Quente | `#FFFDF7` | Fundo base (nunca `#FFFFFF` puro) |

**Tipografia:** Fraunces (títulos) + Inter (corrido) — ambas SIL Open Font.
**Voz:** manter o calor e acrescentar o dado. Assinatura: *"Onde o dia rende."*

---

## 5. Pendências antes do ar

- [ ] **Vídeo do hero** otimizado (curto, leve, com poster).
- [ ] **Número de WhatsApp público** — confirmar: o de marca é `(94) 98408-6225`; a landing está
  apontando pra ele. Se o público for outro, trocar os links `wa.me`.
- [ ] **Logo/selo** em SVG/PNG transparente (hoje há só o placeholder "EL").
- [ ] **Fotos e reels reais** no lugar dos placeholders da galeria.
- [ ] **Mapa do Google** incorporado na seção "Como chegar".
- [ ] Ligar o formulário de eventos ao **CRM** (hoje abre o WhatsApp com os dados preenchidos).

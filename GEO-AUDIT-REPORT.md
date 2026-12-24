# GEO Audit Report: Grupo Alves Engenharia

**Data da auditoria:** 24/12/2026
**URL:** https://grupoalvesengenharia.com.br
**Tipo de negócio:** Local Business (empreiteira/construtora) com elementos de Agency (portfólio, case studies)
**Páginas analisadas:** 6 indexáveis (index, empreiteira-construtora-recife, reforma-residencial-boa-viagem, sobre, politica-de-privacidade, termos) + 2 corretamente não-indexáveis (404, obrigado-*)
**Método:** leitura direta do código-fonte de produção (confirmado idêntico ao deploy ao vivo via curl) + verificação ao vivo de robots.txt, headers HTTP, redirects e status codes + **verificação externa real de marca via busca web e fetch direto (Instagram, Google Maps, registro CNPJ)**, detalhada em `GEO-BRAND-MENTIONS.md`.

---

## Resumo Executivo

**GEO Score Geral: 57/100 (Fraco/Regular — faixa Poor)**

O site tem uma **fundação técnica excelente** (HTML 100% estático server-rendered, crawlers de IA sem bloqueio, `llms.txt`/`llms-full.txt` já publicados, headers de segurança fortes) e conteúdo com dados primários reais e verificáveis (obras nomeadas com cliente/bairro/ano, CNPJ, 5 reviews nominais). Mas o score geral é puxado para baixo por quatro lacunas estruturais: **autoridade de marca externa quase nula e agora confirmada por busca real** (nenhuma menção em LinkedIn, YouTube, Reddit, imprensa ou diretórios setoriais — só o próprio site e um Instagram inativo há 8 meses), **um possível conflito de interesse em uma das 5 reviews do schema** (ver Achado Crítico Adicional abaixo), **schema markup com erro de NAP** (telefone do schema diverge do WhatsApp usado em todos os CTAs) e **inconsistência de dados** (sitemap desatualizado, e-mail com domínio divergente). Nenhuma dessas lacunas exige reescrever o site — são, em sua maioria, correções pontuais de alto impacto.

### Score Breakdown

| Categoria | Score | Peso | Score Ponderado |
|---|---|---|---|
| AI Citability | 78/100 | 25% | 19.5 |
| Brand Authority | 15/100 | 20% | 3.0 |
| Content E-E-A-T | 53/100 | 20% | 10.6 |
| Technical GEO | 93/100 | 15% | 13.95 |
| Schema & Structured Data | 42/100 | 10% | 4.2 |
| Platform Optimization | 56/100 | 10% | 5.6 |
| **GEO Score Geral** | | | **≈57/100** |

> **Brand Authority confirmado por busca real (15/100).** A verificação externa (skill `geo-brand-mentions`, relatório completo em `GEO-BRAND-MENTIONS.md`) confirmou: CNPJ ativo e verificável (54.020.041/0001-79, aberto em 22/02/2024 — empresa tem só 22 meses, o que explica boa parte da baixa pegada externa), fundadora real (Yasmin Thuanny Alves da Silva Pessoa), e um Instagram real com 1.573 seguidores mas **sem post próprio há ~8 meses**. Nenhuma presença encontrada em LinkedIn, YouTube, Reddit, Wikipedia, imprensa ou diretórios do setor. A fórmula padrão da skill (muito pesada em YouTube/Reddit) daria 5/100; usamos 15/100 como leitura ajustada ao porte/idade real da empresa — ainda assim, uma das categorias mais fracas do audit.

## Achado Crítico Adicional (da verificação de marca)

A sócia-administradora da empresa — **Yasmin Thuanny Alves da Silva Pessoa**, confirmada via CNPJ — tem o mesmo nome incomum ("Yasmin Thuanny") de uma das 5 avaliações usadas no schema `Review`/`AggregateRating` do site. Não foi possível confirmar com certeza se é a mesma pessoa (sem acesso direto ao Google Business Profile), mas a coincidência exige **verificação manual urgente**: se a sócia avaliou a própria empresa, isso é conflito de interesse em avaliação, mesmo sendo uma pessoa real — reforça o já apontado risco de "self-serving review" do audit de Schema, e deve ser corrigido antes de qualquer outra ação deste relatório.

---

## Issues Críticos (corrigir imediatamente)

1. **Inconsistência de telefone (NAP) entre schema e site.** O JSON-LD `HomeAndConstructionBusiness` declara `telephone: "+5581998080553"`, mas todos os botões "Fale conosco" do site usam `wa.me/558193850266` — um número completamente diferente. Isso confunde buscadores e IAs sobre qual é o telefone real da empresa, e pode quebrar a correspondência com o Google Business Profile. *(index.html, empreiteira-construtora-recife.html, reforma-residencial-boa-viagem.html)*
2. **AggregateRating potencialmente não auditável/seletivo, e com possível conflito de interesse confirmado parcialmente.** O schema declara 5 de 5 avaliações, todas 5 estrelas (`reviewCount: "5"`). A verificação de marca (CNPJ) confirmou que a sócia-administradora se chama **Yasmin Thuanny Alves da Silva Pessoa** — nome que coincide com um dos 5 avaliadores listados ("Yasmin Thuanny") no schema. **Verificar urgentemente no Google Business Profile se é a mesma pessoa**; se for, é uma review da própria dona da empresa, o que configura conflito de interesse mesmo sendo uma avaliação "real". Adicionalmente, desde 2019 o Google não exibe rich snippet de estrelas para Review/AggregateRating self-publicado sobre a própria organização — hoje esse markup tem valor zero em SEO clássico, só semântico para IA.

## Issues de Alta Prioridade (corrigir em 1 semana)

1. **Ausência total de registro CREA/ART.** Nenhuma página menciona o número de registro no CREA (da pessoa jurídica ou da responsável técnica Yasmin Alves). Para uma empreiteira que se posiciona como "engenharia própria" no Brasil, isso é o selo legal de competência técnica — maior gap de Expertise/Trust do site.
2. **`sameAs` do schema Organization muito raso.** Apenas 2 links (Instagram + link curto de compartilhamento do Google Maps, `share.google/...`). Faltam: LinkedIn da empresa, URL canônica do Google Business Profile (Place ID, não o link de compartilhamento que depende de JS), e idealmente Wikidata. Esse mesmo gap foi sinalizado de forma independente por 3 dos 5 subagentes (AI Visibility, Platform Optimization, Schema).
3. **Página "Sobre" rasa (~420 palavras).** Sem ano de fundação, sem história da empresa, sem credenciais detalhadas da Yasmin Alves (formação, instituição), sem Person schema dedicado — hoje ela existe só como objeto embutido (`founder: {name, jobTitle}`) sem `@id`, `sameAs` ou `image` próprios.
4. **`llms.txt`/`llms-full.txt` cobrem só 3 das 6 páginas do sitemap.** Faltam `/sobre`, `/politica-de-privacidade` e `/termos` — um assistente de IA que só lê esses arquivos não sabe que a página Sobre existe.
5. **Nenhuma verificação no Bing Webmaster Tools / IndexNow.** Sem meta tag `msvalidate.01`, sem arquivo de chave IndexNow — maior gap específico de Bing Copilot (score 47/100, o mais baixo entre as 5 plataformas avaliadas).
6. **Schema de geolocalização e vídeo ausentes.** Falta `geo`/`hasMap` (lat/long) no `HomeAndConstructionBusiness` e `VideoObject` para os 3 vídeos institucionais embutidos — ambos relevantes para Google AI Overviews e Gemini.

## Issues de Média Prioridade (corrigir em 1 mês)

1. **Duplicação literal de copy entre páginas-irmãs.** O bloco de serviços avulsos (Fachada ACM/Piso Epóxi/Forro de Drywall/Pintura) é idêntico em `index.html` e `reforma-residencial-boa-viagem.html`; o portfólio de 4 projetos é idêntico em `index.html` e `empreiteira-construtora-recife.html`; as FAQs têm a mesma pergunta reformulada de forma quase idêntica nas 3 páginas.
2. **`sitemap.xml` desatualizado.** `index.html` e `empreiteira-construtora-recife.html` foram editados em 14/12/2026 (commit "Add photos to product cards"), mas o `lastmod` do sitemap ainda mostra 11/11/2026 — sinal de frescor incorreto para crawlers.
3. **Seção "Seis frentes de negócio" (home) é só rótulos vazios.** Cada card tem um `<h3>` + 2-4 palavras genéricas, sem elaboração nem dado concreto — não citável por IA, e nem aparece no `llms.txt`.
4. **CSP ainda em modo Report-Only.** `Content-Security-Policy-Report-Only` está configurado em `vercel.json`, mas não bloqueia nada ainda — é só telemetria, não proteção ativa contra XSS.
5. **Imagens sem `srcset`/`sizes`/`<picture>`.** Mesmo arquivo servido para mobile e desktop; `stock-reforma-corporativa.jpg` (318KB) e `project-parque-jaqueira.jpg` (204KB) são os piores casos.
6. **Vídeos sem transcrição e sem canal no YouTube.** 3 vídeos (institucional, depoimento, bastidores) hospedados só em MP4 local — invisíveis para extração de texto por IA e sem ganho de indexação de vídeo do Google/YouTube.
7. **Falta `dateModified`/`datePublished` visível no HTML.** Só existe no `sitemap.xml`; Perplexity e ChatGPT ponderam frescor de conteúdo visível na página.
8. **Catálogo de serviços (schema) incompleto.** `hasOfferCatalog`/`makesOffer` não cobre as 6 frentes de negócio da home nem os 4 serviços avulsos de reforma — só as páginas de serviço comercial/residencial têm `Service` schema.
9. **E-mail do schema usa domínio `.com`** (`comercial@grupoalvesengenharia.com`) enquanto o site é `.com.br` — vale confirmar se é proposital.

## Issues de Baixa Prioridade (otimizar quando possível)

1. `twitter:card` ausente em `politica-de-privacidade.html` e `termos.html`.
2. `og:image` genérico (`logo.png`) em 4 páginas em vez de imagem de conteúdo real.
3. `ratingValue`/`reviewCount` como string (`"5"`) em vez de número no schema.
4. `areaServed` como texto livre em vez de `Place`/`AdministrativeArea` estruturado.
5. Nenhum link de saída para fontes de autoridade do setor (CREA-PE, SINDUSCON-PE).
6. `robots.txt` não declara explicitamente os user-agents de IA (GPTBot, ClaudeBot, PerplexityBot etc.) em blocos próprios — funciona hoje por herança do `User-agent: *`, mas é frágil a edições futuras.
7. Reviews do schema não linkam à fonte pública (Google), reduzindo verificabilidade.
8. `speakable` ausente no `FAQPage` — as respostas já são curtas e diretas, candidatas naturais.

---

## Category Deep Dives

### AI Citability (78/100)

Ponto forte do site. Passagens com score alto de citabilidade: a FAQ sobre área de atendimento (92/100, estruturada em `<details><summary>` + `FAQPage` JSON-LD), os dados de obras entregues com cliente/bairro/ano nomeados (85/100: "CAOA Changan — Imbiribeira, Recife/PE — 2026"), e o NAP estruturado (75/100). Pontos fracos: a seção "Seis frentes de negócio" (22/100, só rótulos) e os vídeos sem transcrição (15/100).

### Brand Authority (15/100 — confirmado por busca real)

Confirmado via busca web e fetch direto (relatório completo em `GEO-BRAND-MENTIONS.md`): a empresa é legítima (CNPJ ativo desde 22/02/2024, endereço e fundadora reais, Instagram real com 1.573 seguidores), mas **não tem nenhuma presença de terceiros** — nenhuma menção em LinkedIn, YouTube, Reddit, Wikipedia, imprensa ou diretórios setoriais do ramo (SINDUSCON-PE, Solutudo, Ohub), e o Instagram está sem post próprio há ~8 meses. Parte da baixa pegada se explica pela empresa ter só 22 meses de existência — mas isso significa que, hoje, nenhuma IA tem fonte independente para corroborar o que o site diz sobre si mesmo.

### Content E-E-A-T (53/100)

Experience: projetos reais nomeados, mas 2 das fotos de serviço são "imagem ilustrativa" (stock), declaradas de forma transparente. Expertise: liderança técnica nomeada (Yasmin Alves, engenheira e diretora), mas sem nº de CREA em lugar nenhum. Authoritativeness: página Sobre curta, sem história da empresa. Trustworthiness: ponto mais forte — Política de Privacidade e Termos sólidos (LGPD citada corretamente), CNPJ e endereço visíveis, transparência sobre imagens ilustrativas e sobre o processo comercial.

### Technical GEO (93/100)

Ponto mais forte do site. HTML 100% estático server-rendered — qualquer crawler de IA que não executa JS vê 100% do conteúdo. Crawlability impecável (robots.txt sem bloqueios, sitemap bem formado, meta robots corretos, canonicals self-referencing, redirects em hop único). Security headers fortes (HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) com uma exceção: CSP ainda em Report-Only. Único outro gap real: imagens sem `srcset`.

### Schema & Structured Data (42/100)

Schema tecnicamente bem formado (JSON válido, `@id` consistente entre páginas) mas com uma falha de NAP crítica (telefone divergente) e lacunas estruturais: `sameAs` raso, sem Person schema robusto para a diretora, sem `speakable`, catálogo de serviços incompleto. `FAQPage` e `BreadcrumbList` bem implementados.

### Platform Optimization (56/100)

Google AI Overviews é a plataforma mais bem atendida (68/100) graças ao schema robusto e FAQs diretas. Bing Copilot é a mais fraca (47/100) por falta de verificação no Bing Webmaster Tools e ausência total de ecossistema Microsoft (LinkedIn). ChatGPT (61) se beneficia do `llms.txt` já publicado. Perplexity (57) e Gemini (49) sofrem por falta de validação comunitária e de presença no ecossistema Google (YouTube, GBP canônico), respectivamente.

---

## Quick Wins (implementar esta semana)

1. **Unificar o telefone** entre o schema JSON-LD (`+5581998080553`) e o WhatsApp usado nos CTAs (`wa.me/558193850266`) — escolher o número oficial e aplicar em ambos.
2. **Adicionar nº de CREA** (da empresa e/ou da Yasmin Alves) no rodapé, em `sobre.html` e no schema `Organization`/`Person`.
3. **Promover o CSP de Report-Only para enforced** em `vercel.json` (a política parece estável, sem mudanças recentes reportadas).
4. **Corrigir o `lastmod` do `sitemap.xml`** para refletir as edições reais de 14/12/2026 em `index.html` e `empreiteira-construtora-recife.html`.
5. **Trocar o link curto do Google Maps por uma URL canônica** (Place ID/`g.page`) no `sameAs` do schema.

## Plano de 30 Dias

### Semana 1 — Confiança e consistência de dados (NAP)
- [ ] Unificar telefone entre schema e WhatsApp em todas as páginas
- [ ] Adicionar nº de CREA (PJ e/ou Yasmin Alves) no rodapé, Sobre e schema
- [ ] Promover CSP para enforced
- [ ] Corrigir `lastmod` do sitemap e confirmar o número real de avaliações do Google antes de manter "5" fixo no `AggregateRating`

### Semana 2 — Autoridade de entidade e marca
- [ ] Criar/confirmar perfil da empresa no LinkedIn e adicionar ao `sameAs`
- [ ] Substituir o link curto do Google Maps pela URL canônica do Google Business Profile
- [ ] Criar Person schema dedicado para Yasmin Alves (`@id`, `image`, `sameAs`, `knowsAbout`), referenciado como `founder`
- [ ] Verificar domínio no Bing Webmaster Tools (meta `msvalidate.01`) e submeter sitemap

### Semana 3 — Profundidade de conteúdo e diferenciação
- [ ] Expandir `sobre.html`: ano de fundação, história da empresa, credenciais da Yasmin Alves
- [ ] Diferenciar o copy entre páginas-irmãs (comercial vs. residencial) reduzindo blocos idênticos
- [ ] Elaborar a seção "Seis frentes de negócio" com 1-2 frases concretas por item e incluí-la no `llms.txt`
- [ ] Adicionar `dateModified` visível (meta tag ou JSON-LD `WebPage`) sincronizado com o sitemap

### Semana 4 — Schema e plataformas
- [ ] Completar `hasOfferCatalog`/`makesOffer` cobrindo as 6 frentes de negócio e os serviços avulsos de reforma
- [ ] Adicionar `speakable` ao `FAQPage` das 3 páginas com FAQ
- [ ] Adicionar `geo`/`hasMap` (lat/long) e `VideoObject` para os 3 vídeos institucionais
- [ ] Subir os vídeos existentes para um canal no YouTube da empresa e incorporá-los
- [ ] Implementar IndexNow; completar `llms.txt`/`llms-full.txt` com as 3 páginas faltantes (Sobre, Privacidade, Termos)

---

## Apêndice: Páginas Analisadas

| URL | Título | Issues identificados |
|---|---|---|
| `/` (index.html) | Empreiteira e construtora em Recife... | NAP divergente, sameAs raso, 6 frentes vazias, CSP report-only |
| `/empreiteira-construtora-recife` | Obras comerciais de grande porte | Duplicação de portfólio com home, NAP divergente |
| `/reforma-residencial-boa-viagem` | Reforma residencial em Boa Viagem | Duplicação de serviços avulsos com home |
| `/sobre` | Engenharia própria, do projeto à entrega | Conteúdo raso, sem CREA, sem Person schema |
| `/politica-de-privacidade` | Política de Privacidade | Boa qualidade; falta twitter:card |
| `/termos` | Termos de Uso | Boa qualidade; falta twitter:card |

**Páginas corretamente excluídas do índice:** `404.html` (noindex), `obrigado-obra-comercial.html` e `obrigado-reforma-residencial.html` (noindex, nofollow) — configuração correta, sem ação necessária.

---

*Relatório gerado pela skill GEO (geo-audit) via 5 subagentes especializados: geo-ai-visibility, geo-platform-analysis, geo-technical, geo-content, geo-schema. Scores de Brand Authority devem ser tratados como provisórios até verificação externa real (skill `geo-brand-mentions` com acesso a busca web).*

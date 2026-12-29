# GEO Audit Report: Grupo Alves Engenharia

**Data da auditoria:** 24/12/2026 (atualizado em 29/12/2026 após correções aplicadas, verificação do proprietário e confirmação do nº de CREA)
**URL:** https://grupoalvesengenharia.com.br
**Tipo de negócio:** Local Business (empreiteira/construtora) com elementos de Agency (portfólio, case studies)
**Páginas analisadas:** 6 indexáveis (index, empreiteira-construtora-recife, reforma-residencial-boa-viagem, sobre, politica-de-privacidade, termos) + 2 corretamente não-indexáveis (404, obrigado-*)
**Método:** leitura direta do código-fonte de produção (confirmado idêntico ao deploy ao vivo via curl) + verificação ao vivo de robots.txt, headers HTTP, redirects e status codes + **verificação externa real de marca via busca web e fetch direto (Instagram, Google Maps, registro CNPJ)**, detalhada em `GEO-BRAND-MENTIONS.md`.

---

## Resumo Executivo

**GEO Score Geral: ≈65/100 (Regular — faixa Fair, em alta)**

O site tem uma **fundação técnica excelente** (HTML 100% estático server-rendered, crawlers de IA sem bloqueio, `llms.txt`/`llms-full.txt` já publicados, headers de segurança fortes, CSP agora enforced) e conteúdo com dados primários reais e verificáveis (obras nomeadas com cliente/bairro/ano, CNPJ, 6 reviews reais no Google). Entre 24 e 29/12/2026, o proprietário confirmou e forneceu dados que resolveram praticamente todas as lacunas de consistência e de Expertise/Trust: **telefone unificado** (`+558193850266`, igual ao WhatsApp), **a review "Yasmin Thuanny" não é da sócia-administradora** (conflito de interesse descartado), **LinkedIn e Google Business Profile canônico no schema**, **e-mail oficial corrigido**, **data de fundação e formação da Yasmin Alves (engenheira civil) confirmadas**, e **nº de registro no CREA-PE da Yasmin Alves (1820502236PE) e e-mail direto dela (yasmin@grupoalvesengenharia.com) adicionados** ao `Person` schema (`identifier`/`email`), ao texto visível de `sobre.html` e aos arquivos `llms.txt`/`llms-full.txt`. O que ainda puxa o score para baixo: **autoridade de marca externa ainda baixa** (nenhuma menção em YouTube, Reddit, imprensa ou diretórios setoriais).

### Score Breakdown

| Categoria | Score | Peso | Score Ponderado |
|---|---|---|---|
| AI Citability | 78/100 | 25% | 19.5 |
| Brand Authority | 28/100 | 20% | 5.6 |
| Content E-E-A-T | 63/100 | 20% | 12.6 |
| Technical GEO | 93/100 | 15% | 13.95 |
| Schema & Structured Data | 72/100 | 10% | 7.2 |
| Platform Optimization | 60/100 | 10% | 6.0 |
| **GEO Score Geral** | | | **≈65/100** |

> **Brand Authority atualizado (28/100, antes 15/100).** Desde a verificação de 29/12/2026: LinkedIn da empresa confirmado (`linkedin.com/company/grupoalvesengenharia`) e Google Business Profile confirmado completo e verificado pelo proprietário (5,0★, 6 avaliações reais) — ambos agora no `sameAs` do schema. Segue ausente: YouTube, Reddit, Wikipedia, imprensa e diretórios do setor. Detalhe completo em `GEO-BRAND-MENTIONS.md`.

## Achado Crítico Adicional — RESOLVIDO em 29/12/2026

~~A sócia-administradora da empresa — Yasmin Thuanny Alves da Silva Pessoa — tem o mesmo nome incomum de uma das 5 avaliações do schema.~~ **O proprietário confirmou que não é a mesma pessoa.** Review mantida no schema sem alterações; nenhum conflito de interesse. O Google Business Profile real (visto via screenshot) mostra **6 avaliações, 5,0★** — o `reviewCount` do schema foi corrigido de 5 para 6 em todas as páginas.

---

## Issues Críticos (corrigir imediatamente)

1. ~~Inconsistência de telefone (NAP) entre schema e site.~~ **RESOLVIDO em 29/12/2026** — o proprietário confirmou o número oficial (`+55 81 9385-0266`), igual ao já usado no WhatsApp. O `telephone` do schema e todos os links `tel:`/texto visível (antes `+5581998080553` / "(81) 99808-0553") foram atualizados para `+558193850266` / "(81) 9385-0266" em todas as páginas e nos arquivos `llms.txt`/`llms-full.txt`, agora consistentes com o WhatsApp em todos os pontos de contato do site.
2. ~~AggregateRating com possível conflito de interesse.~~ **RESOLVIDO em 29/12/2026** — o proprietário confirmou que "Yasmin Thuanny" (review) não é a sócia-administradora. `reviewCount` corrigido de 5 para 6 para bater com o Google Business Profile real (5,0★, 6 avaliações).

## Issues de Alta Prioridade (corrigir em 1 semana)

1. ~~Ausência do número de registro no CREA.~~ **RESOLVIDO em 29/12/2026** — proprietário confirmou o CREA-PE de Yasmin Alves (1820502236PE, registro pessoa física). Adicionado como `identifier` (`PropertyValue`, `propertyID: "CREA"`) no `Person` schema (3 páginas + `sobre.html`), no texto visível de "Liderança técnica" em `sobre.html`, e em `llms.txt`/`llms-full.txt`. E-mail direto da Yasmin (`yasmin@grupoalvesengenharia.com`) também adicionado ao schema e aos mesmos arquivos.
2. ~~`sameAs` do schema Organization muito raso.~~ **RESOLVIDO em 29/12/2026** — agora inclui Instagram, LinkedIn (`linkedin.com/company/grupoalvesengenharia`) e a URL canônica do Google Business Profile (`google.com/maps?cid=8554284856604588958`), substituindo o link curto `share.google/...`.
3. **Página "Sobre" ainda relativamente curta.** ~~Sem ano de fundação, sem credenciais da Yasmin Alves~~ — **parcialmente resolvido em 29/12/2026**: data de fundação (22/02/2024) e especialização (engenheira civil) confirmadas pelo proprietário e aplicadas ao texto visível, ao `foundingDate`/`jobTitle` do schema e ao `llms.txt`/`llms-full.txt`. Ainda falta história da empresa mais detalhada e `sameAs`/`image` própria para o Person de Yasmin Alves.
4. ~~`llms.txt`/`llms-full.txt` cobrem só 3 das 6 páginas.~~ **RESOLVIDO** — as 6 páginas já estão cobertas, incluindo LinkedIn e Google Maps canônico nos dados de contato.
5. **Nenhuma verificação no Bing Webmaster Tools / IndexNow.** Sem meta tag `msvalidate.01`, sem arquivo de chave IndexNow — maior gap específico de Bing Copilot (score 47/100, o mais baixo entre as 5 plataformas avaliadas). *(precisa de acesso à conta do proprietário)*
6. ~~Schema de geolocalização e vídeo ausentes.~~ **RESOLVIDO** — `geo`/`hasMap` e `VideoObject` já adicionados na rodada anterior.

## Issues de Média Prioridade (corrigir em 1 mês)

1. ~~Duplicação literal de copy entre páginas-irmãs.~~ **RESOLVIDO em 29/12/2026** — o bloco de serviços avulsos em `reforma-residencial-boa-viagem.html` foi reescrito com enquadramento residencial (varandas, coberturas, condomínio) em vez do texto genérico de `index.html`; as 4 legendas de portfólio em `empreiteira-construtora-recife.html` foram reescritas com mais detalhe técnico/comercial, diferente das legendas curtas da home. As FAQs já eram suficientemente diferenciadas entre as páginas (ângulos distintos), sem necessidade de reescrita.
2. **`sitemap.xml` desatualizado.** `index.html` e `empreiteira-construtora-recife.html` foram editados em 14/12/2026 (commit "Add photos to product cards"), mas o `lastmod` do sitemap ainda mostra 11/11/2026 — sinal de frescor incorreto para crawlers.
3. **Seção "Seis frentes de negócio" (home) é só rótulos vazios.** Cada card tem um `<h3>` + 2-4 palavras genéricas, sem elaboração nem dado concreto — não citável por IA, e nem aparece no `llms.txt`.
4. ~~CSP ainda em modo Report-Only.~~ **RESOLVIDO em 29/12/2026** — promovido para `Content-Security-Policy` (enforced) em `vercel.json`, após conferir que todos os recursos externos do site (GTM, Google Analytics, Google Fonts, o endpoint do formulário em `script.google.com`) já estavam cobertos pela política.
5. **Imagens sem `srcset`/`sizes`/`<picture>`.** Mesmo arquivo servido para mobile e desktop; `stock-reforma-corporativa.jpg` (318KB) e `project-parque-jaqueira.jpg` (204KB) são os piores casos.
6. **Vídeos sem transcrição e sem canal no YouTube.** 3 vídeos (institucional, depoimento, bastidores) hospedados só em MP4 local — invisíveis para extração de texto por IA e sem ganho de indexação de vídeo do Google/YouTube.
7. **Falta `dateModified`/`datePublished` visível no HTML.** Só existe no `sitemap.xml`; Perplexity e ChatGPT ponderam frescor de conteúdo visível na página.
8. **Catálogo de serviços (schema) incompleto.** `hasOfferCatalog`/`makesOffer` não cobre as 6 frentes de negócio da home nem os 4 serviços avulsos de reforma — só as páginas de serviço comercial/residencial têm `Service` schema.
9. ~~E-mail do schema usa domínio `.com`~~ — **RESOLVIDO em 29/12/2026**: confirmado oficial `grupoalvescomercial@gmail.com`, atualizado em todas as páginas e nos arquivos `llms.txt`/`llms-full.txt`.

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

Confirmado via busca web, fetch direto e verificação do proprietário (relatório completo em `GEO-BRAND-MENTIONS.md`): a empresa é legítima (CNPJ ativo desde 22/02/2024, endereço e fundadora reais, Instagram ativo com 1.573 seguidores, LinkedIn e Google Business Profile confirmados), mas **ainda não tem presença de terceiros independente** — nenhuma menção em YouTube, Reddit, Wikipedia, imprensa ou diretórios setoriais do ramo (SINDUSCON-PE, Solutudo, Ohub). Parte da baixa pegada se explica pela empresa ter só 22 meses de existência — mas isso significa que, hoje, nenhuma IA tem fonte independente para corroborar o que o site diz sobre si mesmo.

### Content E-E-A-T (63/100)

Experience: projetos reais nomeados, mas 2 das fotos de serviço são "imagem ilustrativa" (stock), declaradas de forma transparente. Expertise: liderança técnica nomeada (Yasmin Alves, engenheira civil e diretora) **agora com nº de CREA-PE (1820502236PE) visível no texto e no schema** — resolvido em 29/12/2026. Authoritativeness: página Sobre curta, sem história da empresa. Trustworthiness: ponto mais forte — Política de Privacidade e Termos sólidos (LGPD citada corretamente), CNPJ e endereço visíveis, transparência sobre imagens ilustrativas e sobre o processo comercial.

### Technical GEO (93/100)

Ponto mais forte do site. HTML 100% estático server-rendered — qualquer crawler de IA que não executa JS vê 100% do conteúdo. Crawlability impecável (robots.txt sem bloqueios, sitemap bem formado, meta robots corretos, canonicals self-referencing, redirects em hop único). Security headers fortes (HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) com uma exceção: CSP ainda em Report-Only. Único outro gap real: imagens sem `srcset`.

### Schema & Structured Data (72/100)

Schema tecnicamente bem formado (JSON válido, `@id` consistente entre páginas). NAP agora 100% consistente (telefone unificado). `sameAs` da Organization já cobre Instagram, LinkedIn e Google Business Profile canônico. `Person` schema da Yasmin Alves agora robusto: `jobTitle`, `email` e `identifier` (CREA-PE) além de `description`. Segue faltando: `speakable`, `sameAs`/`image` próprios para o Person da Yasmin, catálogo de serviços incompleto em algumas páginas. `FAQPage` e `BreadcrumbList` bem implementados.

### Platform Optimization (56/100)

Google AI Overviews é a plataforma mais bem atendida (68/100) graças ao schema robusto e FAQs diretas. Bing Copilot é a mais fraca (47/100) por falta de verificação no Bing Webmaster Tools e ausência total de ecossistema Microsoft (LinkedIn). ChatGPT (61) se beneficia do `llms.txt` já publicado. Perplexity (57) e Gemini (49) sofrem por falta de validação comunitária e de presença no ecossistema Google (YouTube, GBP canônico), respectivamente.

---

## Quick Wins (ainda pendentes)

1. ~~Unificar o telefone~~ — **concluído**: `+558193850266` em todo lugar.
2. ~~Adicionar nº de CREA (da Yasmin Alves) em `sobre.html` e no schema `Person`~~ — **concluído** (CREA-PE 1820502236PE).
3. ~~Promover o CSP de Report-Only para enforced~~ — **concluído**.
4. ~~Corrigir o `lastmod` do `sitemap.xml`~~ — **concluído**.
5. ~~Trocar o link curto do Google Maps por uma URL canônica~~ — **concluído** (`google.com/maps?cid=8554284856604588958`).

## Plano de 30 Dias

### Semana 1 — Confiança e consistência de dados (NAP)
- [x] Unificar telefone entre schema e WhatsApp em todas as páginas
- [x] Confirmar ano de fundação (22/02/2024) e especialização de Yasmin Alves (engenheira civil) — aplicado ao schema, ao texto visível e ao `llms.txt`
- [x] Adicionar nº de CREA da Yasmin Alves (CREA-PE 1820502236PE) em Sobre e no schema `Person`
- [x] Promover CSP para enforced
- [x] Corrigir `lastmod` do sitemap e confirmar o número real de avaliações do Google (concluído — 6 avaliações, 5,0★)

### Semana 2 — Autoridade de entidade e marca
- [x] Criar/confirmar perfil da empresa no LinkedIn e adicionar ao `sameAs`
- [x] Substituir o link curto do Google Maps pela URL canônica do Google Business Profile
- [x] Criar Person schema dedicado para Yasmin Alves (`@id`), referenciado como `founder` *(ainda falta `image`/`sameAs` próprios)*
- [ ] Verificar domínio no Bing Webmaster Tools (meta `msvalidate.01`) e submeter sitemap

### Semana 3 — Profundidade de conteúdo e diferenciação
- [ ] Expandir `sobre.html`: ano de fundação, história da empresa, credenciais da Yasmin Alves
- [x] Diferenciar o copy entre páginas-irmãs (comercial vs. residencial) reduzindo blocos idênticos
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
| `/sobre` | Engenharia própria, do projeto à entrega | Conteúdo raso, mas já com CREA e Person schema (resolvido 29/12/2026) |
| `/politica-de-privacidade` | Política de Privacidade | Boa qualidade; falta twitter:card |
| `/termos` | Termos de Uso | Boa qualidade; falta twitter:card |

**Páginas corretamente excluídas do índice:** `404.html` (noindex), `obrigado-obra-comercial.html` e `obrigado-reforma-residencial.html` (noindex, nofollow) — configuração correta, sem ação necessária.

---

*Relatório gerado pela skill GEO (geo-audit) via 5 subagentes especializados: geo-ai-visibility, geo-platform-analysis, geo-technical, geo-content, geo-schema. Scores de Brand Authority devem ser tratados como provisórios até verificação externa real (skill `geo-brand-mentions` com acesso a busca web).*

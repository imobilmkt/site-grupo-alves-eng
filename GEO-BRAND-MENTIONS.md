# Brand Authority Report: Grupo Alves Engenharia

**Data da análise:** 24/12/2026
**Marca:** Grupo Alves Engenharia (nome fantasia oficial: "GRUPO ALVES")
**Domínio:** grupoalvesengenharia.com.br
**Indústria:** Construção civil / empreiteira local (Recife, PE, Brasil)
**Método:** busca web real (WebSearch, cobertura enviesada para índice em inglês/EUA — confirmar depois também no Google.com.br diretamente) + verificação direta via fetch de Instagram, Google Maps e registro CNPJ.

---

## Brand Authority Score: 5/100 (Minimal) — pela fórmula padrão da skill

> **Atenção — leia antes de usar este número com o cliente.** A fórmula padrão desta skill foi calibrada para marcas de consumo/SaaS onde YouTube e Reddit pesam 50% do score. Para uma microempresa local de construção civil com **22 meses de existência** (CNPJ aberto em 22/02/2024), é estruturalmente impossível ter presença relevante em YouTube/Reddit/Wikipedia — isso não é uma falha de GEO, é o esperado para o porte e a idade da empresa. A seção "Leitura Ajustada" abaixo dá uma interpretação mais justa.

### Platform Breakdown (fórmula padrão)

| Platform | Score | Peso | Ponderado | Status |
|---|---|---|---|---|
| YouTube | 0/100 | 25% | 0 | Ausente — nenhum canal, nenhuma menção de terceiros encontrada |
| Reddit | 0/100 | 25% | 0 | Ausente — nenhuma menção encontrada |
| Wikipedia/Wikidata | 0/100 | 20% | 0 | Ausente (esperado para o porte/idade da empresa) |
| LinkedIn | 0/100 | 15% | 0 | Ausente — nenhuma página de empresa encontrada |
| Outras plataformas | 15/100 | 15% | 2.25 | Instagram real confirmado, mas inativo há ~8 meses; sem imprensa, sem diretórios relevantes |
| **Total** | | | **≈5/100** | **Minimal** |

---

## Achado Crítico (não estava no audit técnico anterior)

**A sócia-administradora da empresa (Yasmin Thuanny Alves da Silva Pessoa, conforme CNPJ) tem o mesmo primeiro+segundo nome ("Yasmin Thuanny") de uma das 5 avaliações reais usadas no schema `Review`/`AggregateRating` do site.** Isso não foi verificado como 100% a mesma pessoa (não há acesso direto ao Google Business Profile real para confirmar o autor da review), mas a coincidência de nome incomum é forte o suficiente para exigir verificação manual urgente antes de manter essa review publicada. Se for confirmado que a própria sócia avaliou a própria empresa, isso é:
- uma violação das diretrizes do Google sobre conflito de interesse em avaliações (mesmo sendo "real" no sentido de ter sido escrita por uma pessoa de verdade, não é uma avaliação de cliente independente);
- um risco reputacional caso um cliente ou a própria Google identifique isso depois;
- o tipo de coisa que, se uma IA (ChatGPT, Perplexity) cruzar os dados do CNPJ público com o conteúdo do site, pode citar negativamente.

**Ação recomendada:** confirmar diretamente no Google Business Profile da empresa se a review de "Yasmin Thuanny" é da sócia-administradora. Se for, remover essa review do schema e do site imediatamente.

---

## Platform Detail

### YouTube (0/100)

**Canal oficial:** Não encontrado.
**Menções de terceiros:** Nenhuma encontrada em buscas por `"Grupo Alves Engenharia" site:youtube.com`.
**Achado:** Os 3 vídeos institucionais do site (institucional, depoimento, bastidores) estão hospedados só em MP4 local — nenhum deles está no YouTube, então não geram nenhum sinal nesta plataforma, independentemente de existirem no site.

### Reddit (0/100)

**Menções:** Nenhuma encontrada. Esperado — construtoras locais pequenas no Brasil raramente são discutidas no Reddit (plataforma com baixa penetração de discussão sobre serviços locais B2B/B2C neste nicho no Brasil).

### Wikipedia / Wikidata (0/100)

**Artigo da empresa:** Não existe (esperado — notabilidade exigida pela Wikipedia é muito acima do porte atual da empresa).
**Artigo da fundadora:** Não existe.
**Wikidata:** Não verificado via API própria nesta rodada, mas a probabilidade de existir é essencialmente zero dado o porte e a idade da empresa.

### LinkedIn (0/100)

**Página da empresa:** Não encontrada em busca `site:linkedin.com`.
**Achado:** Confirma o gap já apontado no audit técnico/schema anterior — nenhum perfil de LinkedIn vinculado à empresa ou à sócia-administradora foi localizado.

### Outras Plataformas (15/100)

| Plataforma | Presença | Notas |
|---|---|---|
| Instagram | **Confirmado via fetch direto** | `instagram.com/grupoalvesengenharia` existe de fato, 1.573 seguidores, categoria "Construções & reformas comerciais", site vinculado corretamente. **Mas sem post próprio há ~8 meses** (último post 29/04/2026, hoje é 24/12/2026) — conta parece abandonada ou substituída por outras contas da marca (`@grupoalvesp`, `@yasmingrupoalves`, `@grupoalvesimoveis`, que têm posts recentes em dez/2026). |
| Google Business Profile | **Inconclusivo** | O link `share.google/...` usado no `sameAs` do site redireciona para `google.com/share.google?q=...`, que não pôde ser resolvido até a página final do perfil nesta verificação — não dá para confirmar se é um perfil completo (categoria, fotos, avaliações visíveis publicamente) ou só um pin de endereço. |
| CNPJ / Registro oficial | **Confirmado e ativo** | CNPJ 54.020.041/0001-79, razão social "ALVES PESSOA ENGENHARIA E SERVIÇOS LTDA", nome fantasia "GRUPO ALVES", situação **ATIVA**, aberta em **22/02/2024**, capital social R$ 400.000, endereço bate exatamente com o do site (Rua Padre Carapuceiro, 752, Sala 1308, Boa Viagem, Recife/PE). Sócia-administradora: Yasmin Thuanny Alves da Silva Pessoa — confirma que "Yasmin Alves", citada no site como fundadora/engenheira, é uma pessoa real e é de fato a responsável legal pela empresa. |
| Imprensa / Notícias | Ausente | Nenhuma cobertura de imprensa encontrada, mesmo buscando pelos nomes de clientes citados no site (CAOA Changan, Fênix Supermercados) junto com "Grupo Alves Engenharia" — não apareceu nenhuma conexão pública entre a empreiteira e essas obras fora do próprio site. |
| Diretórios setoriais (Solutudo, Ohub, GetNinjas) | Ausente | A empresa não aparece nesses diretórios de engenharia/construção que listam concorrentes diretos em Recife. |
| Busca geral pelo domínio | **Quase invisível** | A busca pelo próprio domínio `grupoalvesengenharia.com.br` não retornou nenhuma página do site — nem a home, nem páginas internas — apenas empresas homônimas não relacionadas. Isso é coerente com (a) empresa muito nova, (b) poucos backlinks, e possivelmente (c) cobertura do índice de busca usado, enviesado para EUA/inglês. |

---

## Leitura Ajustada (porte e idade reais da empresa)

A fórmula padrão (YouTube 25% + Reddit 25% + Wikipedia 20% + LinkedIn 15% + outros 15%) penaliza pesadamente qualquer negócio sem pegada em plataformas de consumo de massa — o que é o caso esperado de **qualquer** construtora local brasileira com 22 meses de vida. Olhando só para os sinais que realmente importam para uma empresa deste porte e segmento:

| Sinal relevante para negócio local | Status |
|---|---|
| CNPJ ativo e verificável | ✅ Confirmado |
| Endereço físico real e consistente (site = CNPJ) | ✅ Confirmado |
| Fundadora real e identificável | ✅ Confirmado |
| Instagram real com seguidores reais | ✅ Confirmado, mas inativo |
| Google Business Profile completo e canônico | ⚠️ Inconclusivo — precisa verificação manual direta no Maps |
| LinkedIn da empresa | ❌ Ausente |
| Cobertura de imprensa/diretórios do setor | ❌ Ausente |
| Avaliações de terceiros sem conflito de interesse | ⚠️ Em dúvida — ver Achado Crítico acima |

**Conclusão:** a empresa é legítima e verificável, mas **não tem nenhuma presença de terceiros fora do próprio site e de um Instagram dormente** — isso significa que, hoje, se um usuário perguntar a um ChatGPT/Perplexity/Gemini "quem é a Grupo Alves Engenharia em Recife, é confiável?", a IA não tem nenhuma fonte independente para confirmar ou desmentir nada: a única fonte é o próprio site. Isso é um risco de citabilidade zero por falta de corroboração externa, não por conteúdo ruim.

---

## Recommendations

### Immediate Actions (Semana 1-2)

1. **Verificar e, se necessário, remover a review "Yasmin Thuanny" do schema** — confirmar com o Google Business Profile se é a sócia-administradora antes de manter essa avaliação publicada.
2. **Reativar o Instagram oficial** (`@grupoalvesengenharia`) ou consolidar a comunicação em uma única conta ativa — hoje a marca está fragmentada em pelo menos 4 contas (`@grupoalvesengenharia`, `@grupoalvesp`, `@yasmingrupoalves`, `@grupoalvesimoveis`), o que dilui sinal de entidade em vez de reforçá-lo.
3. **Confirmar e publicar a URL canônica do Google Business Profile** (Place ID ou `g.page/...`) em vez do link curto de compartilhamento, que não resolve de forma confiável para crawlers.

### Short-Term Strategy (Mês 1-3)

1. **Criar página da empresa no LinkedIn** com NAP consistente, posts regulares sobre obras entregues — maior alavanca de custo-benefício para B2B (concessionárias, redes de varejo são o público-alvo comercial do site).
2. **Buscar 1-2 menções de imprensa local** (Folha de Pernambuco, Diário de Pernambuco, portais de negócios de Recife) sobre obras entregues (ex. a expansão da CAOA Changan em Recife já teve cobertura de imprensa — buscar uma menção cruzada da Grupo Alves nesse contexto, se tiver participado).
3. **Cadastrar a empresa em diretórios setoriais** (SINDUSCON-PE, CREA-PE, GetNinjas, Solutudo) — hoje ausente de todos os que concorrentes diretos aparecem.

### Long-Term Authority Building (Mês 3-12)

1. Consistência de postagem no Instagram/LinkedIn por pelo menos 6 meses seguidos, documentando obras reais (reforça tanto brand authority quanto E-E-A-T, já apontado como fraco no audit de conteúdo).
2. Buscar 1-2 depoimentos em vídeo de clientes reais (CAOA Changan, Fênix Supermercados) publicados no YouTube, não só em MP4 local — maior plataforma de correlação com citação por IA segundo a literatura usada nesta skill.
3. Considerar parceria de conteúdo com SINDUSCON-PE ou veículos de construção civil regionais para gerar menções de terceiros verificáveis.

---

## Key Takeaway

A marca é **legítima e verificável por registro oficial (CNPJ ativo, endereço real, fundadora real)**, mas tem **presença de terceiros praticamente nula** fora do próprio site — nenhum LinkedIn, YouTube, Reddit, Wikipedia, imprensa ou diretório setorial a menciona, e o único canal social confirmado (Instagram) está inativo há ~8 meses. A ação de maior impacto imediato não é "aumentar" a presença de marca — é resolver o possível conflito de interesse na review "Yasmin Thuanny" antes que isso vire um problema de confiança maior.

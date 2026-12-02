# BALANS — REMNANTS OF LIGHT
## Game Design Document (GDD)

**Versão:** 1.0  
**Documento:** Game Design Document  
**Projeto:** Balans  
**Subtítulo:** Remnants of Light  
**Status:** Protótipo jogável em desenvolvimento

---

# 1. VISÃO GERAL DO PROJETO

## 1.1. Conceito

Balans — Remnants of Light é um jogo de ação, aventura, exploração e fantasia sombria ambientado em um arquipélago de ilhas místicas.

O jogador explora diferentes regiões, enfrenta criaturas corrompidas pelas Sombras, descobre estruturas antigas, interage com personagens e utiliza os recursos encontrados para fortalecer seu personagem.

O universo apresenta uma atmosfera celestial e misteriosa, combinando elementos de fantasia, ruínas ancestrais, magia, natureza e forças sobrenaturais.

A experiência é construída em torno de três pilares:

- **Exploração:** descobrir ilhas, ambientes, estruturas e segredos.
- **Combate:** enfrentar criaturas, dominar habilidades e derrotar entidades poderosas.
- **Evolução:** adquirir recursos, melhorar atributos e desenvolver o personagem.

## 1.2. Identidade do jogo

| Categoria | Definição |
|---|---|
| Nome | Balans |
| Subtítulo | Remnants of Light |
| Gênero | Action Adventure / Fantasy |
| Ambientação | Fantasia sombria e celestial |
| Perspectiva | Terceira pessoa |
| Estilo visual | 3D estilizado, atmosférico e cinematográfico |
| Estrutura | Arquipélago com múltiplas ilhas |
| Plataforma-alvo | A definir |
| Modo de jogo | Single-player como proposta inicial |

## 1.3. Proposta de experiência

O jogador deve sentir que está explorando um mundo antigo, misterioso e parcialmente esquecido.

Cada ilha deve transmitir uma identidade própria, com paisagens, criaturas, construções, personagens e desafios particulares.

A exploração deve recompensar a curiosidade, enquanto o combate oferece desafios e oportunidades de evolução.

---

# 2. UNIVERSO E NARRATIVA

## 2.1. O mundo de Balans

O universo de Balans é organizado em um arquipélago de ilhas com características ambientais e energéticas distintas.

A capital de Balans representa o centro do arquipélago e um importante ponto de união entre diferentes povos.

Segundo a apresentação narrativa do Atlas, as diferentes raças se uniram para resistir às Sombras de Tywyll. A capital é descrita como um refúgio de pedra antiga, sustentado por alianças frágeis.

## 2.2. As Sombras de Tywyll

As Sombras representam uma força hostil que ameaça o equilíbrio do arquipélago.

São associadas à corrupção e à presença de criaturas sobrenaturais que atacam as regiões exploradas pelo jogador.

O projeto apresenta uma entidade de maior importância chamada:

**Soberano Sombrio**

O Soberano Sombrio funciona como chefe de combate no protótipo atual.

Sua presença é representada por uma interface própria de vida, efeitos de combate e uma apresentação visual especial.

## 2.3. Estrutura narrativa proposta

A narrativa pode ser organizada em três níveis:

- **Narrativa principal:** descobrir a origem das Sombras e compreender o estado do arquipélago.
- **Narrativa regional:** conhecer a história, os habitantes e os conflitos de cada ilha.
- **Narrativa ambiental:** descobrir acontecimentos através de ruínas, monolitos, objetos e estruturas antigas.

A história completa, os protagonistas, as motivações e o desfecho ainda precisam ser definidos.

---

# 3. MUNDO E EXPLORAÇÃO

## 3.1. Estrutura do arquipélago

O jogo utiliza um Atlas Celestial 3D como sistema de seleção e navegação entre ilhas.

O jogador visualiza o arquipélago, seleciona uma região e confirma a viagem através de um portal estelar.

A transição utiliza uma apresentação cinematográfica que representa a travessia pelas correntes astrais.

## 3.2. Ilhas identificadas no projeto

### BALANS
**Capital — Centro do arquipélago**

- Região central e principal referência do mundo.
- Ambiente de estabilidade relativa.
- Local de união entre diferentes raças.
- Refúgio contra as Sombras de Tywyll.
- Indicadores apresentados no Atlas: 82% de Luz e 12% de Corrupção.

### ODINA
**Floresta mística — Bosques e águas**

- Identidade visual baseada em ambientes naturais.
- Vegetação e paisagens florestais.
- Presença de águas e tonalidades frias.
- Atmosfera mística e sobrenatural.

### OMINIA
**Terras desoladas — Ruínas antigas**

- Ambiente árido e desolado.
- Presença de ruínas ancestrais.
- Paleta visual mais quente.
- Identidade ambiental diferente de Balans e Odina.

As três regiões possuem configurações ambientais próprias no código do jogo.

A quantidade definitiva de ilhas, suas histórias, seus habitantes e seus objetivos ainda precisa ser estabelecida.

## 3.3. Sistemas de exploração

O protótipo apresenta:

- Movimentação livre em ambientes 3D.
- Terreno procedural.
- Vegetação, pedras e elementos naturais.
- Objetos interativos.
- Baús.
- Fogueiras.
- Monolitos.
- Mercador.
- Minimap.
- Bússola e indicadores de orientação.

## 3.4. Pontos de interesse

**Baús:** oferecem recompensas aleatórias, incluindo cura, frascos e coroas.

**Fogueiras:** funcionam como pontos de descanso e recuperação.

**Monolitos:** representam estruturas especiais que concedem melhorias permanentes durante a partida atual.

**Mercadores:** permitem adquirir itens e melhorias, além de disponibilizar missões.

---

# 4. PERSONAGEM DO JOGADOR

## 4.1. Características gerais

O jogador controla um personagem humanoide em terceira pessoa, equipado com um machado.

O personagem possui animações de movimentação, combate e utilização da arma.

## 4.2. Atributos

O HUD apresenta três indicadores principais:

| Atributo | Função |
|---|---|
| Vida | Representa a resistência do personagem |
| Fôlego | Recurso consumido por ações físicas e combate |
| Luz | Indicador energético apresentado na interface |

O protótipo inicia o personagem com 100 pontos de vida e 100 pontos de fôlego.

A função definitiva do atributo Luz ainda precisa ser especificada.

## 4.3. Movimentação

O personagem pode:

- Caminhar.
- Correr.
- Desviar rapidamente de ataques.
- Girar e orientar o personagem.
- Travar a mira em inimigos.

O sistema de movimentação utiliza WASD no computador e joystick virtual em dispositivos com tela sensível ao toque.

## 4.4. Equipamento

O machado é a arma principal identificada no protótipo.

Seu funcionamento inclui animações de ataque e sequências de golpes.

A expansão do arsenal poderá incluir:

- Espadas.
- Lanças.
- Machados alternativos.
- Armas mágicas.
- Equipamentos especiais.

Essas categorias representam possibilidades de expansão, não funcionalidades já confirmadas.

---

# 5. SISTEMA DE COMBATE

## 5.1. Visão geral

O combate é baseado em ação em tempo real, com movimentação livre, ataques físicos, esquiva e gerenciamento de recursos.

O jogador precisa combinar posicionamento, tempo de ataque e administração do fôlego.

## 5.2. Mecânicas implementadas

- Ataque corpo a corpo.
- Sequências de golpes (combos).
- Esquiva com consumo de fôlego.
- Travamento de alvo.
- Detecção de alcance dos ataques.
- Animações de impacto.
- Efeitos visuais de combate.
- Sistema de inimigos.
- Chefe com barra de vida própria.

## 5.3. Inimigos

O protótipo apresenta criaturas hostis chamadas de sombras, representadas por entidades humanoides ou formas sobrenaturais.

Os inimigos possuem estados de comportamento e movimentação, além de capacidade de perseguir e atacar o jogador.

A variedade definitiva de criaturas e suas classes ainda precisa ser documentada.

## 5.4. Chefe: Soberano Sombrio

O chefe possui:

- Identificação visual própria.
- Barra de vida independente.
- Resistência superior à dos inimigos comuns.
- Comportamentos especiais.
- Efeitos de apresentação e combate.

A estrutura de combate do chefe já está presente no protótipo, mas sua narrativa, fases e recompensas definitivas precisam ser desenvolvidas.

---

# 6. PROGRESSÃO E EVOLUÇÃO

## 6.1. Progressão durante a partida

O protótipo apresenta um sistema de pontuação e níveis.

O personagem inicia no nível 1 e possui indicadores de pontuação e recursos.

A evolução também acontece por meio de melhorias obtidas em monolitos e no mercador.

## 6.2. Sistema de melhorias

Os monolitos podem conceder três tipos de melhorias:

| Melhoria | Efeito |
|---|---|
| Vigor | +20 de vida máxima |
| Fúria | +25% de dano |
| Fôlego | +30% de regeneração de stamina |

Essas melhorias são obtidas por interação com os monolitos.

## 6.3. Recursos

O recurso monetário identificado no jogo é a Coroa.

As coroas podem ser obtidas através de baús e missões, sendo utilizadas para comprar melhorias.

## 6.4. Sistema de evolução futura

Como expansão, recomenda-se estruturar uma progressão de longo prazo contendo:

- Árvore de habilidades.
- Melhorias de atributos.
- Desbloqueio de habilidades especiais.
- Equipamentos com características próprias.
- Evolução de armas.
- Recompensas por exploração.
- Progressão persistente entre sessões.

Esses sistemas ainda não estão completamente implementados.

---

# 7. MISSÕES E INTERAÇÕES

## 7.1. Sistema de missões

O mercador oferece missões aleatórias ao jogador.

O protótipo possui cinco categorias de objetivos:

| Missão | Objetivo |
|---|---|
| Coletar chamas azuis | Coletar uma quantidade de espíritos luminosos |
| Derrotar sombras | Eliminar inimigos |
| Abrir baús | Encontrar recompensas |
| Acender fogueiras | Interagir com pontos de descanso |
| Tocar monolitos | Descobrir estruturas especiais |

As missões possuem objetivos quantitativos e recompensas em coroas.

Ao concluir uma missão, o jogador retorna ao mercador para receber a recompensa.

## 7.2. Interações ambientais

O sistema de interação permite identificar objetos próximos e apresentar uma ação contextual.

Exemplos:

- Abrir baú.
- Acender fogueira.
- Descansar.
- Tocar monolito.
- Conversar com mercador.
- Entregar missão.

## 7.3. NPCs

O mercador é o NPC funcional identificado no protótipo.

Outros personagens, suas funções, diálogos, histórias e sistemas de relacionamento ainda precisam ser definidos.

---

# 8. ECONOMIA E LOJA

## 8.1. Moeda

A economia utiliza Coroas.

As coroas são utilizadas para comprar consumíveis e melhorias.

## 8.2. Itens disponíveis no mercador

| Item | Efeito |
|---|---|
| Frasco de Cura | Adiciona um frasco |
| Poção de Cura | Recupera toda a vida |
| Elixir de Vigor | Aumenta a vida máxima em 20 |
| Lâmina Afiada | Aumenta o dano em 20% |
| Essência de Fôlego | Aumenta a regeneração de fôlego em 25% |

Os preços de algumas melhorias aumentam conforme as compras são realizadas.

## 8.3. Economia futura

Possibilidades de expansão:

- Venda de equipamentos.
- Comércio de materiais.
- Criação e aprimoramento de armas.
- Itens raros.
- Recompensas regionais.
- Mercadores especializados.
- Recursos exclusivos de cada ilha.

---

# 9. DIREÇÃO DE ARTE

## 9.1. Identidade visual

Balans possui uma identidade visual celestial, mística e sombria.

A linguagem gráfica utiliza elementos associados a:

- Astronomia.
- Simbologia celestial.
- Runas.
- Estruturas antigas.
- Energia mágica.
- Luz e escuridão.
- Ruínas e monumentos.

## 9.2. Paleta visual

A interface principal utiliza tons escuros e frios.

| Cor | Aplicação |
|---|---|
| Azul profundo | Fundos e ambientes |
| Azul celestial | Energia e iluminação |
| Branco gelo | Textos e destaques |
| Roxo | Elementos mágicos |
| Dourado | Elementos especiais e recompensas |
| Cinza mineral | Pedras, estruturas e elementos neutros |

## 9.3. Ambientação

O jogo deve privilegiar:

- Iluminação atmosférica.
- Névoa volumétrica.
- Partículas.
- Reflexos.
- Efeitos de energia.
- Contraste entre ambientes iluminados e regiões corrompidas.
- Cenários com profundidade visual.

## 9.4. Modelagem

O projeto utiliza modelos 3D, terrenos procedurais, vegetação, pedras e objetos ambientais.

A direção de arte deve manter coerência entre personagens, criaturas, arquitetura e cenários.

---

# 10. INTERFACE E EXPERIÊNCIA DO USUÁRIO

## 10.1. Menu principal

O menu apresenta:

- Principal.
- Atlas.
- Inventário.
- Habilidades.
- Continuar.
- Opções.
- Sair.

Algumas dessas opções ainda são espaços reservados para funcionalidades futuras.

## 10.2. Atlas Celestial

O Atlas é o sistema central de navegação do mundo.

Permite:

- Visualizar o arquipélago em 3D.
- Girar o mapa.
- Selecionar regiões.
- Visualizar informações das ilhas.
- Consultar indicadores de Luz e Corrupção.
- Confirmar viagens.
- Iniciar a travessia para uma ilha.

## 10.3. HUD durante o gameplay

O HUD apresenta:

- Barra de vida.
- Barra de fôlego.
- Indicador de Luz.
- Nível.
- Pontuação.
- Coroas.
- Frascos de cura.
- Minimap.
- Indicadores de interação.
- Missão ativa.
- Barra de vida do chefe.
- Atalhos de habilidades e ações.

## 10.4. Diretrizes de interface

A interface deve manter a identidade celestial do projeto, utilizando elementos geométricos, bordas ornamentais, tipografia serifada e iluminação sutil.

A leitura das informações de combate deve permanecer clara, sem competir visualmente com o ambiente.

---

# 11. ÁUDIO E TRILHA SONORA

O protótipo possui efeitos sonoros sintetizados e música de fundo.

A identidade sonora deve reforçar a atmosfera misteriosa do universo.

## Direção sonora proposta

**Ambiente:**
- Ventos.
- Ecos.
- Ruídos naturais.
- Sons de energia.
- Sons de ambientes subterrâneos.

**Combate:**
- Impactos de armas.
- Golpes.
- Sons de criaturas.
- Efeitos mágicos.
- Sons de esquiva.

**Interface:**
- Confirmação.
- Seleção.
- Transições.
- Ativação de portais.

**Música:**
- Ambientes orquestrais.
- Texturas atmosféricas.
- Corais etéreos.
- Temas específicos para cada ilha e chefe.

---

# 12. ARQUITETURA TÉCNICA DO PROTÓTIPO

O projeto atual está desenvolvido em HTML, CSS e JavaScript, utilizando Three.js para renderização 3D.

## Estrutura identificada

| Sistema | Tecnologia / Implementação |
|---|---|
| Interface | HTML e CSS |
| Lógica | JavaScript |
| Renderização 3D | Three.js |
| Terreno | Geração procedural |
| Ambiente | Vegetação, rochas e texturas |
| Personagem | Modelo 3D com animação |
| Combate | Sistema próprio em JavaScript |
| Atlas | Cena 3D incorporada em iframe |
| Gameplay | Cena independente incorporada em iframe |
| Áudio | Web Audio API e reprodução de música |
| Preferências | LocalStorage |

O menu, o Atlas e a fase de gameplay são organizados como módulos independentes, conectados através de comunicação entre janelas.

Essa arquitetura facilita a separação das experiências, mas a integração de sistemas persistentes entre as fases ainda precisa ser planejada.

---

# 13. FUNCIONALIDADES: ESTADO DO PROJETO

## Sistemas já identificados no protótipo

- Menu principal com identidade visual.
- Introdução cinematográfica.
- Atlas Celestial 3D.
- Seleção e viagem entre ilhas.
- Três configurações regionais: Balans, Odina e Ominia.
- Ambiente 3D procedural.
- Personagem jogável.
- Movimentação e corrida.
- Esquiva.
- Combate com combos.
- Travamento de alvo.
- Inimigos.
- Chefe Soberano Sombrio.
- Baús.
- Fogueiras.
- Monolitos.
- Mercador.
- Missões aleatórias.
- Economia com Coroas.
- Itens consumíveis.
- Sistema de vida e fôlego.
- Minimap.
- Pausa e opções de áudio.

## Sistemas que precisam ser desenvolvidos ou consolidados

- Inventário funcional.
- Sistema definitivo de habilidades.
- Salvamento e carregamento de progresso.
- Progressão persistente entre ilhas.
- História principal completa.
- Diálogos e narrativas de NPCs.
- Missões narrativas.
- Variedade de armas e equipamentos.
- Árvore de habilidades.
- Sistema completo de recompensas.
- Conteúdo e objetivos próprios para cada ilha.
- Progressão e estrutura narrativa dos chefes.
- Definição da função definitiva do atributo Luz.

---

# 14. ROADMAP DE DESENVOLVIMENTO

## Fase 1 — Consolidação do protótipo

Objetivo: transformar os sistemas existentes em uma experiência integrada.

- Refinar movimentação e combate.
- Balancear inimigos.
- Melhorar as interações.
- Consolidar o mercador.
- Melhorar o comportamento do chefe.
- Corrigir problemas de desempenho.

## Fase 2 — Sistemas de progressão

Objetivo: dar continuidade à evolução do personagem.

- Implementar inventário.
- Criar árvore de habilidades.
- Implementar equipamentos.
- Criar progressão persistente.
- Integrar recompensas e moedas.
- Desenvolver salvamento de progresso.

## Fase 3 — Expansão do mundo

Objetivo: transformar o arquipélago em um mundo explorável com identidade regional.

- Desenvolver Balans.
- Desenvolver Odina.
- Desenvolver Ominia.
- Criar novas ilhas.
- Criar NPCs exclusivos.
- Desenvolver eventos regionais.
- Criar estruturas e segredos.

## Fase 4 — Narrativa e conteúdo

Objetivo: construir a jornada principal.

- Definir protagonista.
- Desenvolver a história das Sombras de Tywyll.
- Criar personagens importantes.
- Desenvolver missões principais.
- Criar histórias secundárias.
- Desenvolver chefes regionais.
- Criar narrativa ambiental.

## Fase 5 — Polimento

Objetivo: alcançar qualidade de apresentação e experiência.

- Refinar animações.
- Melhorar efeitos visuais.
- Aprimorar iluminação.
- Desenvolver trilha sonora.
- Otimizar desempenho.
- Testar interface e controles.
- Realizar testes de balanceamento.

---

# 15. DIRETRIZES DE DESIGN

Balans deve manter uma experiência centrada na exploração e na descoberta.

Os sistemas devem estar conectados: explorar permite encontrar recursos, recursos permitem evoluir, evoluir permite enfrentar desafios maiores e esses desafios revelam novas partes do universo.

Cada ilha deve ser memorável e possuir identidade própria.

O combate deve ser responsivo, legível e recompensador.

A interface deve complementar a ambientação, e não competir com ela.

A narrativa deve ser construída gradualmente, permitindo que o jogador descubra o universo através de personagens, estruturas, missões e acontecimentos.

---

# 16. RESUMO EXECUTIVO

**Balans — Remnants of Light** é um projeto de fantasia e aventura em terceira pessoa, estruturado em torno de um arquipélago de ilhas místicas.

Seu diferencial está na combinação de exploração ambiental, combate de ação, progressão de personagem e identidade visual celestial.

O protótipo já possui uma base técnica e visual significativa, com Atlas 3D, regiões configuradas, gameplay, inimigos, chefe, mercador e sistemas de interação.

O próximo grande objetivo de desenvolvimento é conectar essas funcionalidades em uma experiência de jogo persistente, com narrativa principal, progressão entre ilhas, inventário e habilidades.

**Visão de longo prazo:** construir um universo explorável no qual cada ilha represente uma nova descoberta, cada criatura revele parte da ameaça e cada jornada aproxime o jogador dos mistérios de Balans.

---

**Documento de referência:** Balans_jogo_completo.html  
**Versão do GDD:** 1.0 — Documento inicial baseado no protótipo existente.

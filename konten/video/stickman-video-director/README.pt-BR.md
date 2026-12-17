[🇺🇸 EN](README.en.md) · [🇨🇳 简中](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇰🇷 한국어](README.ko.md) · [🇫🇷 FR](README.fr.md) · [**🇧🇷 PT-BR**](README.pt-BR.md) · [🇹🇷 TR](README.tr.md) · [🇮🇩 ID](README.id.md)

# 🎬 Stickman Video Director

Transforme qualquer tema, artigo ou roteiro em vídeos animados de bonecos de palito para canais do YouTube sem aparecer na câmera: visuais, narração, legendas e efeitos sonoros organizados automaticamente em um vídeo pronto para publicar. Gratuito e de código aberto sob a licença MIT — você só paga pelas APIs de terceiros que escolher conectar (ex.: Google Gemini, Claude, ElevenLabs). Feito para canais de divulgação científica, psicologia sombria, fábulas tecnológicas, histórias virais e narrativas.

**11 estilos visuais** — A1–A6 para o Director Mode, B1–B5 para o Autopilot Mode, A7 em breve. A galeria completa com prévias em GIF/MP4 está nos arquivos de detalhe ao final; a skill operacional em si é `skills/directing-stickman-videos/SKILL.md` neste repositório.

Upstream: https://github.com/kaomei/stickman-video-director

<a id="creation-modes"></a>

## 🎬 Dois modos de criar vídeos

**Quer controlar cada plano? Escolha A · Director Mode. Quer um vídeo pronto sem montar as cenas por conta própria? Escolha B · Autopilot Mode.** Um projeto, dois fluxos de trabalho.

|  | A · Director | B · Autopilot |
|:---|:---|:---|
| Proposta | Você controla a produção, a IA cuida da direção: storyboard e prompts, e você gera os clipes e edita. | Passe um tema ou pedido e receba o vídeo pronto: ilustrações, narração, legendas, microanimações e montagem automática. |
| Duração | Pensado primeiro para vídeos curtos, de 30 segundos a 3 minutos; vídeos maiores são feitos por trechos. | Pensado primeiro para vídeos longos narrados, de 10 minutos ou mais; também faz vídeos curtos e histórias em episódios. |
| Ferramentas | Planeje com um assistente de IA compatível com Skills; gere os clipes no Google Flow, Runway, Luma, Kling etc.; monte no CapCut ou Premiere. | Agentes como Codex, Claude Code ou Cursor, com acesso a arquivos e terminal, conectando a geração de materiais à montagem local. |
| Visual | Animação gerada por trecho: ações, direção de câmera e interação entre personagens. | Cenas ilustradas + animações locais: expressões, reações e movimentos de objetos acompanham a narração, com cortes, aproximações e movimentos de câmera. Apenas mover a câmera ou fazer o texto aparecer não conta como animação da cena. |
| Entrega | Proposta de direção, storyboard, prompts de vídeo por trecho e design de som. | Arquivo de vídeo completo, com narração, legendas e microanimações. |

Os dois fluxos podem começar com um tema inicial, um link da web ou um roteiro completo. Proporção de tela (9:16, 16:9, 1:1), idioma da narração e voz são livres; as durações acima são recomendações, não limites rígidos. O Director Mode funciona em janelas comuns de conversa com IA; o Autopilot Mode exige um agente de programação com acesso a arquivos e terminal.

Para chegar o mais perto possível dos exemplos, o autor recomenda o **Codex** — os exemplos do projeto foram criados e testados nele. A skill também instala no Claude Code, Cursor, Antigravity ou outros agentes, mas diferenças de modelo, configuração de ferramentas e execução podem alterar o resultado.

<a id="quick-start"></a>

## 🧭 Como começar

Envie o seguinte ao seu assistente de IA:

```text
Instale esta Skill para mim:
https://github.com/kaomei/stickman-video-director

Depois de instalar, leia imediatamente o SKILL.md instalado.
Explique de forma simples o que cada modo entrega,
quais ferramentas preciso usar e como funciona a produção.
Dê exemplos de pedidos que eu possa adaptar.
Com base no que quero criar, diga o que falta configurar
e qual é o próximo passo.
```

<a id="director-start"></a>

### A · Director: prompts de vídeo cena por cena

```text
Use o modo Director / modo A para transformar o tema,
texto ou pedido abaixo em um vídeo com bonecos de palito:
[Escreva o tema, cole o texto ou descreva o que precisa]

Quero formato horizontal 16:9, estilo A3 “Cavernas pré-históricas”.
Vamos começar com 30 segundos.
Apresente a proposta de direção primeiro.
Depois da minha aprovação, entregue os prompts de vídeo por trecho.
```

Fluxo: tema e pedido → roteiro → confirmação opcional das três vistas do personagem → prompts detalhados de cada cena → geração dos clipes e edição manual. A proposta inclui estrutura da história, narração por trecho, ações, câmera e som. Copie os prompts um a um para o [Google Flow](https://flow.google.com/) ou outra ferramenta de vídeo e use o CapCut ou outro editor para adicionar legendas e finalizar. Para o primeiro vídeo, o autor indica o [guia visual de produção no X](https://x.com/CrazyKaomei/status/2102311241046008268), uma thread com demonstrações em vídeo passo a passo.

<a id="autopilot-start"></a>

### B · Autopilot: de um pedido ao vídeo completo

```text
Use o modo Autopilot / modo B para transformar o tema, artigo,
post, notícia ou pedido abaixo em um vídeo atraente para o YouTube:
[Cole o conteúdo ou link, ou descreva o vídeo promocional que precisa]

Quero 5 a 10 minutos, horizontal 16:9, no estilo B1
“Traço minimalista”, com narração, legendas e efeitos sonoros.

Primeiro, confira a configuração de imagens, voz e montagem de vídeo.
Depois, entregue o roteiro e uma amostra de 20 segundos com áudio.
Após minha aprovação, produza o vídeo completo com as imagens
acompanhando o ritmo da narração. Entregue o arquivo final,
sem que eu precise montar os trechos manualmente.
```

Fluxo: tema, conteúdo ou pedido → aprovação do roteiro → aprovação da amostra de 20 segundos com áudio → produção automática → arquivo de vídeo completo. Na primeira vez, o assistente confere a configuração de imagens, voz e montagem e explica o que falta e como resolver. Se uma imagem ou voz não ficar boa, ajuste só o trecho afetado e preserve o que já foi aprovado.

**Finalização opcional nos dois modos:** depois de aprovar o vídeo final, continue com o kit de thumbnail e publicação abaixo para uma capa no mesmo estilo e os textos de publicação, ou encerre aqui. Não é preciso trocar de modo nem reinstalar.

<a id="style-gallery"></a>

## 🎨 Estilos em resumo

### A · Director (clipes animados gerados)

- **A1 Preto e branco clássico** — tinta preta no branco (A1.1) ou branco no preto (A1.2), com pontos de cor; metáforas visuais (ansiedade como gaiola, atenção como bateria acabando). Para ciência, psicologia, desenvolvimento pessoal, negócios e analogias visuais.
- **A2 Pop moderno** — personagem de gorro vermelho e camiseta amarela, reconhecível de cara. A2.1 Tecnologia minimalista: espaço branco, grade discreta, interfaces de vidro, brilho ciano. A2.2 Narrativa colorida: cenários ricos, profundidade, luz de cinema. Para ferramentas de IA, tecnologia, tutoriais, crescimento pessoal, cotidiano e aventuras.
- **A3 Cavernas pré-históricas** — traços rústicos, tons terrosos, reações grandes; problemas modernos em fogueiras e peles de animais (inspirado em @Zenn0009). Para sátira do trabalho, natureza humana, hipóteses pré-históricas, humor ácido, fábulas e histórias infantis em inglês.
- **A4 Histórias acolhedoras** — cotidiano colorido (estações, quartos, cafés), luz suave, gestos discretos, close na hesitação. Para relações, emoções, hábitos, crescimento e histórias que abraçam ansiedade e cansaço.
- **A5 Cartoon histórico** — cabeças brancas, contornos marcantes, cenários de época coloridos; roupas e arquitetura situam a história (samurai em Edo, Egito Antigo). Para história mundial, civilizações, cotidiano antigo, figuras históricas e curiosidades bem-humoradas. Contribuição: Lawal Ridwan / @leksautomate.
- **A6 Amber Noir** — figura de moletom laranja, reflexos âmbar, sombras de ameixa, cidades em camadas, câmera contida, sem apresentador (inspirado em @IfverseTales). Para cenários hipotéticos, fábulas modernas, psicologia, descobertas e histórias com virada.
- **A7 Em breve** — novos estilos Director em treinamento; o upstream planeja desbloqueá-los aos 5.000 GitHub Stars.

### B · Autopilot (cenas ilustradas + microanimações locais)

- **B1 Traço minimalista** — papel quase branco, traços pretos vivos, poucos objetos coloridos, títulos com propósito, rostos expressivos. Para explicações no YouTube, educação, psicologia, crescimento pessoal, trabalho e produtos.
- **B2 Desenho à Mão Colorido** — linhas finas, cores suaves, papel acolhedor, legendas em papel marfim, metáforas ilustradas (inspirado em @PsychToonsHQ). Para psicologia cotidiana, sono, hábitos, atenção e crescimento.
- **B3 Estilo TV retrô** — personagens brancos e cinza arredondados no escuro, brilho discreto, linhas de varredura, letras brancas limpas (inspirado em @BradikininVideos). Para ciência cotidiana, psicologia, comportamento animal, curiosidades e pequenos mistérios.
- **B4 Suspense de sobrevivência** — cabeças redondas brancas, luvas brancas, aberturas em meia-sombra, closes perturbadores, ameaças saindo do escuro; ambiência baixa contínua e efeitos ligados à história sob a narração (inspirado em @BeanieSurvives). Para regras de sobrevivência, lendas urbanas, fugas de desastres e suspense com reviravolta.
- **B5 Explicação com personagem** — apresentador marcante no canto da tela enquanto os bonecos-palito encenam a ideia; papel em tons quentes, palavras em preto e vermelho, peso exagerado, rebotes e objetos que se transformam; narração clara com boca, expressões e legendas acompanhando a voz, efeitos marcando as ações e música leve. Para explicações, psicologia do dia a dia, observações, cultura pop e comentários bem-humorados. Personagens conhecidos como apresentadores exigem autorização.

<a id="thumbnail-publishing-kit"></a>

## 🖼️ Kit de thumbnails de alto CTR e publicação (finalização opcional)

Para os dois modos. Depois que você aprova o vídeo final, o assistente oferece este pacote — aceite ou pule sem atrasar a entrega; não é preciso copiar um prompt, mas também dá para pedir direto com o texto abaixo. Entrega:

- **Imagem de thumbnail**: uma capa horizontal 16:9 alinhada ao personagem, estilo, paleta e conflito aprovados — gerada diretamente quando há ferramenta de imagem adequada e os custos necessários são autorizados; se não estiver disponível, o assistente explica a limitação e entrega o pacote de texto.
- **5 opções de título de alto CTR**: pensadas para intenção de busca, lacunas de curiosidade e apelo a um público amplo.
- **Descrição para YouTube Studio e SEO**: resumo do tema, tags relevantes e marcações de tempo apenas do corte final ou de uma linha do tempo verificada.
- **Gancho para comentário fixado**: uma pergunta pertinente que convida a uma conversa genuína.
- **Checklist pré-publicação**: áreas seguras no celular, contraste, precisão do conteúdo e situação dos direitos dos materiais. Sem garantia de liberação no Content-ID ou de elegibilidade para monetização.

Princípios de design: contradições visuais marcantes, silhuetas limpas e tipografia legível no celular. Pedidos antecipados com base no roteiro aprovado geram rascunhos, com as verificações do corte final pendentes. Nada é enviado ou publicado automaticamente: baixe a capa e copie o texto para o YouTube Studio ou TikTok.

```text
Gere o kit de thumbnail e publicação para este vídeo:
- 1 imagem de thumbnail horizontal 16:9 que combine com o estilo aprovado
- 5 opções de títulos para YouTube
- Uma descrição, tags relevantes e marcações de tempo verificadas, quando disponíveis
- 1 pergunta de engajamento para o comentário fixado
- Um checklist pré-publicação com as verificações pendentes identificadas
```

<a id="faq"></a>

## ❓ Perguntas frequentes

**É mesmo gratuito?** Sim — MIT, livre para uso pessoal e comercial, sem assinatura (contra US$ 30–60/mês de SaaS proprietários). Você só paga pelas suas APIs de terceiros, conforme os modelos que conectar.

**Como manter a consistência dos personagens?** No Autopilot (B), as imagens do personagem são criadas antes da produção e reutilizadas entre cenas, então a aparência fica relativamente estável. No Director (A), que depende de texto-para-vídeo, penteado ou roupa complexos pedem uma imagem de referência do personagem em palitos, reutilizada em todos os clipes.

**Quais ferramentas e modelo de imagem?** Codex é o recomendado (ver acima). Os exemplos do autor usam o modelo de imagem integrado ao GPT, sem API adicional; em outros agentes, use as ferramentas de imagem do ambiente. Apresentadores B5 de pessoas reais ou complexos precisam de imagens geradas ou aprovadas, não de rostos desenhados por código. Os créditos de voz dos exemplos (Tim, Bodi, Fola, Brian, The Pharaoh 3, Claire) não exigem um fornecedor — configure o serviço escolhido e confira uma amostra curta antes do vídeo completo. Os estilos são pontos de partida, não restrições: fontes, efeitos de texto, idioma e layout mudam a pedido.

**Sem roteiro pronto?** Pode. Cole uma ideia inicial, um link de notícia ou um post inteiro: o diretor extrai o conflito central, escreve o gancho de 3 segundos e organiza história e planos conforme tema, duração e estilo, com timing cômico e indicações de narração.

**Como mantém a retenção?** Três ferramentas: o gancho de 3 segundos (abertura como contradição visual ou lacuna de curiosidade), metáforas visuais para conceitos abstratos (ansiedade como roda de hamster encolhendo, esgotamento como bateria em 1%) e ritmo com pausas estruturadas, planos de reação e indicações de efeitos sonoros.

**Posso monetizar no YouTube e no TikTok?** Arcos narrativos, ritmo e encenação originais são a defesa contra as políticas de "Reused Content" e conteúdo de IA de baixo esforço — mas, como avisa o kit acima, elegibilidade nunca é garantida.

**Preciso programar ou ter GPU cara?** Não. O Director Mode é conversa comum em qualquer assistente compatível com Skills; o Autopilot roda em um agente de programação por pedidos simples em inglês, com a geração pesada em APIs na nuvem ou renderização procedural, não no seu hardware.

<a id="community"></a>

## 💬 Comunidade, roteiro de evolução e patrocinadores

- Comunidade no Telegram: https://telegram.me/stickmanskill — peça um estilo (link de referência visual + nicho) ou envie um vídeo feito com a ferramenta para destaque neste README e no canal oficial do YouTube.
- Autor no X: [@CrazyKaomei](https://x.com/CrazyKaomei) (fluxos diários de produção, automação e crescimento de canal); apoie o projeto em https://telegram.me/CrazyKaomei
- Roteiro upstream por Stars: 1.000 — Director Mode + 5 estilos principais (lançado); 3.000 — Autopilot (lançado); 5.000 — 5–10 novos estilos + editor em lote para Shorts/TikTok; 7.500 — mais de 1.000 prompts de roteiros + mais de 200 efeitos sonoros e transições livres de royalties; 10.000 — Web Studio oficial completo. Estilos planejados (história estilo OverSimplified, combate estilo Alan Becker, psicologia sombria/noir estoico, paródias de Wall Street/Silício, podcast de dois microfones, mistérios da internet) e patrocinadores de API (SJolt, APIMart, Renoise) estão no arquivo de detalhe — o texto dos patrocinadores é marketing do upstream, não recomendação; verifique preços antes de gastar.

## 📄 Licença

MIT — use, modifique, distribua e utilize comercialmente sem pagar pela skill; ao distribuir o projeto ou partes substanciais dele, mantenha os avisos de direitos autorais e de licença. Fornecido "como está", sem garantias. Termos completos: https://github.com/kaomei/stickman-video-director/blob/main/LICENSE

## Detail Files

- `~/workspace/custom-skills/video/stickman-video-director-ptbr-styles-a-detail.md` — galeria completa A1–A7: visual, uso, títulos dos exemplos, inspirações creditadas e URLs de prévia em GIF/MP4. Abra com `muse.read` ao escolher ou especificar um estilo do Director Mode.
- `~/workspace/custom-skills/video/stickman-video-director-ptbr-styles-b-detail.md` — galeria completa B1–B5: visual/som, uso, títulos dos exemplos, créditos de inspiração e narração e URLs de prévia em GIF/MP4. Abra com `muse.read` ao escolher ou especificar um estilo do Autopilot.
- `~/workspace/custom-skills/video/stickman-video-director-ptbr-thumbnail-faq-detail.md` — os seis exemplos de thumbnail com suas legendas e a redação completa do FAQ do upstream. Abra com `muse.read` ao montar o kit de thumbnail/publicação ou quando uma resposta do FAQ precisar do texto original.
- `~/workspace/custom-skills/video/stickman-video-director-ptbr-sponsors-roadmap-detail.md` — texto dos patrocinadores de API (SJolt, APIMart, Renoise), roteiro de Stars com gráfico e lista de estilos planejados. Abra com `muse.read` só para perguntas sobre patrocinadores, marcos ou estilos planejados.

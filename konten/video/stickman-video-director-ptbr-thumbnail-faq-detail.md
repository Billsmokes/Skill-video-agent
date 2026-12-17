# Stickman Video Director — exemplos de thumbnail e FAQ completo (PT-BR)

Detalhe do `README.pt-BR.md` em `~/workspace/custom-skills/video/stickman-video-director/`: os seis conceitos de thumbnail do kit de publicação e a redação completa das perguntas frequentes do upstream. O resumo operacional fica no README; aqui está o texto integral para quando ele for necessário.

## Exemplos de thumbnail

Todos os conceitos seguem princípios comprovados de apresentação no YouTube: contradições visuais marcantes, silhuetas limpas e tipografia legível no celular. Imagens em `assets/readme/thumbnails/` no repo.

- `no-camera.jpg` — "NO CAMERA?": boneco expressivo desenhado à mão e câmera riscada. Uma pergunta simples e um símbolo claro. https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/no-camera.jpg
- `first-job.jpg` — "THE FIRST JOB": personagem pré-histórico diante de um enorme obstáculo de pedra. Uma história que começa com um obstáculo enorme. https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/first-job.jpg
- `a5-samurai-taxes.jpg` — "SAMURAI VS TAXES": samurai em cel shading, rua de Edo e letras serifadas inspiradas em xilogravura. Traje de época, cenário e tipografia de destaque. https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a5-samurai-taxes.jpg
- `a1-you-vs-you.jpg` — "YOU vs YOU": pequeno boneco preto enfrentando uma versão gigante de si mesmo, com um discreto detalhe vermelho. Um conflito contado por uma diferença extrema de escala. https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a1-you-vs-you.jpg
- `a2-busy-vs-better.jpg` — "BUSY ≠ BETTER": personagem de gorro vermelho sobrecarregado por cartões de tarefas em contraste com uma única tarefa clara. Ocupado ou eficaz: dá para entender de relance. https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a2-busy-vs-better.jpg
- `a4-3am-again.jpg` — "3AM. AGAIN.": rolagem no celular de madrugada, luz azul da tela e letras suaves feitas à mão. Uma cena familiar, luz pintada e letras à mão. https://cdn.jsdelivr.net/gh/kaomei/stickman-video-director@ae1685ba812f9686463f319fe6f0d4eb7d581433/assets/readme/thumbnails/a4-3am-again.jpg

## FAQ — texto completo do upstream

### Q1. É mesmo 100% gratuito? Existem taxas ocultas?

Sim. O Stickman Video Director é 100% gratuito e de código aberto sob a licença MIT. Você pode usá-lo livremente em projetos pessoais e comerciais. Ao contrário de plataformas SaaS proprietárias que cobram US$ 30–60/mês, este projeto não tem assinatura. Você só paga pelo uso das suas APIs de terceiros (como Google Gemini, Claude ou ElevenLabs), conforme os modelos que escolher conectar.

### Q2. Como posso manter a consistência dos personagens?

**B · Modo Autopilot**: usa um fluxo de produção orientado por código. As imagens do personagem são criadas antes da produção do vídeo e reutilizadas em diferentes cenas, o que mantém a aparência relativamente estável.

**A · Modo Diretor**: depende principalmente da geração de vídeo a partir de texto. Se o penteado, a roupa ou outras características do personagem forem complexos e difíceis de reproduzir de forma consistente só com texto, adicione uma imagem de referência do personagem em palitos e continue usando-a nos próximos clipes para obter resultados mais estáveis.

### Q3. Quais ferramentas devo usar? Preciso escolher um modelo de geração de imagens?

**Para chegar o mais perto possível dos exemplos, recomendo o Codex.** Foi nele que produzi e testei os vídeos de demonstração do modo B; você não precisa programar. O Skill também pode ser instalado em outros agentes, mas diferenças nos modelos, na configuração das ferramentas e na execução podem alterar o resultado.

Meus exemplos usam o modelo de imagem integrado ao GPT, sem configurar uma API adicional. Em outros agentes, use as ferramentas de imagem disponíveis no ambiente. Apresentadores B5 baseados em pessoas reais ou personagens complexos precisam de imagens geradas ou aprovadas, não de rostos substitutos desenhados por código. Os créditos de voz identificam os exemplos, sem exigir um fornecedor. Se necessário, peça ao agente para configurar o serviço escolhido e confira uma amostra curta antes de produzir o vídeo completo. Os estilos predefinidos são pontos de partida, não restrições: peça ao agente para mudar fontes, efeitos de texto ou o idioma do vídeo e adaptar o layout ao seu pedido.

### Q4. Posso fazer um vídeo sem ter um roteiro pronto?

Sim. Você pode colar uma ideia inicial, um pensamento espontâneo, um link de notícia ou um post de blog inteiro. O diretor de IA extrai o conflito central, escreve um gancho atraente de 3 segundos e organiza a história e os planos conforme o tema, a duração desejada e o estilo escolhido, com timing cômico e indicações de narração.

### Q5. Como a IA mantém a retenção do público sem deixar o vídeo chato?

Ferramentas tradicionais de IA apenas ilustram o texto literalmente. O Stickman Video Director aplica de verdade a **psicologia da narrativa visual**:

- **O gancho de 3 segundos**: transforma a frase inicial em uma contradição visual imediata ou uma lacuna de curiosidade para impedir que o público continue rolando a tela.
- **Metáforas visuais**: transforma conceitos abstratos em piadas visuais, como ansiedade representada por uma roda de hamster encolhendo ou esgotamento por uma bateria em 1%.
- **Ritmo e pausas cômicas**: insere pausas estruturadas, planos de reação e indicações de efeitos sonoros (SFX), acompanhando o timing de criadores como Casually Explained.

### Q6. Posso monetizar esses vídeos no YouTube e no TikTok?

Texto do upstream: sim. Uma grande preocupação de quem cria canais sem aparecer é a política de desmonetização do YouTube para "Reused Content" ou conteúdo de IA de baixo esforço. Como o Stickman Video Director escreve arcos narrativos personalizados, ritmo exclusivo e encenação visual original, seu resultado é totalmente original, e centenas de canais monetizariam com sucesso vídeos narrativos de bonecos-palito pelo YouTube Partner Program (YPP). Trate isso como afirmação do upstream, não garantia: o próprio kit de publicação avisa que liberação no Content-ID e elegibilidade para monetização não são garantidas.

### Q7. Preciso saber programar ou ter uma GPU cara?

Não. Você não precisa de uma placa RTX de ponta nem de conhecimentos de programação.

- **Director Mode** funciona por conversa em qualquer assistente de IA compatível com Skills.
- **Autopilot Mode** roda em agentes de programação com IA (como Claude Code, Codex ou Cursor) usando pedidos simples em inglês. Toda a geração visual pesada é feita por APIs leves na nuvem ou renderização procedural, não pelo seu hardware local.

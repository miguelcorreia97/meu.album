# Plano do Modo História — "A caixa da avó"

Documento de planeamento para o Claude Code. Ainda não há código. Escrever sempre em **português de Portugal**. O Miguel não é programador: explicar as mudanças pelo que ele vê no jogo.

## 1. Ideia
Um **Modo História** dentro de "Contra o computador", no jogo do álbum. Mapa de níveis como no Candy Crush. Cada nível tem uma cena curta de história, uma regra especial e um objetivo. Passa-se com 1, 2 ou 3 estrelas. O progresso fica **guardado por jogador** no perfil (Firestore, PATCH com `updateMask`, só o campo novo).

Sem vidas nem esperas: pode repetir-se sempre. É um jogo para o Miguel jogar com a Clara.

## 2. Regras que valem para o jogo todo

### 2.1 O nome do jogador
- Usar **sempre** o nome do jogador (o do perfil) nas cenas, cartas, mensagens de vitória e falas das personagens. Guardar os textos com um marcador `{nome}` e substituir ao mostrar.
- Se o jogador não tiver nome, usar um nome neutro e pedir o nome no primeiro nível.
- Confirmar no código de onde vem o nome do perfil (`PROF_URL`, perfil atual) antes de usar.
- No final, a carta da avó é para o jogador. Se dois jogadores completarem juntos (Miguel e Clara), a carta traz os dois nomes.

### 2.2 Animações sempre presentes
O jogo nunca deve ficar parado no ecrã. Em todos os ecrãs do modo:
- **Mapa:** caminho que se acende, nível atual a pulsar, estrelas que entram uma a uma, disco a girar no nível ativo.
- **Cenas de história:** personagens a entrar, fala a aparecer por palavras, fundo com movimento suave (poeira, luzes, ondas).
- **Durante o nível:** capas a mexer ao ordenar, ligações de química a brilhar, vinil a rodar, contador de tempo animado nos níveis contra o relógio.
- **Resultado:** estrelas a cair, confetes, nota a subir contando, objeto de recompensa a aparecer.
- **Capítulos:** transição própria entre capítulos (um disco que muda de cor e de época).

Cuidados:
- Preferir animações CSS (`transform` e `opacity`). Nada de efeitos pesados no iPhone.
- Respeitar `prefers-reduced-motion`: o estado final aparece sem movimento.
- Não usar `backdrop-filter` nos ecrãs do modo (já dá problemas no telemóvel).
- Sem scroll durante os níveis, no telemóvel e no computador.
- Balões de texto nunca se sobrepõem.

### 2.3 Design
Cores quentes e escuras como o resto do jogo, sem branco puro. Realista e limpo.

## 3. A história

Ponto de partida: a avó, **Dona Lídia**, tinha uma loja de discos no Rio de Janeiro. Morreu e deixou a {nome} uma caixa de vinis e um bilhete: *"Faltam dez álbuns. Quando os acabares, vais perceber porquê."*

Personagens fixas:
- **Seu Zé**, amigo da avó, guia da {nome}.
- **Tonico**, colecionador rico que quer a caixa. Começa como rival e acaba como aliado.
- **Vera Cruz**, crítica severa (gosta de coesão, castiga a variedade).
- **DJ Marujo**, adora contrastes e ritmo.
- **Celeste**, a melhor amiga da avó, de quem se zangou.

Capítulos (10 níveis cada, o 10.º é o chefe):
1. **Bossa nova, a loja.** {nome} volta à loja, conhece o Seu Zé, aprende as regras. Primeira aparição do Tonico.
2. **Tropicália, tudo ao contrário.** A avó vivia entre artistas ousados. Regras estranhas. O Tonico tenta atrapalhar e perde.
3. **MPB dos anos 70, a censura.** A avó escondeu discos durante a ditadura. Vera Cruz dá os primeiros chefes a sério.
4. **Samba e Carnaval.** O mais alegre. DJ Marujo põe {nome} à prova contra o relógio. A avó foi rainha de bateria.
5. **Rock dos anos 80, a rebeldia.** Descobre-se que a avó se zangou com a Celeste por causa de um álbum. O Tonico sabota a sério.
6. **Anos 90, nova geração.** A música muda e a avó tem medo de ficar para trás. Regras combinadas duas a duas.
7. **Nordeste, as raízes.** Viagem ao lugar de onde a família veio. A música trouxe a avó de volta a casa.
8. **Os grandes compositores.** A avó guardava um álbum para cada pessoa que amou. {nome} encontra a Celeste e começa a reconciliação.
9. **O mundo lá fora.** O Tonico revela que a avó lhe deu um disco há muitos anos e que ele o procura para pedir desculpa. Deixa de ser vilão.
10. **O álbum final.** {nome} junta as faixas que faltam. Seu Zé, Vera, Marujo, Celeste e Tonico ajudam com uma faixa cada.

Final: o décimo álbum é para a {nome}. A avó foi escolhendo ao longo da vida as músicas que queria que ela ouvisse. O jogo termina com a ordem final das faixas e uma carta com o nome do jogador. Recompensa: o **disco da avó** como objeto exclusivo para o quarto.

Cada capítulo tem 2 a 4 cenas curtas (3 a 5 falas cada), escritas em português de Portugal, com {nome}.

## 4. Níveis: 100 (10 capítulos × 10)
Cada nível é **uma linha de dados** (regra, objetivo, adversário, cena, recompensa) numa lista única (por exemplo `NIVEIS`), para ser fácil acrescentar. O código novo está só nos tipos de desafio, programados uma vez.

### Tipos de desafio
- **Nota mínima:** passa-se com nota igual ou superior a X.
- **Às cegas:** não se vê a química entre as faixas enquanto se ordena; só no fim.
- **Ouvido cego:** só se ouvem 10 s de cada faixa antes de a escolher.
- **Álbum curto:** um bom álbum com apenas 4 faixas.
- **Sem repetir artista** / **só uma década**.
- **Faixa obrigatória:** uma música imposta; construir à volta dela.
- **Contra o relógio:** ordenar em 60 s.
- **Sabotagem:** o computador troca uma faixa a meio.
- **Duelo de chefe:** bater a nota do computador no Difícil.
- **Coleção secreta:** objetivo escondido, revelado no fim.
- **Regras ao contrário** (capítulo 9): ganha-se com a nota mais baixa.

Dificuldade por camadas: 1 regra por nível, depois 2, nos últimos capítulos 3. A intensidade também sobe (nota mínima 6, depois 7, depois 8).

### Estrelas
1 por passar, 2 por passar com folga, 3 por cumprir também um bónus opcional.

### Recompensas
BPM em cada nível; nos chefes, um objeto exclusivo para o quarto.

## 5. Dados guardados por jogador
Um campo novo no perfil, por exemplo `hist`: nível atual, estrelas por nível, capítulos concluídos, cenas já vistas. Escrever só esse campo (`updateMask`). Confirmar no código os nomes e o formato do perfil antes de decidir.

## 6. Fases (uma por sessão, para gastar poucos usos)
1. **Base:** ecrã novo com o mapa, lista `NIVEIS` com 3 níveis simples, guardar estrelas no perfil, nome do jogador e animações do mapa.
2. **Tipos de desafio:** um de cada vez, ligados ao jogo do álbum existente.
3. **História:** cenas entre níveis, personagens e adversários com personalidade, animações das cenas.
4. **Conteúdo:** capítulo 1 completo (10 níveis); depois um capítulo de cada vez, com aviso "Há uma versão nova".
5. **Polimento:** testes no telemóvel e computador, sons, revisão das animações.

## 7. Regras de trabalho com o código
- `index.html` tem cerca de 1 MB. **Nunca lê-lo inteiro**: usar `grep -n` e intervalos pequenos.
- Não mudar `playbackRate` muitas vezes por segundo nem ligar `createMediaElementSource` no iPhone.
- Antes de publicar: `node --check` no script principal e `npm test` (tem de acabar com `errs []`).
- Publicar: atualizar `BUILD`, commit com o autor "Miguel Correia", `git push` para `main`. Não mexer no workflow do GitHub Actions.

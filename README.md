# Geekie Study Hub

Hub de estudos em **3 arquivos** (HTML, CSS e JS), sem build e sem dependências locais — só os ícones e as fontes vêm de CDN.

Versão atual: **v30.0.0**

```
index.html
style.css
script.js
```

## Como abrir

- **Duplo clique** em `index.html` funciona (roda em `file://`).
- **Servidor local** é mais confiável para o navegador carregar CSS/JS com o tipo correto:

```chart
{
  "type": "bar",
  "title": "Chart title",
  "x": "label",
  "series": [
    {
      "key": "value",
      "label": "Value"
    }
  ],
  "data": [
    {
      "label": "A",
      "value": 3
    },
    {
      "label": "B",
      "value": 5
    },
    {
      "label": "C",
      "value": 4
    }
  ]
}
```

```text
python3 -m http.server 3000
# abra http://localhost:3000
```

Login: crie uma conta local, entre com ela ou clique em **Entrar como convidado**. Nada é enviado para servidor.

---

## O que mudou na v30.0.0

### 1. Arena sináptica: um jogo de verdade no hub

- A aba **Arena** traz um jogo de memória de quatro pads: o jogo mostra uma sequência de luzes (com som opcional) e você repete na mesma ordem.
- A sequência cresce a cada nível e você tem **três vidas** — um erro repete a mesma rodada, três erros encerram a partida.
- **Cada nível concluído paga moedas e XP de verdade**: 2 + metade do nível em moedas e 3 + nível em XP, passando por multiplicador de sequência, boost e Rebirth.
- Três velocidades (**Tranquilo**, **Normal** e **Relâmpago**), teclas **1 a 4** no desktop, toque no celular e `Enter` para começar outra partida.
- Recorde, partidas, níveis concluídos, moedas ganhas e medalha ficam salvos em `arena`, com **recorde novo pagando +30 moedas e +60 XP**.

### 2. Desafio do dia e ficha da arena

- O **desafio do dia** sorteia um nível-alvo diferente a cada data (nível 4 a 7) e paga **45 moedas e 50 XP** ao ser alcançado, uma vez por dia.
- A **ficha da arena** funciona como os previews das outras abas: recorde, partidas, níveis concluídos, moedas ganhas e medalha (de *Aquecendo* a *Mente de titânio*), com botão de copiar.
- **Duas conquistas novas** na Trilha: nível 5 da Arena e desafio do dia resgatado (a trilha passa a **23 conquistas**).
- A Arena aparece nos atalhos da aba Hoje e o comando **`arena`** abre e já começa uma partida.

### 3. Quatro barras por aba viram uma só

- O resumo v25, a segunda ação v26, a faixa de métricas v28 e o plano v29 estavam **empilhados em quatro camadas** dentro de cada aba. Agora tudo vive em **uma única barra no topo**.
- A barra mostra a leitura da aba, o **plano recomendado**, **três métricas ao vivo**, o multiplicador de Rebirth e o botão da próxima ação.
- As ações secundárias (a antiga segunda ação v26, a terceira ação v28, copiar resumo e dispensar por hoje) foram para o menu **⋯** ao lado do botão principal.
- O comando **`barra`** dispensa a barra da aba atual por um dia, e o plano continua dispensável pelo **×**.
- Todas as **30 abas** usam a mesma estrutura, inclusive a Arena.

### 4. Layout mobile arrumado

- Na aba **Notas** o editor passa a vir **antes** da lista de anotações no celular, com a lista limitada em altura e a ficha logo abaixo.
- A barra única se reorganiza em três linhas (leitura, ações e métricas roláveis) sem estourar a largura.
- Os presets de estudo viram uma faixa rolável, os campos do estúdio caem para duas colunas e depois para uma, e as pílulas da topbar passam a quebrar linha em vez de cortar.
- O tabuleiro da Arena mantém proporção e área de toque, e o título da aba volta a aparecer na topbar do celular.

### 5. Temas novos conferidos, Dev Log e README

- Os temas **Cinturão de Órion**, **Buraco de Minhoca** e **Proto-Universo** foram conferidos em desktop e mobile: wallpaper, paleta tripla, cards, barra única e gráficos alinhados.
- O Dev Log recebeu **5 entradas v30.0.0**; o atalho `Ctrl+Shift+D` abre direto nas novidades da v30 e o cartão de novidades mostra os itens da versão.
- O terminal passa a **47 comandos** (`arena` e `barra` são os novos) e o tutorial cobre **30 abas**.
- Este README foi atualizado com a Arena, a barra única, os ajustes mobile, os comandos e os campos novos de estado.

---

## O que mudou na v29.0.0

### 1. Notas viram um estúdio de escrita

- **Seis presets de estudo** montam a estrutura da nota com um clique: mapa mental, Cornell, resumo progressivo, explicação Feynman, plano de revisão (24h / 7 dias / 30 dias) e cartões de flashcard. O preset preenche título e tags quando ainda estão vazios.
- **Fontes personalizadas:** monoespaçada, sem serifa, com serifa, manuscrita e condensada, com tamanho de **12 a 24 px** — a preferência vale só para o bloco de notas, não muda a fonte do hub.
- **Cinco temas de bloco:** papel, escuro, sépia, grade e pontilhado, cada um com contraste próprio para leitura longa.
- **Ficha da nota** na coluna lateral: palavras, caracteres, tempo estimado de leitura, número de tags, trecho inicial e as tags da nota aberta.
- **Sumário automático:** lista títulos, tópicos e itens numerados da nota e leva ao trecho com um clique.
- **Meta diária de escrita:** define de 0 a 5.000 palavras, acompanha o total escrito hoje em barra de progresso e avisa quando a meta é batida. O total fica guardado por dia em `noteWords`.
- **Modo foco:** esconde a lista lateral e deixa só o texto; `Esc` volta ao normal.
- **Duas conquistas novas:** meta diária de escrita batida e três presets de estúdio usados (a trilha passa a **23 conquistas**).

### 2. Rebirth vai a quatorze ciclos

| Ciclo | XP exigido | Tema | Título | Pet |
| --- | --- | --- | --- | --- |
| **12 · Órion** | 260.000 | Cinturão de Órion | Guardião de Órion | ✴️ Fóton |
| **13 · Buraco de Minhoca** | 340.000 | Buraco de Minhoca | Dobrador Espacial | 🌌 Vórtice |
| **14 · Proto-Universo** | 450.000 | Proto-Universo | Semente Primordial | 🔮 Gênesis |

- O multiplicador permanente passa a chegar a **x5,2** (14 × +30%) em XP e moedas.
- Fóton, Vórtice e Gênesis rendem **126, 145 e 165 moedas por tick** antes do multiplicador.
- Cada ciclo continua entregando **tema, título e pet exclusivos**, liberados só depois do renascimento correspondente; o progresso salvo segue válido.
- Os cards, o histórico, a pílula da topbar e a coleção cósmica passam a falar em **14 renascimentos**.

### 3. Previews mais completos e gráficos com paleta tripla

- **Tema:** novas linhas com o **padrão do wallpaper** (estelar, orbital, veludo, corte de luz, pétalas ou radial) e a ficha do tema (em uso, arquivado ou à venda).
- **Pet:** linha de **última alimentação** (há quantos minutos) e **XP total** com o nível.
- **Título:** linha de **raridade** (cósmica exclusiva ou comum por XP).
- **Rebirth:** linha com o **multiplicador após aquele ciclo** (x1,3 a x5,2).
- Os **25 temas** usam paleta de três cores nos gráficos, no donut e nos cards da Loja.
- O gráfico de foco ganhou uma **legenda acima das barras** com total, média, melhor dia e nome da paleta ativa do tema.

### 4. Plano recomendado em todas as 29 abas

- Cada aba recebeu uma **barra de plano** com a próxima ação calculada a partir do seu progresso real: metas atrasadas, revisões devidas, meta diária de escrita, próximo ciclo de Rebirth, códigos ativos, pet equipado e assim por diante.
- O botão **Fazer agora** leva à aba certa e foca o campo principal; o **×** dispensa o plano apenas por hoje (lista guardada em `v29Dismissed`).
- O plano é recalculado ao trocar de aba e quando a topbar é repintada.
- Dois comandos novos: **`plano`** (recomendação da aba atual) e **`estudio`** (resumo do estúdio de notas). O terminal passa a **40 comandos**.

### 5. Cinco códigos, Dev Log e README

- Entram `ORION29`, `MINHOCA29`, `PROTO29`, `ESTUDIO29` e `SUPREMO29`; o catálogo vai a **42 códigos públicos**.
- Nenhum código libera tema, título ou pet de Rebirth.
- O Dev Log recebeu **5 entradas v29.0.0**; o atalho `Ctrl+Shift+D` abre direto nas novidades da v29 e o cartão de novidades mostra os itens da versão.
- Este README foi atualizado com o estúdio de notas, os quatorze ciclos, os previews, o plano por aba e a tabela de códigos.

---

## O que mudou na v28.0.0

### 1. Rebirth vai a onze ciclos: Via Láctea, Multiverso e Hiperespaço

| Ciclo | XP exigido | Tema | Título | Pet |
| --- | --- | --- | --- | --- |
| **9 · Via Láctea** | 105.000 | Via Láctea | Navegador Estelar | 🌠 Éter |
| **10 · Multiverso** | 145.000 | Multiverso | Curador de Realidades | 🌀 Eco |
| **11 · Hiperespaço** | 200.000 | Hiperespaço | Piloto do Hiperespaço | 🛰️ Táquion |

- A escada passa de oito para **onze ciclos**; o progresso salvo continua válido e o próximo ciclo aparece sozinho.
- Cada novo ciclo entrega **um tema, um título e um pet exclusivos**, disponíveis só depois do renascimento correspondente.
- Éter, Eco e Táquion rendem **78, 92 e 108 moedas por tick**, já com o multiplicador de Rebirth aplicado.
- Com os onze ciclos o multiplicador permanente chega a **x4,3** (11 × +30%) em XP e moedas.
- Botão, histórico, pílula da topbar, cards e contador da aba falam em **11 renascimentos**.

### 2. Previews de item com ficha completa

- **Tema:** wallpaper, três cores da paleta, a cor usada nos gráficos, o ciclo de Rebirth que libera o tema, origem/preço, mini gráfico animado e favorito.
- **Pet:** renda por tick e por hora com o multiplicador de Rebirth, quanto o próximo nível adiciona, nível com XP restante, energia e origem.
- **Título:** origem, requisito, progresso atual e barra animada até liberar.
- **Rebirth:** requisito, tema, título, pet com renda por tick e o resumo do pacote exclusivo.
- **Marco, conquista e campanha:** quanto falta, requisito e dias restantes até expirar.
- Todos os previews continuam abrindo por mouse, caneta ou foco de teclado, com troca lateral suave.

### 3. Gráficos e interface de tema refeitos

- Os **22 temas** têm agora paleta de **três cores** (`--chart-a`, `--chart-b`, `--chart-c`), usada no gráfico de foco, no donut e nos cards.
- O gráfico de foco ganhou **linha de meta**, **linha de média** com etiqueta, **valor em cada barra**, brilho na barra de hoje e cores do tema equipado.
- O **donut por matéria** recebeu anel interno e o total de minutos no centro, mantendo a legenda com percentuais.
- Cada card da Loja mostra o **wallpaper do tema** em um dos seis padrões (estrelas, anéis, malha, brilho, pétalas e raios), a legenda do wallpaper, três amostras da paleta e um **mini gráfico de oito barras** com as cores do tema.
- Os três temas novos têm wallpapers em camadas: **espiral de estrelas**, **camadas paralelas** e **grade de dobra**.

### 4. Resumo v28 e terceira ação em todas as 29 abas

- Cada aba ganhou uma **faixa de resumo** com **três indicadores calculados na hora**, somando-se ao radar v25 e à segunda ação v26.
- A faixa se atualiza ao trocar de aba, a cada 20 segundos e sempre que a topbar é repintada (XP, moedas, renascimento, boost).
- A **terceira ação** é contextual: alterna 7/30 dias nas Estatísticas, filtra bloqueados na Loja, filtra Rebirth nos Títulos, filtra a v28 no Dev Log, cria nota, restaura o título, copia histórico/coleção e mais.
- Novos comandos: **`resumo`** (indicadores da aba atual), **`reliquias`** (tema, título e pet de cada ciclo) e **`v28`** (notas da versão). O terminal passa a **38 comandos**.

### 5. Cinco códigos, Dev Log e README

- Entram `VIALACTEA28`, `MULTIVERSO28`, `HIPER28`, `COSMOS28` e `ETERNO28`; o catálogo vai a **37 códigos públicos**.
- Nenhum código libera tema, título ou pet de Rebirth.
- O Dev Log recebeu **5 entradas v28.0.0**; o atalho `Ctrl+Shift+D` e o cartão de novidades abrem na v28.
- Este README foi atualizado com os onze ciclos, os previews, os gráficos, os comandos e a tabela de códigos.

---

## O que mudou na v27.0.0

### 1. Três novos Rebirths: Eclipse, Andrômeda e Big Bang

| Ciclo | XP exigido | Tema | Título | Pet |
| --- | --- | --- | --- | --- |
| **6 · Eclipse** | 36.000 | Eclipse | Guardião do Eclipse | 🌘 Lunar |
| **7 · Andrômeda** | 52.000 | Andrômeda | Cartógrafo Galáctico | 🌟 Nova |
| **8 · Big Bang** | 75.000 | Big Bang | Arquiteto do Cosmos | ⚛️ Quark |

- A escada passa de cinco para **oito ciclos**; o progresso salvo continua válido e o próximo ciclo aparece sozinho.
- Cada novo ciclo entrega **um tema, um título e um pet exclusivos**, disponíveis só depois do renascimento correspondente.
- Os três pets novos rendem **46, 55 e 66 moedas por tick**, e o tick continua recebendo o multiplicador de Rebirth.
- Com os oito ciclos o multiplicador chega a **x3,4** (8 × +30%) em XP e moedas.
- Botão, histórico, pílula da topbar e contador da aba passam a falar em **8 renascimentos**.

### 2. Coleção cósmica e bônus visível em todas as abas

- A aba Rebirth ganhou o painel **Coleção cósmica**: quantos temas, títulos e pets exclusivos já foram abertos, com barra de progresso e o próximo pacote descrito em detalhe.
- O radar das **29 abas** agora mostra o **multiplicador de Rebirth ativo** ao lado das ações contextuais, atualizado a cada ganho.
- Novos comandos na paleta: `ciclo` (próximo pacote) e `colecao` (resumo da coleção).
- Nada da v26 foi removido: favoritos, previews, wallpapers, segunda ação por aba e atalhos continuam iguais.

### 3. Wallpapers Eclipse, Andrômeda e Big Bang

- Três wallpapers novos em camadas: **coroa de luz sobre disco negro**, **braços de galáxia em ciano e violeta** e **raios primordiais em ouro e laranja**.
- Cada tema define `--chart-a` e `--chart-b`, então gráficos, donut, barras e cards da Loja seguem a paleta nova.
- Previews flutuantes, cards da Loja e o comando `wallpaper` reconhecem os três temas automaticamente.

### 4. Códigos, Dev Log e README

- Entram `ECLIPSE27`, `ANDROMEDA27`, `LUNAR27`, `HORIZONTE27` e `BIGBANG27`; o catálogo vai a **32 códigos públicos**.
- Nenhum código libera tema, título ou pet de Rebirth.
- O Dev Log recebeu **4 entradas v27.0.0** e o cartão de novidades abre na v27.
- Este README foi atualizado com a tabela dos oito ciclos, a coleção cósmica, os códigos e a migração.

---

## O que mudou na v26.0.0

### 1. Rebirth: renascimento com foguete

- A nova aba **Rebirth** (grupo Progresso) mostra o ciclo atual, o XP exigido, o multiplicador permanente, seis estatísticas e o histórico de renascimentos.
- O botão pede **duas confirmações** (a segunda vira “Confirmar renascimento”) e então dispara a animação de **foguete neon decolando**, inspirada na arte de referência: casco wireframe, constelação ligada por linhas, partículas, chama e nuvem de impulso.
- O reset zera **apenas XP e moedas**. Temas, pets, títulos, boosts ativos, escudos de sequência, foguinho, talentos e prestígio do núcleo, conquistas, notas e todo o resto continuam intactos.
- Cada renascimento soma **+30% permanente** em XP e moedas. O bônus entra em `addXp` e `addCoins`, então vale para foco, pomodoro, metas, marcos, códigos, pets, clicker e qualquer outra fonte — e se acumula com o foguinho, os boosts e os talentos.
- A pílula de Rebirth na topbar mostra o multiplicador e o total de renascimentos; a aba também lista o recorde de XP de cada ciclo.
- A animação dura cerca de 3,6 s (0,8–1,4 s com movimento reduzido) e não bloqueia o restante do hub depois de fechar.

### 2. Cinco ciclos cósmicos com conteúdo exclusivo

| Ciclo | XP exigido | Tema | Título | Pet |
| --- | --- | --- | --- | --- |
| **1 · Faísca** | 2.500 | Nebulosa | Faísca Cósmica | 🪐 Astro |
| **2 · Órbita** | 5.000 | Órbita | Comandante Orbital | ☄️ Cometa |
| **3 · Quasar** | 9.000 | Quasar | Viajante Quasar | 🛸 Pulsar |
| **4 · Supernova** | 15.000 | Supernova | Explorador Estelar | ☀️ Solaris |
| **5 · Singularidade** | 24.000 | Singularidade | Lenda do Cosmos | 💠 Prisma |

- Cada renascimento libera automaticamente **um tema, um título e um pet**, e o título novo já é equipado.
- Os cinco temas entram na Loja com **wallpaper próprio**; os cinco pets entram na coleção com renda de **18 a 38 moedas por tick**, acima dos pets comuns.
- Temas e pets exclusivos aparecem **bloqueados** até o renascimento correspondente e **não são liberados por códigos**. Os títulos ganharam um filtro **Rebirth** na aba Títulos.
- Depois do quinto ciclo não há mais renascimento: o botão vira “Ciclo máximo concluído”.

### 3. Favoritos e previews mais completos

- **Coração em cada tema, pet e título**, com estado salvo no navegador, contador nos filtros e filtro **Favoritos** nas três abas.
- É possível favoritar **direto do preview flutuante**; o cartão se atualiza na hora sem fechar nem perder a posição.
- O preview de **tema** agora mostra wallpaper, paleta em três amostras, origem/preço e estado de favorito.
- O preview de **pet** mostra nível, XP restante para o próximo nível, renda por tick, renda por hora, energia e origem.
- O preview de **título** mostra origem (XP ou Rebirth), requisito e favorito.
- Os **cards de Rebirth** também têm preview, com requisito, tema, título, pet, progresso e bônus.

### 4. Wallpapers e gráficos por tema

- Os **16 temas** ganharam wallpaper próprio em camadas de gradiente: malha neon, ondas oceânicas, feixes da floresta, sol do pôr do sol, grade Matrix, campo de estrelas, bolinhas Candy, brasa, aurora, pétalas Sakura, poeira estelar, anéis orbitais, jatos de quasar, explosão de supernova e horizonte de eventos.
- Cada tema define também `--chart-a` e `--chart-b`, usados nos gráficos de foco, nas barras de distribuição, no donut e nos cards da Loja.
- A aba **Estatísticas** ganhou uma linha de resumo do gráfico (**média**, **meta de 60 min**, **melhor dia** e **paleta ativa**), uma linha de meta tracejada e um **donut de distribuição por matéria** com legenda e percentuais.
- Cada card da Loja mostra o wallpaper da paleta e um **mini gráfico animado** antes de equipar.

### 5. Segunda ação em todas as 29 abas

- Cada radar ganhou um **segundo botão contextual**, com uma ação diferente da principal: check-in, pausa de 5 min, copiar metas/placar/totais/semana, só cards devidos, exportar CSV, copiar resposta, favoritos da Loja/Pets/Títulos, alimentar o pet ativo, comprar escudo, melhor troca, renascer, nova nota, preset foco, testar som, recarregar portais e mais.
- Atalhos novos: **`Ctrl+Shift+G`** abre o Rebirth e **`Ctrl+Shift+F`** alterna o filtro de favoritos na Loja, Pets ou Títulos.
- A paleta de comandos ganhou `rebirth`, `favoritos` e `wallpaper`; o tutorial foi para **29 abas** e as dicas de Loja, Títulos, Pets e Rebirth foram reescritas.
- A topbar mostra o **multiplicador de Rebirth** ao lado do foguinho, e todo ganho de XP/moedas já usa o novo bônus.

### 6. Códigos, Dev Log e README

- Entram `REBIRTH26`, `FOGUETE26`, `ORBITA26`, `NEBULOSA26` e `APOGEU26`; o catálogo vai a **27 códigos públicos**.
- A aba **Dev Log** recebeu **6 entradas v26.0.0**; o painel de `Ctrl+Shift+D` e o cartão de novidades passam a mostrar a v26.
- Este README foi atualizado com a tabela dos cinco ciclos, os wallpapers, os favoritos, os códigos, os atalhos, a migração e as limitações.

---

## O que mudou na v25.0.0

### 1. Previews animados de itens

- **Loja, Pets, Títulos, Trilha e Recompensas** ganharam um cartão flutuante ao passar o mouse ou focar um item pelo teclado.
- Cada tipo tem uma prévia própria:
  - **Tema:** amostra do gradiente, orbe animado, brilho varrendo e preço/estado.
  - **Pet:** emoji grande quicando, nível, renda, barra de energia e status.
  - **Título:** coroa com brilho, XP exigido e se já está equipado.
  - **Marco:** progresso atual, barra animada e recompensas.
  - **Conquista:** ícone, estado bloqueado/desbloqueado.
  - **Código:** código, status, prêmios e validade.
- A abertura combina escala, desfoque e uma subida curta; ao deslizar para o item vizinho, a troca anima na direção do movimento em vez de reabrir.
- O cartão se reposiciona para caber na tela e fecha ao rolar, clicar, trocar de aba ou abrir a central. Funciona por mouse, caneta e teclado (Tab); no toque, o toque continua executando a ação normal do cartão.

### 2. Cinco códigos novos

- `ORION25`, `PULSO25`, `HELIX25`, `QUASAR25` e `ECLIPSE25` entram no catálogo.
- O catálogo passa de 17 para **22 códigos públicos**.
- Hélix libera o tema **Oceano**, Quasar libera **Candy** e Eclipse entrega **2 escudos** de sequência.
- Pulso entrega **8.000 ⚡** para o núcleo; Órion é o pacote de estreia com moedas, XP e escudo.

### 3. Radar ao vivo nas 28 abas

- Cada aba agora tem uma linha de **radar** dentro das ações rápidas, com um indicador recalculado ao entrar na aba, depois de cada ação e a cada 20 segundos.
- O radar mostra dados reais: pendências, fila de revisão, precisão do quiz, carga da semana, comparativo de 7 dias, coleção de temas, renda dos pets, marcos prontos, energia do núcleo e mais.
- Um botão contextual resolve a próxima tarefa sem navegar: abrir a prioridade, aplicar a sessão sugerida, concluir metas atrasadas, sortear o baralho, iniciar um quiz relâmpago, retomar a última matéria, duplicar a semana anterior, resgatar marcos e por aí vai.

### 4. Ação nova em cada aba

| Aba | Radar | Ação contextual |
| --- | --- | --- |
| **Hoje** | Pendências, revisões e metas abertas | Abrir prioridade |
| **Pomodoro** | Sugestão de sessão para fechar a meta | Aplicar sugestão |
| **Metas** | Abertas, atrasadas e concluídas hoje | Concluir atrasadas |
| **Flashcards** | Fila devida e tamanho do baralho | Embaralhar |
| **Quiz** | Precisão acumulada e recorde | Quiz relâmpago |
| **Timer matérias** | Minutos acumulados e matéria líder | Retomar última |
| **Planner** | Blocos preenchidos na semana | Duplicar anterior |
| **Estatísticas** | Foco de 7 dias vs. semana anterior | Check-in de hoje |
| **Diário** | Entradas e humor mais comum | Abrir hoje |
| **Chat IA** | Mensagens e palavras no histórico | Exportar conversa |
| **Comandos** | Comandos usados na conta | Ver comandos |
| **Loja** | Temas e moedas disponíveis | Comprar acessível |
| **Títulos** | Próximo título e XP restante | Equipar melhor |
| **Pets** | Pets adotados e renda atual | Adotar próximo |
| **Trilha** | Conquistas e marcos prontos | Resgatar prontos |
| **Clicker** | Produção por segundo e energia | Melhor troca |
| **Recompensas** | Códigos ativos e resgatados | Copiar ativos |
| **Notas** | Notas e palavras escritas | Nova nota |
| **Sons ambiente** | Camadas ativas e volume | Preset foco |
| **Som de teclado** | Estilo, volume e estado | Testar som |
| **Calculadora** | Cálculos da sessão | Copiar histórico |
| **Caracteres** | Favoritos, recentes e cópias | Copiar favoritos |
| **Título da página** | Título, fonte e ícone atuais | Aplicar configuração |
| **Senhas** | Senhas geradas e entropia | Gerar nova |
| **Portal Geekie** | Zoom do portal | Abrir em nova aba |
| **Google** | Zoom da busca | Abrir em nova aba |
| **Eventos** | Evento do mês e foco acumulado | Copiar evento |
| **Dev Log** | Total de entradas e última versão | Ver últimas 3 |

### 5. Interface, Dev Log e README

- Os previews usam vidro, gradientes por tipo e borda na cor do assunto; o radar tem pulso luminoso e números em destaque.
- A aba **Dev Log** recebeu **5 entradas v25.0.0**; o painel de `Ctrl+Shift+D` e o cartão de novidades passam a mostrar a v25.
- Este README foi atualizado com a tabela das 28 ações, os cinco códigos, os previews, a estrutura nova e as limitações.

---

## O que mudou na v24.0.0

### 1. Central administrativa NEXUS (acesso restrito)

- Uma central **flutuante e centralizada** com as ferramentas internas do hub, aberta por um **código privado + Ctrl+Shift+S**; o atalho não responde antes de o código correto ser digitado.
- O código é conferido por **hash com sal**: o texto puro não é gravado no HTML, no CSS nem no JavaScript, e o desbloqueio vale só para a sessão daquela aba. O código pode ser trocado na seção **Segurança**.
- Ao abrir, o restante do hub recebe **blur**, fica inerte e o foco vai para a central. **Esc**, o botão de fechar e o de bloquear devolvem a navegação normal; **Tab** fica preso aos controles da central.
- A central tem **oito seções** em uma segunda nav bar, **recolhível até 72 px** e só com ícones, com animação própria e estado independente da nav bar principal (`Ctrl+B` continua afetando apenas a nav normal).
- A animação de abertura usa perspectiva, clip-path, varredura vertical e cascata nos itens — inspirada no atalho do Dev Log, mas deliberadamente diferente.
- Seções: **Visão geral**, **Economia**, **Progresso**, **Códigos**, **Backup**, **Segurança**, **Ferramentas** e **Auditoria**.
- **Importante:** um app 100% estático não consegue esconder código de quem tem os arquivos. O hash é uma trava de conveniência e evita o texto puro; não substitui autenticação de servidor. O acesso e o código não são publicados neste README.

### 2. Cinco códigos novos e códigos personalizados

- `NEXUS24`, `ORBITA24`, `SINGULAR24`, `MESTRE24` e `SAKURA24` entram no catálogo, com moedas, XP, escudos, **energia de núcleo** e temas.
- O catálogo passa de 12 para **17 códigos públicos**.
- Cada cartão de recompensa ganhou **copiar código**; o resgate agora aceita energia do clicker.
- A central pode criar **códigos personalizados** com validade, recompensa, tema e escudo. Eles **não aparecem no catálogo público**, só na lista da central, e podem ser removidos.

### 3. Preview flutuante de caracteres

- Passar o mouse (ou focar com Tab) em **qualquer caractere** da aba Caracteres abre um cartão flutuante com glifo grande, nome, categoria, código Unicode e favorito.
- A abertura tem animação de escala/desfoque; ao deslizar para o caractere ao lado, o cartão acompanha o cursor e troca o conteúdo com uma transição suave.
- O cartão fecha ao rolar, clicar, trocar de aba ou abrir a central.
- O `title` nativo dos botões foi removido para não duplicar o tooltip; o nome continua no `aria-label`.

### 4. Ações rápidas em todas as 28 abas

Cada aba recebeu uma barra de **Ações rápidas** no fim da página, com atalhos contextuais. Exemplos: resumo do dia, foco de 5/10/50 min, exportar metas e notas, reiniciar o baralho, copiar sessões/relatórios, limpar o chat, tema/título aleatórios, alimentar todos os pets, copiar o status do núcleo, abrir portais em nova aba e exportar o Dev Log.

| Aba | Ações rápidas |
| --- | --- |
| **Hoje** | Resumo do dia · foco de 5 min |
| **Pomodoro** | Foco de 10 min · foco de 50 min |
| **Metas** | Exportar metas `.md` |
| **Flashcards** | Reiniciar baralho · exportar CSV |
| **Quiz** | Copiar últimos quizzes |
| **Timer matérias** | Copiar sessões |
| **Planner** | Copiar semana `.md` |
| **Estatísticas** | Copiar relatório |
| **Diário** | Copiar últimos 7 registros |
| **Chat IA** | Limpar conversa |
| **Comandos** | Copiar saída |
| **Loja** | Tema aleatório |
| **Títulos** | Título aleatório |
| **Pets** | Alimentar todos |
| **Trilha** | Copiar progresso |
| **Clicker** | Copiar status do núcleo |
| **Recompensas** | Copiar códigos ativos |
| **Notas** | Exportar todas `.md` |
| **Sons ambiente** | Silenciar tudo |
| **Som de teclado** | Estilo aleatório |
| **Calculadora** | Copiar histórico |
| **Caracteres** | Copiar favoritos · preview flutuante ao passar o mouse |
| **Título da página** | Copiar configuração · prévia ao vivo ao digitar |
| **Senhas** | Copiar última senha |
| **Portal Geekie** | Abrir em nova aba · zoom lembrado |
| **Google** | Abrir em nova aba · zoom lembrado |
| **Eventos** | Copiar evento do mês |
| **Dev Log** | Exportar Dev Log `.md` · resumo com copiar/baixar no atalho |

### 5. Outros ganhos de fluxo

- **Pomodoro:** `Espaço` inicia ou pausa o ciclo quando a aba está aberta e o foco não está em um campo.
- **Portais:** o zoom de Geekie e Google passa a ser salvo em `portalZoom` e reaplicado ao voltar para a aba.
- **Título da página:** o texto é pré-visualizado enquanto você digita, antes de aplicar.
- **Dev Log:** a aba recebeu **5 entradas v24.0.0** e o painel de `Ctrl+Shift+D` ganhou **Copiar resumo** e **Exportar .md**.
- **Recompensas:** cartões mostram energia, escudos e temas; o botão de copiar funciona em cada código.
- **Backup:** exportar/importar JSON, copiar estado, limpar domínios específicos e reset total protegido por dupla confirmação.
- **Auditoria:** até 80 ações administrativas ficam registradas com data, ação e detalhe.

---

## O que mudou na v23.0.0

### 1. Foguinho 3.0: baú diário, missões semanais e faixas novas

- **Baú diário** na aba Hoje: uma abertura por dia com **18–130 moedas**, **25–170 XP** e **16% de chance de escudo**. A recompensa cresce com a sequência; o cartão mostra o loot recebido e o botão vira “volta amanhã”.
- **Três missões semanais** sorteadas de um pool de oito (foco, flashcards, quiz, metas, cliques, check-ins e sessões), com progresso ao vivo e **resgate de XP + moedas**. A combinação é determinística pela semana e troca toda segunda-feira.
- **Duas faixas novas de foguinho**: **Fênix** (60 dias, **x1,7**) e **Imortal** (100 dias, **x2**), somadas a x1,1 / x1,2 / x1,35 / x1,5.
- **Contadores semanais** próprios (`weeklyStats`) para alimentar as missões da semana sem misturar com os contadores diários.
- **Níveis Ascendido (7.000 XP) e Lenda Eterna (9.000 XP)**: a cada três níveis, a subida também entrega **1 escudo de sequência**.
- **Comando `bau`** para abrir o baú e **`semana`** para ver as missões semanais.

### 2. Boosts de XP e moedas

- Dois consumíveis na Loja, por 15 minutos:
  - **Poção de foco** — 140 moedas · **x2 XP**.
  - **Ímã de moedas** — 110 moedas · **+50% moedas**.
- Comprar o mesmo boost de novo **estende** o tempo restante em vez de desperdiçar a compra.
- O ganho de XP e moedas passou por um multiplicador central: **foguinho + boost se somam** e o número flutuante mostra o multiplicador aplicado.
- **Pílulas na topbar** exibem os boosts ativos e os minutos restantes; somem sozinhas quando o tempo acaba.
- Comando novo: `boost xp` ou `boost moedas`.

### 3. Clicker 3.0

- **Doze melhorias** no total: GPU dedicada, cluster de estudos, IA local, data center orbital, núcleo quântico e singularidade se juntam às seis antigas.
- **Críticos**: 4% base (+2% por nível de Sorte carregada, +0,5% por prestígio, teto de 50%) multiplicam a energia do clique por **6**, com som e número flutuante próprios.
- **Núcleo dourado**: surge na órbita do núcleo, fica disponível por até 40s e, ao ser coletado, dá **x5 de produção por 20s** e **+15 a +60 moedas**.
- **Talentos de prestígio** (3 × 5 níveis, 1 núcleo por nível):
  - **Punho quântico** — +12% de energia por clique.
  - **Rede neural** — +12% de energia por segundo.
  - **Sorte carregada** — +2% de chance de crítico.
- **Marcos do núcleo**: 1.000, 10.000, 100.000, 1.000.000 e 10.000.000 de energia gerada, com moedas, XP e escudos.
- **Cinco faixas de troca** (50→5, 500→60, 2.500→350, 10.000→1.600 e 50.000→9.000) e **auto-troca sempre na melhor faixa disponível**.
- **Renda offline** de 10 minutos + 5 minutos por prestígio, até **2 horas**.
- O HUD não redesenha com a aba oculta e os números flutuantes ficam limitados a 10 elementos.

### 4. Novas features em todas as abas

| Aba | O que chegou na v23 |
| --- | --- |
| **Hoje** | Baú diário, missões semanais e cartão de resumo do foguinho |
| **Pomodoro** | Pausa longa e ciclos configuráveis, preset **60/10** e prévia de XP da sessão |
| **Metas** | Resumo (abertas, atrasadas, prioridade alta, feitas hoje) e botão para limpar concluídas |
| **Flashcards** | Importação em lote (`Pergunta | Resposta` por linha) e exportação do baralho em CSV |
| **Quiz** | Precisão geral e por matéria nos últimos 20 quizzes; responder com as teclas **1–4** |
| **Timer matérias** | Histórico das últimas sessões com matéria, duração e horário |
| **Planner** | Carga da semana (blocos, matérias, horas) e exportação da semana em `.md` |
| **Estatísticas** | Insights automáticos: média, melhor dia, constância, projeção mensal |
| **Diário** | Dias seguidos escrevendo, humor positivo e distribuição dos últimos 30 dias |
| **Chat IA** | Filtro de mensagens da conversa atual |
| **Comandos** | `bau`, `semana`, `boost` e `critico` (35 comandos no total) |
| **Loja** | Seção de boosts com status ativo e botão de estender |
| **Títulos** | Níveis Ascendido e Lenda Eterna (12 títulos) |
| **Pets** | Nível por XP (alimentar e sessões), +15% de renda por nível e 2 pets novos |
| **Trilha** | 5 marcos e 6 conquistas novas, mais as duas do estúdio de notas e as duas da Arena (15 marcos, 23 conquistas) |
| **Clicker** | 6 melhorias, críticos, núcleo dourado, talentos, marcos e mais trocas |
| **Recompensas** | Três códigos v23: `BAU23`, `SEMANA23` e `IMORTAL23` |
| **Notas** | Estatísticas de escrita (notas, palavras, tags e fixadas) |
| **Sons ambiente** | Camada **Café** e preset **Floresta** (6 camadas, 5 presets) |
| **Som de teclado** | Estilos **Thock** e **Clicky** (7 no total) |
| **Calculadora** | Botões **√**, **x²**, **π** e **±** |
| **Caracteres** | Contagem de símbolos visíveis e cópia de todos de uma vez |
| **Título da página** | Fontes **Georgia/Trebuchet** e 6 ícones novos (9 fontes, 22 ícones) |
| **Senhas** | Modo **PIN** (só números) e botão para limpar o histórico da sessão |
| **Portal Geekie** | Controle de **zoom** (−, +, 100%) |
| **Google** | Controle de **zoom** (−, +, 100%) |
| **Eventos** | Contagem para o próximo evento e progresso até o nível 2 |
| **Dev Log** | Sete entradas v23.0.0 documentando tudo |

### 5. Desempenho

- **Um único `AudioContext`** reaproveitado por beeps e sons de teclado — antes cada som criava um contexto novo e podia estourar o limite do navegador.
- **Iframes do Geekie e do Google só carregam quando a aba é aberta**, removendo duas conexões externas do boot.
- **Clicker** não redesenha o HUD com `document.hidden`; talentos e marcos só reconstroem o DOM quando a assinatura muda; floats limitados a 10.
- **Blocos v23 usam assinatura**: pílulas de boost, pulso do Pomodoro, metas, diário, notas e estatísticas só reescrevem o HTML quando algum valor muda.
- **Gravação** continua com debounce de 400 ms, flush ao sair/esconder e gravação periódica a cada 30 s.
- **Topbar coalescida** em `requestAnimationFrame`, buscas com debounce e animações pausadas com `body.tab-hidden`.

### 6. Dev Log e README

- A aba **Dev Log** recebeu **7 entradas v23.0.0** (foguinho, boosts, clicker, features de estudo, ferramentas, desempenho, interface e documentação), com filtro por tipo e busca.
- O painel **`Ctrl+Shift+D`** e o botão **Últimas 3** passam a exibir as novidades da v23.
- Este README foi reescrito com as tabelas de abas, comandos, códigos, atalhos, estado e estrutura atualizadas.

---

## O que mudou na v22.3.0

- **`Ctrl+B`** (Cmd+B no Mac) recolhe e expande a nav bar de qualquer aba, com tooltip, `aria-label` e toasts citando a combinação.
- A nav bar compacta fica em **76 px**, só com ícones, e mantém a aba ativa destacada; a preferência volta em `navCollapsed`.
- **`Ctrl+Shift+D`** abre as três últimas entradas do Dev Log em um painel flutuante com blur.
- Título da página, badges e cartão de novidades acompanham a versão.

## O que mudou na v22.0.0

- **Foguinho** com faixas de multiplicador, check-in progressivo, escudos de sequência e missões diárias.
- **Clicker 2.0** com combo, seis melhorias, compra x1/x10/máx, auto-troca, prestígio e renda offline.
- **Pomodoro** com presets 50/10 e 90/15; metas com busca/ordenação; flashcards reversos; combo no quiz; planner de −12 a +12 semanas; rascunhos no diário; duplicar notas; memória na calculadora; vento e Tempestade; teclado Retrô; temas Aurora e Sakura.
- **Desempenho**: gravação com debounce, topbar em `requestAnimationFrame`, HUD do clicker leve e render só da aba ativa.

---

## As 30 abas

Todas as 30 abas têm, no topo, uma **barra única** (v30) que reúne o radar contextual (v25), as duas ações (v26), a faixa de três indicadores (v28) e o plano recomendado (v29) — com o botão da próxima ação e o menu de ações secundárias.

| Aba | O que faz |
| --- | --- |
| **Arena** | Jogo de memória de quatro pads com sequência crescente, três vidas, três velocidades, recorde salvo, desafio do dia, ficha de desempenho e recompensas reais em moedas e XP |
| **Hoje** | Baú diário, missões do dia e da semana, painel Foguinho, meta de foco, metas, revisões, planner e atalhos |
| **Pomodoro** | Ciclos com presets 25/5, 50/10, 60/10 e 90/15, pausa longa e ciclos configuráveis, matéria, som, prévia de XP e `Espaço` para iniciar/pausar |
| **Metas** | Matéria, prioridade, prazo, busca, ordenação, filtros (incluindo atrasadas), resumo e limpeza de concluídas |
| **Flashcards** | Repetição espaçada (SM-2 simplificado), baralhos, modo reverso, fila embaralhada, importação em lote e CSV |
| **Quiz** | Banco por matéria, explicação por alternativa, modo 20s, combo de acertos, precisão por matéria e revisão de erros |
| **Timer matérias** | Cronômetro com pausa, matérias personalizadas, metas de minutos e histórico de sessões |
| **Planner** | Grade de 7 dias × 6 blocos, navegação de −12 a +12 semanas, cores por matéria, modelo, cópia e exportação `.md` |
| **Estatísticas** | Check-in, sequência, escudos, Foco hoje e Últimos 7 dias ao vivo, heatmap de 12 semanas, insights e CSV |
| **Diário** | Entrada por dia com rascunho automático, humor, busca, resumo de humor e exportação markdown |
| **Chat IA** | Tutor local com modos, matéria, resposta progressiva, ações por mensagem e filtro da conversa |
| **Comandos** | Terminal com 47 comandos, autocomplete, histórico e ajuda |
| **Loja** | **Vinte e cinco temas** com wallpaper e paleta de três cores, mini gráfico, favoritos, dois boosts consumíveis, preview completo e **cartão flutuante animado** |
| **Títulos** | Doze títulos por XP + **quatorze títulos de Rebirth**, filtro Rebirth, favoritos e **preview com origem, requisito e progresso** |
| **Pets** | Sete pets comuns + **quatorze pets de Rebirth**, adoção, energia, alimentação, nível, renda passiva com multiplicador, favoritos e **preview completo** |
| **Trilha** | Doze níveis, quinze marcos resgatáveis e vinte e três conquistas, com **preview de progresso e recompensas** |
| **Rebirth** | Quatorze ciclos, botão com confirmação, animação de foguete, multiplicador permanente, reset só de XP/moedas, coleção cósmica, conteúdo exclusivo e histórico |
| **Clicker** | Núcleo 3.0 com doze melhorias, combo, críticos, núcleo dourado, talentos, cinco trocas, marcos, prestígio e renda offline |
| **Recompensas** | **Quarenta e dois** códigos com status, expiração, histórico, cópia por cartão, **preview de prêmios**, energia de núcleo e códigos personalizados fora do catálogo público |
| **Notas** | Busca, tags, autosave, fixar, duplicar, contagem de palavras, estatísticas e exportação `.md`, mais o **estúdio v29**: seis presets de estudo, cinco fontes com tamanho ajustável, cinco temas de bloco, ficha da nota com sumário, meta diária de escrita e modo foco |
| **Sons ambiente** | Seis camadas (chuva, ruído, ondas, lareira, vento, café), cinco presets, volume geral e timer |
| **Som de teclado** | Sete estilos, volume e campo de teste |
| **Calculadora** | Teclado completo, memória M+/MR/MC, histórico persistido, √, x², π, ± e cópia |
| **Caracteres** | 400+ símbolos em 14 categorias, busca por código Unicode, favoritos, recentes, **preview flutuante ao passar o mouse/focar** e cópia em massa |
| **Título da página** | Texto com **prévia ao vivo**, nove fontes, 22 ícones e restauração |
| **Senhas** | Senhas, passphrase e PIN, entropia em bits, medidor, histórico e limpeza |
| **Portal Geekie** | Iframe do Geekie One, recarregar, nova aba, tela cheia e **zoom lembrado entre visitas** |
| **Google** | Google embutido, atalhos para Classroom, Drive, Docs e YouTube, e **zoom lembrado** |
| **Eventos** | Evento de cada mês, nível por foco, contagem para o próximo e recompensa em moedas |
| **Dev Log** | Histórico de versões com filtro, busca, botão **Últimas 3** (`Ctrl+Shift+D`), copiar resumo, exportar `.md` e radar com a última versão |

---

## Gamificação em números

### Faixas de foguinho

| Dias | Faixa | Multiplicador de XP |
| --- | --- | --- |
| 0–2 | Começando | x1 |
| 3–6 | Aquecendo | x1,1 |
| 7–13 | Em chamas | x1,2 |
| 14–29 | Fogueira | x1,35 |
| 30–59 | Inferno | x1,5 |
| 60–99 | Fênix | x1,7 |
| 100+ | Imortal | x2 |

### Níveis

| XP | Título |
| --- | --- |
| 0 | Novato |
| 100 | Estudante |
| 300 | Focado |
| 600 | Disciplinado |
| 1.000 | Estrategista |
| 1.500 | Mestre |
| 2.200 | Lenda |
| 3.000 | Geekie Supremo |
| 4.200 | Lenda Suprema |
| 5.600 | Mítico |
| 7.000 | Ascendido |
| 9.000 | Lenda Eterna |

Cada subida de nível rende **15 + nível × 10 moedas**; a cada três níveis, também **1 escudo**.

### Recompensas diárias

- **Check-in**: +12 a +40 XP e +4 a +14 moedas, com bônus em 7, 14, 30, 60 e 100 dias.
- **Baú**: 18–130 moedas, 25–170 XP e 16% de escudo (uma vez por dia).
- **Missões diárias**: 3 sorteadas de 13, com 10–45 XP e 3–14 moedas cada.
- **Missões semanais**: 3 sorteadas de 8, com 45–130 XP e 20–65 moedas cada.
- **Ganho passivo**: +1 XP a cada 5 s com o hub aberto e a renda do pet a cada 5 s.

---

## Comandos

Digite `ajuda` para listar, ou `ajuda <comando>` para detalhar. São **47 comandos**.

| Comando | O que faz |
| --- | --- |
| `ajuda [comando]` | Lista tudo ou detalha um comando |
| `ir <aba>` | Abre uma aba (`ir metas`, `ir devlog`) |
| `foco [min]` | Inicia o pomodoro (padrão 25) |
| `pausar` / `zerar` | Pausa ou zera o ciclo |
| `quiz <matéria>` | Começa um quiz da matéria |
| `tema <nome>` | Aplica um tema desbloqueado |
| `diario <texto>` | Salva a entrada de hoje |
| `nota <título> \| <texto>` | Cria uma nota |
| `meta <texto>` | Adiciona uma meta |
| `senha [tamanho]` | Gera e copia uma senha |
| `calc <expressão>` | Calcula uma expressão |
| `resgatar <código>` | Resgata um código |
| `xp` / `moedas` / `streak` | Mostra progresso, saldo e sequência |
| `foguinho` | Detalha faixa, multiplicador, escudos e quanto falta para a próxima faixa |
| `missoes` | Lista as missões diárias e o progresso |
| `semana` | Lista as missões semanais e o progresso |
| `bau` | Abre o baú diário |
| `boost [xp\|moedas]` | Lista boosts ativos ou compra um boost |
| `escudo` | Compra um escudo de sequência por 90 moedas |
| `clicker` | Abre o núcleo e mostra energia, produção, prestígio e cliques |
| `critico` | Mostra críticos, núcleo dourado, talentos e núcleos livres |
| `cards` | Quantos cards estão devidos |
| `devlog [fix\|feature\|style]` | Abre o Dev Log filtrado |
| `rebirth` | Abre o Rebirth e mostra ciclo, XP e multiplicador |
| `favoritos` | Abre a Loja no filtro de favoritos |
| `wallpaper` | Mostra o wallpaper e a paleta do tema equipado |
| `resumo` | Mostra o resumo da aba atual |
| `reliquias` | Lista tema, título e pet de cada ciclo de Rebirth |
| `plano` | Mostra o plano recomendado para a aba atual |
| `estudio` | Resume o estúdio de notas (meta, tema, fonte e presets) |
| `v28` | Resume as novidades da v28 |
| `zen` / `animacoes on\|off` | Modo Zen e preferência de movimento |
| `data` / `sobre` | Data/hora e informações da versão |
| `perfil` / `conquistas` | Resumo do perfil e conquistas |
| `exportar` | Baixa o progresso em JSON |
| `limpar` / `reset` | Limpa o terminal / apaga o progresso (com confirmação) |

## Códigos de recompensa

| Código | Recompensa | Expira em |
| --- | --- | --- |
| `BEMVINDO` | +15 moedas, +20 XP | 31/12/2026 |
| `GEEKIE2026` | +50 moedas, +100 XP | 31/12/2026 |
| `FOCOPRO` | +40 moedas, +60 XP e tema Neon | 31/01/2027 |
| `ENEM2026` | +30 moedas, +150 XP | 30/11/2026 |
| `DEVLOG5` | +25 moedas, +25 XP | 30/06/2027 |
| `HUBV195` | +100 moedas, +50 XP e tema Matrix | 31/12/2026 |
| `FOGUINHO22` | +80 moedas, +120 XP e 1 escudo de sequência | 31/12/2027 |
| `NUCLEO22` | +60 moedas, +80 XP | 30/06/2027 |
| `AURORA22` | +120 moedas, +100 XP e tema Aurora | 31/03/2027 |
| `BAU23` | +70 moedas, +90 XP | 31/12/2027 |
| `SEMANA23` | +90 moedas, +120 XP e 1 escudo | 31/12/2027 |
| `IMORTAL23` | +150 moedas, +200 XP e tema Galáxia | 30/06/2027 |
| `NEXUS24` | +180 moedas, +240 XP e 1 escudo | 31/12/2027 |
| `ORBITA24` | +200 moedas, +180 XP e 5.000 ⚡ | 31/12/2027 |
| `SINGULAR24` | +260 moedas, +320 XP e tema Brasa | 31/12/2027 |
| `MESTRE24` | +300 moedas, +400 XP e 1 escudo | 31/12/2027 |
| `SAKURA24` | +150 moedas, +220 XP e tema Sakura | 31/12/2027 |
| `ORION25` | +220 moedas, +280 XP e 1 escudo | 30/06/2028 |
| `PULSO25` | +240 moedas, +220 XP e 8.000 ⚡ | 30/06/2028 |
| `HELIX25` | +260 moedas, +300 XP e tema Oceano | 30/06/2028 |
| `QUASAR25` | +320 moedas, +360 XP e tema Candy | 30/06/2028 |
| `ECLIPSE25` | +400 moedas, +480 XP e 2 escudos | 30/06/2028 |
| `REBIRTH26` | +500 moedas, +600 XP e 1 escudo | 31/12/2028 |
| `FOGUETE26` | +450 moedas, +400 XP e 10.000 ⚡ | 31/12/2028 |
| `ORBITA26` | +380 moedas, +520 XP e 1 escudo | 31/12/2028 |
| `NEBULOSA26` | +600 moedas, +300 XP e 15.000 ⚡ | 31/12/2028 |
| `APOGEU26` | +700 moedas, +700 XP e 2 escudos | 31/12/2028 |
| `ECLIPSE27` | +650 moedas, +700 XP e 1 escudo | 30/06/2029 |
| `ANDROMEDA27` | +720 moedas, +540 XP e 18.000 ⚡ | 30/06/2029 |
| `LUNAR27` | +600 moedas, +420 XP e 12.000 ⚡ | 30/06/2029 |
| `HORIZONTE27` | +780 moedas, +640 XP, tema Aurora e 1 escudo | 30/06/2029 |
| `BIGBANG27` | +900 moedas, +900 XP e 2 escudos | 30/06/2029 |
| `VIALACTEA28` | +950 moedas, +850 XP e 22.000 ⚡ | 31/12/2029 |
| `MULTIVERSO28` | +1.100 moedas, +900 XP e 2 escudos | 31/12/2029 |
| `HIPER28` | +1.250 moedas, +1.000 XP e 30.000 ⚡ | 31/12/2029 |
| `COSMOS28` | +1.600 moedas, +1.400 XP e tema Pôr do Sol | 30/06/2030 |
| `ETERNO28` | +2.000 moedas, +2.000 XP e 3 escudos | 30/06/2030 |
| `ORION29` | +2.200 moedas, +2.100 XP e 40.000 ⚡ | 31/12/2030 |
| `MINHOCA29` | +2.400 moedas, +2.300 XP e 2 escudos | 31/12/2030 |
| `PROTO29` | +2.600 moedas, +2.500 XP e 55.000 ⚡ | 30/06/2031 |
| `ESTUDIO29` | +2.800 moedas, +2.700 XP, tema Galáxia e 1 escudo | 30/06/2031 |
| `SUPREMO29` | +3.500 moedas, +3.500 XP e 3 escudos | 31/12/2031 |

São **42 códigos públicos**. Um resgate por conta, sem diferenciar maiúsculas, com expiração validada na data local. Códigos personalizados criados na central **não aparecem nesta tabela nem no catálogo público**; só podem ser resgatados por quem souber o texto e são removíveis na seção **Códigos**.

## Atalhos

| Atalho | Ação |
| --- | --- |
| `Ctrl+K` / `Cmd+K` | Paleta de comandos e abas |
| `Ctrl+B` / `Cmd+B` | Recolher e expandir a nav bar (só ícones), de qualquer aba |
| `Ctrl+Shift+D` | Abre as 3 últimas entradas do Dev Log em um painel flutuante |
| `Ctrl+Shift+G` | Abre a aba Rebirth |
| `Ctrl+Shift+F` | Alterna o filtro de favoritos na Loja, Pets ou Títulos |
| `Alt+Z` | Modo Zen |
| `/` | Focar a busca de abas |
| `Espaço` / `1`–`4` | Virar e avaliar flashcards (na aba Flashcards) |
| `Espaço` | Iniciar ou pausar o Pomodoro (na aba Pomodoro, fora de campos e botões) |
| `Espaço` / `Enter` | Clicar no núcleo (na aba Clicker, fora de campos de texto) |
| `1`–`4` | Responder o quiz (na aba Quiz, durante uma partida) |
| `0`–`9`, `+ - * /`, `Enter` | Calculadora |
| `↑` / `↓`, `Tab` | Histórico e autocomplete no terminal |
| `Esc` | Fechar overlays |
| `Ctrl+S` | Salvar nota (no editor) |

## Dados, privacidade e migração

- Progresso em `localStorage`, chave **`geekieHubState_v22`** — a mesma das versões anteriores, para ninguém perder progresso.
- Campos novos da v23: `boosts`, `dailyChest`, `weeklyStats`, `weeklyClaims`, `subjectLog`, `petXp`, `chestsOpened`, `boostsBought`, `boostsUsed` e, dentro de `clicker`, `talents`, `milestones`, `goldUntil`, `goldNext`, `goldSeen` e `crits`.
- Campos novos da v24: `portalZoom`, `adminCodeHash`, `adminLog`, `customCodes` e `adminRailCollapsed`. O hash do código root é mesclado sem revelar o texto; a sessão administrativa usa `sessionStorage` (chave `geekieAdminArmed_v24`) e cai ao fechar a aba.
- Campos novos da v26: `rebirths`, `rebirthLog`, `rebirthBest` e `favs` (com `themes`, `pets`, `titles`). A migração normaliza os tipos e preserva o progresso anterior na mesma chave.
- Campos novos da v29: `notePrefs` (tema do bloco, fonte, tamanho e meta diária), `noteWords` (palavras escritas por dia), `notePresets`, `noteBlockThemes` e `v29Dismissed` (barra/plano dispensados por dia). `rebirths` é limitado a 0–14.

Campos novos da v30: `arena` guarda recorde, partidas, níveis concluídos, moedas ganhas, dificuldade e a data do último desafio do dia.
- A v25 não criou campos novos: os previews, o radar e as ações em lote usam os mesmos dados da v24, na mesma chave, sem migração destrutiva.
- **Migração automática**: o estado antigo é mesclado com os padrões; `geekieHubState_v20` e `geekieHubState_v194` continuam aceitos.
- O clicker guarda `lifetime`, `prestige`, `autoExchange`, `buyAmount`, `lastSeen`, `comboBest`, `exchanges`, `talents`, `milestones` e os campos do núcleo dourado.
- Contas locais em `geekieHubAccounts_v20` (hash simples — **não é segurança de produção**).
- A central administrativa é uma **trava de conveniência local**: o hash evita texto puro, mas qualquer pessoa com os arquivos pode inspecionar ou alterar o JavaScript. Para sigilo real, use autenticação de servidor.
- Gravação com debounce de 400 ms, flush ao sair/esconder a página e gravação periódica a cada 30 s.
- Sons são gerados por Web Audio no próprio navegador; nenhuma requisição de áudio.
- O tutor do chat é **local e offline** (heurísticas por modo/matéria), sem chave de API e sem enviar mensagens.
- `exportar` gera um JSON com todo o estado; `reset` apaga o progresso.
- O aviso “Novidades” aparece uma vez por versão (chave `geekieHubSeenVersion_v22`) e mostra até oito itens das entradas v26 do Dev Log.
- O Rebirth grava `rebirths`, `rebirthLog`, `rebirthBest` e o bônus de **+30% por ciclo**; o reset é intencional e afeta somente `xp` e `coins`. Se quiser guardar o XP antes, use `exportar` ou o backup da central.

## Estrutura do `script.js`

| Bloco | Conteúdo |
| --- | --- |
| 1–3 | Utilidades (com AudioContext compartilhado), estado com migração e metadados |
| 4–9 | Topbar/tema, navegação, login, tutorial, paleta, Hoje e Chat |
| 8-B | **Gamificação**: faixas de foguinho, escudos, check-in, missões diárias e painel |
| 10–16 | Notas, Pomodoro, Metas, Flashcards, Quiz, Timer matérias e Planner |
| 17–25 | Estatísticas, Diário, Loja, Títulos, Pets, Trilha, Clicker e áudio |
| 26–34 | Calculadora, Caracteres, Título, Eventos, Portais, Comandos, Recompensas, Dev Log e Senhas |
| 33-B / 33-C | Painel das últimas atualizações e nav bar compacta (`Ctrl+B`) |
| 34-B / 34-C | Motores de FX dos botões e das caixas de pesquisa |
| 35 | Bindings globais, render geral, novidades, loops passivos e boot |
| **36** | **Núcleo v23**: boosts, baú, missões semanais, render dos painéis (36-A) |
| **36-B** | **Clicker 3.0**: talentos, marcos, crítico, núcleo dourado e extras |
| **36-C** | **Pomodoro, Metas, Flashcards e Quiz** (painéis v23) |
| **36-D** | **Matérias, Planner, Stats, Diário, Notas, Chars e Eventos** |
| **36-E** | Injeção de UI, eventos delegados, hooks de render e ciclo de vida |
| **36-F** | **Senhas**: modo PIN e limpeza do histórico |
| **37-A–37-I** | **Central v24**: hash do código root, componentes, views das oito seções, roteador, abrir/fechar, foco, ações e formulários |
| **37-J** | **Preview flutuante** dos caracteres, com abertura, troca suave e fechamento por rolagem/clique |
| **37-K** | **Ações rápidas** das 28 abas, builders de texto e manipuladores |
| **37-L** | **Portais** com zoom persistido e wrapper de navegação v24 |
| **37-M** | **Bindings v24**: atalho `Ctrl+Shift+S`, gate do código, armadilha de foco, importação e Dev Log |
| **38-A** | **Previews v25** de temas, pets, títulos, marcos, conquistas e códigos: cartão flutuante, builders, posicionamento e fechamento |
| **38-B** | **Radar v25** das 28 abas: indicadores ao vivo, ações em lote, melhor troca, cópia e navegação contextual |
| **38-C** | **Ciclo v25**: injeção do radar, atalho de clique, atualização a cada 20 s e wrapper de navegação |
| **39-A** | **Favoritos v26**: persistência por tipo, corações, filtros e atualização do preview aberto |
| **39-B** | **Previews v26**: tema com wallpaper/paleta, pet com nível/renda por hora, título com origem e cards de Rebirth |
| **39-C** | **Rebirth**: tiers, requisitos, render da aba, reset seguro, log, confirmação e animação de lançamento |
| **39-D** | **Gráficos**: resumo do gráfico de foco, linha de meta e donut de matérias com a paleta do tema |
| **39-E** | **Segunda ação v26** de cada uma das 29 abas |
| **39-F** | **Atalhos, comandos e init v26**; wrapper do `renderStats`, da topbar e de `runV24Action` |
| **39-G–39-H** | Estilos de wallpaper, favoritos, cards, Rebirth, foguete, responsivo e movimento reduzido |
| **39-I** | **Coleção cósmica v27**, badge do multiplicador em todas as abas, comandos `ciclo`/`colecao` e init v27 |
| **40-A–40-D** | **v28**: métricas reais por aba, faixa de resumo com terceira ação, gráfico de foco com meta/média/valores, donut com total, comandos `resumo`/`reliquias`/`v28` e init v28 |
| **41-A** | **Estúdio de notas v29**: presets de estudo, fontes, tamanhos, temas de bloco, ficha, sumário, meta diária, modo foco, contagem de palavras escritas e wrappers de `renderNotes`/`saveNote` |
| **41-B** | **Plano por aba v29**: recomendação calculada nas 29 abas, dispensar por dia e ações |
| **41-C–41-D** | **Gráficos v29** (legenda de total/média/melhor dia/paleta), comandos `plano`/`estudio` e init v29 |
| **42-A** | **Barra única v30**: monta uma barra por aba, esconde as quatro camadas antigas, pinta leitura/plano/métricas/multiplicador, menu de ações secundárias e dispensar |
| **42-B** | **Arena v30**: motor de sequência, dificuldades, vidas, som, teclado, recompensas, desafio do dia, ficha, conquistas, comandos `arena`/`barra` e wrappers de `switchTab`/`paintTopbar` |

## Últimas atualizações

### v30.0.0 — Arena sináptica
Nova aba com jogo de memória de quatro pads, sequência crescente, três vidas, três velocidades, recorde salvo, desafio do dia e recompensas reais em moedas e XP.

### v30.0.0 — Quatro barras viram uma
Resumo v25, ação v26, métricas v28 e plano v29 agora vivem em uma barra única no topo de cada aba, com o menu ⋯ para as ações secundárias.

### v30.0.0 — Mobile reorganizado
Editor de notas antes da lista, barra única em três linhas, presets roláveis, campos do estúdio em colunas e pílulas da topbar quebrando linha em vez de cortar.

### v30.0.0 — Previews e progressão na Arena
Ficha com recorde, partidas, níveis concluídos, moedas ganhas e medalha, mais duas conquistas na Trilha e o atalho na aba Hoje.

### v30.0.0 — Temas novos conferidos
Cinturão de Órion, Buraco de Minhoca e Proto-Universo revisados em desktop e mobile, com Dev Log de 5 entradas e terminal em 47 comandos.

### v29.0.0 — Notas viram estúdio de escrita
Seis presets de estudo, cinco fontes, tamanho de 12 a 24 px, cinco temas de bloco, ficha da nota com sumário, meta diária de palavras e modo foco — tudo salvo na mesma chave, sem mudar a aparência do hub.

### v29.0.0 — Rebirth em quatorze ciclos
Órion (260.000 XP), Buraco de Minhoca (340.000 XP) e Proto-Universo (450.000 XP) entram na escada com tema, título e pet exclusivos. O multiplicador permanente chega a x5,2.

### v29.0.0 — Plano recomendado nas 29 abas
Cada aba mostra a próxima ação calculada do seu progresso, com botão para executar e opção de dispensar por hoje; comandos `plano` e `estudio` incluídos.

### v29.0.0 — Previews e gráficos mais completos
Padrão do wallpaper, última alimentação do pet, XP total, raridade do título e multiplicador do ciclo; legenda de total, média, melhor dia e paleta no gráfico.

### v29.0.0 — Cinco códigos novos
`ORION29`, `MINHOCA29`, `PROTO29`, `ESTUDIO29` e `SUPREMO29`; catálogo com 42 códigos públicos, sem liberar conteúdo de Rebirth.

### v28.0.0 — Rebirth em onze ciclos
Via Láctea (105.000 XP), Multiverso (145.000 XP) e Hiperespaço (200.000 XP) entram na escada, cada um com tema, título e pet exclusivos. O multiplicador permanente chega a x4,3.

### v28.0.0 — Previews de item com ficha completa
Tema com wallpaper, três cores, ciclo e mini gráfico; pet com renda real, próximo nível e XP restante; título com barra de progresso; Rebirth e campanhas com pacote e validade.

### v28.0.0 — Gráficos e interface de tema refeitos
Paleta de três cores nos 22 temas, linhas de meta e média no gráfico de foco, valores nas barras, total no centro do donut e wallpapers próprios nos cards da Loja.

### v28.0.0 — Resumo v28 e terceira ação nas 29 abas
Faixa com três indicadores ao vivo por aba e uma terceira ação contextual, além dos comandos `resumo`, `reliquias` e `v28`.

### v28.0.0 — Cinco códigos novos
`VIALACTEA28`, `MULTIVERSO28`, `HIPER28`, `COSMOS28` e `ETERNO28`; catálogo com 37 códigos públicos, sem liberar conteúdo de Rebirth.

### v27.0.0 — Três novos Rebirths
Eclipse (36.000 XP), Andrômeda (52.000 XP) e Big Bang (75.000 XP) entram na escada, cada um com um tema, um título e um pet exclusivos. O multiplicador permanente passa a chegar a x3,4.

### v27.0.0 — Coleção cósmica
Painel na aba Rebirth com o progresso de temas, títulos e pets exclusivos, o próximo pacote descrito em detalhe e o multiplicador de Rebirth visível no radar das 29 abas.

### v27.0.0 — Wallpapers Eclipse, Andrômeda e Big Bang
Três wallpapers em camadas (coroa de luz, braços de galáxia e raios primordiais) com paleta própria para gráficos, donut e cards da Loja.

### v27.0.0 — Cinco códigos novos
`ECLIPSE27`, `ANDROMEDA27`, `LUNAR27`, `HORIZONTE27` e `BIGBANG27`; catálogo com 32 códigos públicos, sem liberar conteúdo de Rebirth.

### v26.0.0 — Rebirth com foguete
Nova aba com cinco ciclos, requisito de XP, confirmação dupla, animação de foguete neon com constelação e nuvem, reset só de XP/moedas e histórico permanente. Cada ciclo soma +30% em XP e moedas.

### v26.0.0 — Cinco pacotes cósmicos
Faísca, Órbita, Quasar, Supernova e Singularidade liberam, cada um, um tema com wallpaper, um título exclusivo e um pet de renda alta. Conteúdo bloqueado até o renascimento certo e fora dos códigos.

### v26.0.0 — Favoritos e previews completos
Coração em temas, pets e títulos, filtro Favoritos nas três abas, favoritar pelo preview e informações novas: wallpaper, paleta, renda por hora, XP de pet, origem do título e bônus de Rebirth.

### v26.0.0 — Wallpapers e gráficos temáticos
16 wallpapers em camadas, paletas de gráfico por tema, resumo com média/meta/melhor dia, linha de meta e donut de distribuição por matéria.

### v26.0.0 — Segunda ação em todas as abas
Cada radar ganhou uma segunda ação contextual, além de atalhos `Ctrl+Shift+G`/`Ctrl+Shift+F` e três comandos novos.

### v26.0.0 — Cinco códigos novos
`REBIRTH26`, `FOGUETE26`, `ORBITA26`, `NEBULOSA26` e `APOGEU26`; catálogo com 27 códigos públicos, sem liberar conteúdo de Rebirth.

### v25.0.0 — Previews animados de itens
Cartões flutuantes para temas, pets, títulos, marcos, conquistas e códigos, com abertura em escala/desfoque, troca lateral, orbe animado, pet quicando, coroa com brilho e barras animadas.

### v25.0.0 — Cinco códigos novos
`ORION25`, `PULSO25`, `HELIX25`, `QUASAR25` e `ECLIPSE25`; catálogo com 22 códigos públicos, incluindo temas Oceano e Candy, energia e escudos.

### v25.0.0 — Radar ao vivo nas 28 abas
Indicador contextual com dados reais em cada aba e um botão que resolve a próxima tarefa, atualizado ao trocar de aba, depois de cada ação e a cada 20 segundos.

### v25.0.0 — Ações em lote e melhorias de fluxo
Metas atrasadas de uma vez, todos os marcos prontos, semana anterior duplicada, próximo tema/pet acessível, melhor título, melhor troca do núcleo, quiz relâmpago e retomada da última matéria.

### v25.0.0 — Interface e documentação
Radar pulsante, cartões de vidro com borda temática, responsivo e movimento reduzido; Dev Log com 5 entradas v25 e README atualizado.

### v24.0.0 — Central administrativa NEXUS
Central flutuante com blur, foco preso, oito seções em nav bar retrátil independente e abertura animada; acesso por código privado + `Ctrl+Shift+S`, com hash e sessão por aba.

### v24.0.0 — Cinco códigos novos
`NEXUS24`, `ORBITA24`, `SINGULAR24`, `MESTRE24` e `SAKURA24`; catálogo com 17 códigos públicos, cópia por cartão, energia de núcleo e códigos personalizados na central.

### v24.0.0 — Preview de caracteres
Cartão flutuante com glifo, nome, categoria, código Unicode e favorito; animação de abertura e transição suave ao deslizar para o caractere ao lado.

### v24.0.0 — Ações rápidas em todas as abas
Resumo do dia, foco de 5/10/50 min, exportações, reset de baralho, limpeza de chat, tema/título aleatórios, alimentar todos os pets, status do núcleo, portais e Dev Log.

### v24.0.0 — Melhorias de fluxo
`Espaço` no Pomodoro, zoom de portais lembrado, prévia ao vivo do título, copiar/exportar no atalho do Dev Log e backup/importação na central.

### v23.0.0 — Foguinho 3.0
Baú diário com até 130 moedas e 16% de escudo, três missões semanais, faixas Fênix (x1,7) e Imortal (x2) e níveis Ascendido/Lenda Eterna.

### v23.0.0 — Boosts de XP e moedas
Poção de foco (x2 XP) e Ímã de moedas (+50%) por 15 minutos, com pílulas na topbar, extensão de tempo e comando `boost`.

### v23.0.0 — Clicker 3.0
Doze melhorias, críticos de 4% a 50% com x6, núcleo dourado x5 por 20s, talentos de prestígio, cinco marcos, cinco trocas e renda offline de até 2h.

### v23.0.0 — Melhorias em todas as abas
Importação em lote e CSV nos flashcards, precisão por matéria no quiz, exportação do planner, insights nas estatísticas, humor no diário, filtro no chat, zoom nos portais e mais.

### v23.0.0 — Desempenho
AudioContext único, iframes sob demanda, HUD do clicker sem render oculto, renders com assinatura e floats limitados.

### v22.3.0 — Ctrl+B e nav bar compacta
Atalho de teclado para recolher/expandir a nav bar, tooltip com a combinação e preferência persistida.

### v22.1.0 — Painel das últimas atualizações
`Ctrl+Shift+D` abre as três últimas entradas do Dev Log em um cartão flutuante com blur e animação em cascata.

### v22.0.0 — Foguinho, missões e Clicker 2.0
Faixas de multiplicador, escudos, check-in progressivo, missões diárias, combo no clicker, prestígio e renda offline.

### v21.0.0 — Estatísticas completas e check-in
Check-in com recompensa, sequência, dias ativos, heatmap, foco de hoje ao vivo e CSV ampliado.

### v20.1.0 — Motor de FX nos botões
Spotlight, magnético, ripple, glow pulsante, borda gradiente, pulso no danger e borda desenhada no ghost.

## Limitações conhecidas

- O login é local e o hash de senha não é criptografia de produção; use como hub pessoal.
- Os iframes de Geekie e Google dependem de o site permitir embed; se bloquear, use **Nova aba**.
- O `zoom` dos portais usa a propriedade CSS `zoom`; em navegadores sem suporte ela é ignorada sem quebrar os atalhos.
- O histórico de senhas e o terminal ficam apenas na memória da aba.
- O tutor local não é um modelo de linguagem: ele estrutura o raciocínio, não substitui professor ou material didático.
- A renda offline do clicker vai de **10 minutos** a **2 horas** conforme o prestígio.
- A central administrativa é local: o hash do código e a sessão em `sessionStorage` não são autenticação de servidor. O código **não** é divulgado neste README; troque-o na seção **Segurança** e guarde-o fora do navegador.
- Códigos personalizados são aceitos pelo campo de resgate, mas não aparecem no catálogo público; se o texto for perdido, só a central (ou um backup) os recupera.
- O preview de caracteres depende de ponteiro/foco; em telas de toque ele não abre por hover (o toque continua copiando).
- Os previews de itens seguem o mesmo critério: abrem por hover, caneta ou foco de teclado; no toque, o toque executa a ação normal do cartão (equipar, comprar, alimentar, resgatar).
- As ações em lote (metas atrasadas, marcos prontos, melhor troca) usam as mesmas regras de XP, moedas e multiplicadores do hub e marcam cada item como concluído/resgatado, então não há recompensa duplicada.
- O combo do clicker exige cliques em até **900 ms**; acima disso o contador reinicia.
- Críticos usam sorteio local (`Math.random`), então a taxa de 4%–50% é probabilística, não garantida em janelas curtas.
- O baú diário usa sorteio local; a recompensa é sorteada na abertura e fica registrada no estado.
- O modo PIN gera apenas dígitos e tem entropia menor que uma senha completa; use para PINs, não para contas importantes.
- A borda gradiente girando (`@property --fx-angle`) degrada para borda estática em navegadores muito antigos; o resto dos efeitos continua funcionando.
- A nav bar compacta (só ícones) só existe em telas com mais de 1024px de largura; no mobile o menu continua sendo a gaveta e o `Ctrl+B` não tem efeito.
- As pílulas de boost ficam ocultas abaixo de 1220px para não espremer a topbar; os boosts continuam ativos.
- O Rebirth é **destrutivo para XP e moedas** por decisão de design: a confirmação dupla existe justamente para evitar clique acidental. Temas, pets, títulos, boosts, escudos, sequência e talentos são preservados.
- Os temas, títulos e pets de Rebirth não aparecem em códigos promocionais; a única forma de obtê-los é renascer no ciclo correspondente.
- A faixa de resumo v28 lê o estado a cada 20 s e a cada repintura da topbar; números que dependem do relógio (como o timer do Pomodoro) podem levar até 20 s para refletir uma mudança feita fora do hub.
- A linha de média e os valores das barras usam a mesma escala do gráfico (mínimo de 60 min); com semanas muito cheias, a meta e a média ficam próximas da base.
- O multiplicador de Rebirth é linear (+30% por ciclo, até +390% com os quatorze ciclos) e se soma multiplicativamente ao foguinho, aos boosts e aos talentos — por isso os números podem crescer rápido no fim da coleção.
- Wallpapers usam `background` em camadas e `color-mix`; navegadores muito antigos mostram apenas o gradiente base, sem quebrar o layout.
- A animação do foguete respeita `prefers-reduced-motion` e a preferência interna de movimento; nesse modo ela dura menos de 1,5 s e mantém o reset e o feedback.
- Favoritos ficam no `localStorage` (chave `geekieHubState_v22`); limpar os dados do navegador apaga a lista junto com o progresso.
- A meta diária de escrita só conta palavras **salvas** (autosave de 700 ms no editor); colar um texto enorme e sair antes do autosave pode não somar o total.
- Os temas de bloco, a fonte e o tamanho das Notas são preferências locais do editor: valem para todas as notas daquela conta, não por nota.
- O modo foco usa `Esc` para sair e não persiste entre recarregamentos, para não esconder a lista sem aviso.

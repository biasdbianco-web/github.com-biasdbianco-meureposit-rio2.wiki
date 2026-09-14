<html>
<body>
<!--StartFragment--><h2 dir="ltr">N1 – Atividade Alice 3 – Quadrinho Animado</h2>
<h3 dir="ltr">1. Apresentação</h3>
<p dir="ltr">Este projeto consiste em uma animação criada na ferramenta Alice 3, no formato de um quadrinho com uma pequena história, intitulada <strong>"A Corrida do Mar"</strong>. A atividade foi realizada individualmente por [seu nome].</p>
<h3 dir="ltr">2. Storyboard</h3>
<p dir="ltr"><strong>Cenário:</strong> fundo do oceano, decorado com esponjas marinhas.<br>
<strong>Personagens:</strong> Azul (peixe BlueTang), Arapaima (peixe) e Morsa (mamífero marinho).</p>
<div dir="ltr">
Quadro | Cena | Fala/Ação
-- | -- | --
1 | Azul, Arapaima e Morsa lado a lado no fundo do mar | Azul: "eu vou ganhar a corrida"
2 | Arapaima se vira para Azul | Arapaima: "claro que não! eu sou maior"
3 | Morsa entra na conversa | Morsa: "eu nado melhor"
4 | Os três se posicionam para a largada | Azul: "vamos ver então" → contagem regressiva 3 (Arapaima), 2 (Azul), 1 (Morsa)
5 | Corrida! Os três nadam ao mesmo tempo, cada um com um estilo de movimento diferente | Morsa rola e nada em zigue-zague; Arapaima dá giros; Azul nada reto e mais rápido
6 | Os três, ofegantes, refletem sobre a corrida | Azul: "não existe um jeito certo de se mover" / Arapaima: "cada animal tem seu próprio comportamento" / Morsa: "mesmo sendo diferentes, todos podem fazer a mesma coisa de maneiras diferentes"

</div>
<h3 dir="ltr">3. Planejamento da Implementação</h3>
<p dir="ltr"><strong>Cenário escolhido:</strong> uma corrida amistosa entre três animais marinhos, usada para representar visualmente que comportamentos diferentes (implementações) podem realizar a mesma ação.</p>
<p dir="ltr"><strong>Hierarquia de classes (herança):</strong></p>
<div><div role="group" aria-label="Código" tabindex="0"><div><div></div></div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;">Swimmer (classe base — nadador genérico)
 ├── Fish
 │    ├── BlueTang  (personagem "Azul")
 │    └── Arapaima
 └── MarineMammal
      └── Walrus    (personagem "Morsa")

Prop
 └── SeaSponge  (decoração de cenário)</code></pre></div></div></div>
<p dir="ltr"><strong>Objetos instanciados na cena:</strong> <code>u_azul</code> (BlueTang), <code>u_arapaima</code> (Arapaima), <code>u_walrus</code> (Walrus) e 24 objetos <code>SeaSponge</code> usados como cenário.</p>
<p dir="ltr"><strong>Principais métodos utilizados:</strong></p>
<ul dir="ltr">
<li><code>say(text, duration)</code> — falas dos personagens</li>
<li><code>move(direction, amount)</code> e <code>roll(direction, amount)</code> — movimento e rotação, com comportamento diferente por personagem</li>
<li>Bloco <code>doTogether { ... }</code> — executa os movimentos dos três animais em paralelo, simulando a corrida</li>
<li>Getters gerados automaticamente (<code>getAzul()</code>, <code>getArapaima()</code>, <code>getWalrus()</code>) — encapsulamento dos objetos da cena</li>
</ul>
<p dir="ltr"><strong>Fluxo da animação:</strong> apresentação dos personagens → disputa verbal → contagem regressiva → corrida simultânea → reflexão final (moral da história).</p>
<h3 dir="ltr">4. Distribuição de Responsabilidades</h3>
<p dir="ltr">Atividade realizada individualmente por Beatriz, responsável por todas as etapas: roteiro, storyboard, implementação no Alice 3 e gravação do vídeo explicativo.</p>
<h3 dir="ltr">5. Link do arquivo do projeto Alice</h3>
<p dir="ltr" https://drive.google.com/file/d/1kJkWFCO_GGgCanbFfNLEyRwpOo-UhD5x/view?usp=drive_link
</body> https://drive.google.com/file/d/1kJkWFCO_GGgCanbFfNLEyRwpOo-UhD5x/view?usp=drive_link
</html>
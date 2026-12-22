# Listas do Quack of Exile

Listas que o **Quack of Exile [QoE]** baixa quando você abre a aba que usa cada uma. O programa lê o arquivo daqui, guarda uma cópia no seu PC e, sem internet, usa a última cópia (ou a que veio junto com o programa).

Nada aqui é segredo: são só os dados que aparecem nas abas. Não coloque e-mail, senha nem nada pessoal.

## quackers.json: os Quackers

Os Quackers são os helpers cadastrados da aba **Ajuda da comunidade**. Cada um aparece com o cargo, os assuntos em que ajuda e um botão que copia um sussurro para colar no chat do jogo (o [QoE] nunca manda nada sozinho).

- `cargos`: os cargos, do mais alto (`ordem` 0) ao mais baixo. `cor` é a cor do selo do cargo na aba.
  - **PaTollosa**: criador do [QoE], define cargos e regras.
  - **Revisor**: revisa os cadastros e ajuda a cuidar da lista.
  - **Mentor**: ajuda há tempo, ensina com calma.
  - **Quacker**: helper cadastrado.
  - **Em teste**: entrou agora, ainda em avaliação.
- `quackers`: uma entrada por pessoa.
  - `nome`: personagem no jogo (é para ele que o sussurro vai).
  - `conta`: conta da GGG (Nome#1234).
  - `cargo`: o `id` de um cargo da lista acima.
  - `idiomas`, `horarios` (com o fuso, por exemplo "20h–23h, horário de Brasília").
  - `especialidades`: `craft`, `build`, `trade`, `campanha`, `endgame`, `filtro`, `novato`.
  - `selo`: a moeda ou o selo de cera do [QoE] que aparece no cartão.
  - `contato`: opcional (Discord, por exemplo).
  - `desde`: mês em que entrou (AAAA-MM).
  - `exemplo`: `true` só na entrada de exemplo.

## Como entrar na lista

1. No [QoE], aba **Ajuda da comunidade**, preencha **Meu cartão** e clique em **Copiar meu cartão**.
2. Mande o código para o PaTollosa ou um Revisor (Discord ou sussurro).
3. Eles revisam, dão o cargo e colocam aqui. Quem abrir a aba depois já vê você.

Mudanças nesta lista passam sempre por revisão: ninguém entra nem muda de cargo sozinho.

## emotes.json

Emotes das Notas do Quack of Exile. Cada entrada: `id` (escrito como `:id:` no texto), `nome`, `grupo` (`Currency` ou `Quack`), `imagem` (`item:Nome no jogo` para currency, imagem do poe.ninja; `pato:id` para as moedas do Quack, que vêm no programa) e `aliases` (outros jeitos de escrever). Nomes de itens em inglês, como no jogo.

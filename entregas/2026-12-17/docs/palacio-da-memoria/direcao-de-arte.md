# Royal Crown 2 — direção de arte

Fantasia medieval estilizada com personagens anime chibi, volumes 3D e pintura simplificada. A câmera elevada mostra o personagem inteiro, a arma, o terreno e o espaço de ataque ao mesmo tempo. O cavaleiro loiro é o primeiro teste de proporção, materiais e contraste. [Prancha do cavaleiro](../../personagens/cavaleiro/conceito-cavaleiro.png) · [Gameplay estudado](royal-crown-gameplay.md)

## Regras de linguagem visual

| Aspecto | Direção |
| --- | --- |
| Proporção | Usar cerca de 4 a 4,75 cabeças de altura como faixa inicial para heróis humanóides. Aumentar mãos, botas, armas e peças que descrevem a função. Referenciar a altura do cavaleiro para manter uma escala coerente entre heróis, baús, portas e vegetação. |
| Silhueta | Partir de uma massa dominante, uma peça de função e um acento. No cavaleiro, ombreiras e capa formam a massa, espada e escudo definem a função, a franja e as fitas turquesa identificam a figura de perto e de longe. Reservar espaços visíveis entre braço, tronco e equipamento sempre que a pose permitir. |
| Forma e linha | Concentrar volumes em poucas formas reconhecíveis. Usar curvas amplas na capa e no cabelo, planos marcados na armadura e bordas nítidas nos acessórios que participam do combate. Fazer o contorno com contraste de valores e sombras de contato. Linhas ilustradas são mais finas e localizadas em pálpebras, boca e divisão das mechas. |
| Pintura | Grandes manchas de tom, sombras direcionadas macias e bordas selecionadas. Deixar ornamentos maiores na parte superior do corpo e do escudo. Detalhes finos cabem nas pranchas e na câmera próxima. |
| Materiais | Aço frio com bordas mais claras. Latão quente nos aros, fivelas e acabamentos. Tecido fosco azulado e couro quente com pouca reflexão. Manter reflexos largos e controláveis para que equipamentos tenham leitura em movimento. |
| Rosto | Formato levemente arredondado, olhos amplos com pálpebras definidas e nariz e boca discretos. Organizar o cabelo em mechas grandes e assimétricas. Mostrar emoção principalmente nas sobrancelhas, pálpebras e boca para preservar a identidade quando a expressão muda. |
| Luz | Começar com luz principal oblíqua e suave, preenchimento frio leve e sombra de contato curta. Usar iluminação do cenário no corpo e nos equipamentos. O rosto ilustrado traz a própria pintura, com brilho estável. Ajustar o tom do colo e do pescoço para encontrar a cor do sprite na cena iluminada. |
| Câmera | Ortográfica elevada **35°** com azimute inicial de **45°** no modelo de referência. O ângulo de 35° vem do vídeo. O azimute é uma escolha do projeto para a prévia. Ajustar a escala ortográfica com o boneco, o alcance das habilidades e a área visível juntos. [Câmera no vídeo](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=398s) |

### Paleta inicial do cavaleiro

| Uso | Cor de referência |
| --- | --- |
| Aço | `#768694` com arestas `#C4CCD2` |
| Latão | `#B88A48` com sombra `#73512D` |
| Capa carvão | `#403236` |
| Tabardo azul | `#3D6484` |
| Faixas turquesa | `#328C91` |
| Esmalte do escudo | `#315A4D` |
| Cabelo | `#C28C49` com pontos de luz `#E9BC78` |
| Pele | `#EDBA92` com sombra quente `#BD7958` |

As cores são amostras de direção para o concept. Conferir a leitura com a iluminação final e sobre os fundos da arena.

## Arena, itens e efeitos

| Grupo | Aplicação no jogo |
| --- | --- |
| Povoado | Pedra cinza quente, madeira escura, telhas terracota e faixas de cor indicando entradas. Usar módulos simples de parede, viga, telhado e piso. Em áreas acessíveis, ocultar ou recortar coberturas quando encobrirem o personagem e o saque. |
| Mata e coleta | Verde oliva e musgo em massas amplas. Árvores, minério e plantas têm formas próprias e contorno distinguível. Deixar o chão mais quieto sob personagens, botões contextuais e marcações de alcance. |
| Ruínas e passagem | Pedra clara, corredores mais estreitos, bordas gastas e um acento de cor para objetivo ativo. Destacar passagens, área transitável e interrupções de rota com geometria antes da decoração. |
| Equipamentos e consumíveis | Silhueta e ícone próprios para arma, proteção, cura e materiais. Mostrar raridade na moldura e em um marcador adicional para que leitura por cor seja assistida por forma. Itens no chão usam brilho localizado com intensidade inferior à dos efeitos de combate. |
| Ataque e defesa | A preparação mostra a área ou direção. O impacto tem um acento curto. A guarda mostra o arco frontal. Efeitos do adversário mantêm leitura distinta dos do próprio jogador por borda, forma e timing. |
| Zona e revelação | Limite do círculo visível por linha contínua e padrão de pulso. Área de revelação usa contorno e preenchimento leve. Preservar os valores do chão para que ameaças, obstáculos e personagens continuem distinguíveis. |
| HUD e mapa | Painéis simples de tom escuro com ícones legíveis. Sinalizar alcance, tempo, incompatibilidade e item esgotado perto da decisão. Na vista de mapa, separar terreno, rotas, zona e objetivos em níveis de contraste. |

## Revisão da arte na câmera de jogo

1. Testar a silhueta do cavaleiro equipado em frente, perfil e costas. Começar com a figura reduzida a aproximadamente 120, 80 e 50 px de altura para comparar escalas de jogo e decidir o zoom na arena real.
2. Conferir a arma, a guarda, o rosto e a direção do corpo com fundo claro, escuro e vegetação. Repetir em repouso, corrida, ataque e defesa.
3. Conferir zona, telegráficos, saque e ícones ao mesmo tempo. Um jogador deve conseguir localizar a próxima decisão sem perder a direção de um ataque.
4. Aprovar as três vistas do conceito, o encaixe do pescoço, a paleta no cenário e as poses de combate antes de aplicar ornamentos e efeitos finais.

A [especificação de produção dos personagens](modelo-criacao-personagens.md) detalha os sprites, a orientação e a passagem para o jogo.

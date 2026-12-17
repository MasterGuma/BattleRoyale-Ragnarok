# Royal Crown 2 — modelo de criação de personagens

O fluxo de referência usa corpo e equipamentos 3D com o rosto e o cabelo desenhados em camadas 2D. A cena congela a elevação ortográfica em **35°** e monta a cabeça no pescoço. O plano de desenho acompanha a câmera. A direção do rosto em cada plano vem de um quadro escolhido pela orientação do corpo, por isso o perfil e a nuca aparecem conforme o personagem gira. [Rostos e cabelo no vídeo, 2:48](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=168s) · [Câmera, 6:38](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=398s) · [Montagem, 10:58](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=658s)

## Modelo de referência entregue

| Arquivo | Conteúdo |
| --- | --- |
| [Prancha de rostos do cavaleiro](../../personagens/modelo-rosto/prancha-rostos.png) | Na fileira superior, frente, três-quartos, perfil e costas. Embaixo, três expressões e estudo da divisão das camadas. A prancha serve como alvo visual de produção. |
| [Cena de integração](../../personagens/modelo-rosto/integracao-cavaleiro.blend) | Corpo e equipamentos 3D, pivô no pescoço, câmera de 35°, três planos de textura e atlas empacotados. Nos quadros **1–8** está a expressão neutra. **9–16** mostram o piscar e **17–24** o esforço. Cada quadro é uma pose de inspeção. |
| [Prévia integrada](../../personagens/modelo-rosto/previa-integracao.png) · [Oito direções](../../personagens/modelo-rosto/previa-direcoes.png) | Render equipado em três-quartos e comparação das oito direções na expressão neutra, da esquerda para a direita e de cima para baixo. |
| [Cabelo de trás](../../personagens/modelo-rosto/atlases/cabelo_tras.png) · [Rosto](../../personagens/modelo-rosto/atlases/rosto.png) · [Franja](../../personagens/modelo-rosto/atlases/franja.png) | Três PNGs RGBA com 8 direções e 3 expressões alinhadas. As camadas foram renderizadas a partir da geometria V0, usando a oclusão do modelo para separar as regiões visíveis. |
| [Contrato dos atlas](../../personagens/modelo-rosto/sprite-layout.json) · [Script de geração](../../personagens/modelo-rosto/gerar_modelo.py) | Ordem das células, coordenada do pescoço, dimensões, profundidade e ângulo da câmera. O script parte da cena Blender V0 do cavaleiro e gera o pacote. |

Criei a prancha com o gerador integrado de imagens, usando a [prancha anterior do cavaleiro](../../personagens/cavaleiro/conceito-cavaleiro.png) como referência. O pedido foi preservar o cabelo loiro assimétrico, olhos âmbar e formas anime, mostrar frente, três-quartos, perfil e costas, e desenhar neutro, piscar e esforço com o mesmo rosto. Também pedi uma decomposição em cabelo traseiro, rosto e franja. Os PNGs de integração são a prova técnica simplificada do encaixe. A arte final dos sprites deve receber o acabamento ilustrado da prancha e, para animar mechas independentemente, incluir preenchimento sob as áreas atualmente ocultas.

## Da ficha à montagem

| Etapa | Produção | Critério de aceite |
| --- | --- | --- |
| 1. Ficha de personagem | Definir função, três formas de silhueta, cor dominante, equipamento e acabamento. Criar pose equipada e vistas frontal, lateral e traseira. | A silhueta descreve a função em miniatura e as três vistas compartilham escala e proporções. [Conceito no vídeo, 1:36](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=96s) |
| 2. Corpo e encaixes | Modelar corpo, pescoço e acessórios. Separar capa, arma e escudo. Posicionar pivô de raiz nos pés, pivô do pescoço e encaixes das mãos. No cavaleiro, espada na mão direita e escudo no antebraço esquerdo. | Arma e escudo encaixam em repouso, corrida, ataque e guarda. O pescoço desaparece sob o rosto sem abrir borda na câmera de jogo. [Vistas, 3:58](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=238s) |
| 3. Construção do rosto | Desenhar o neutro primeiro. Travar linha dos olhos, nariz, orelha, queixo e pivô do pescoço por direção. Fazer piscar e esforço sobre a mesma vista. Usar a elevação de jogo nas oito direções. | Trocar expressão movimenta olhos, sobrancelhas e boca no mesmo crânio. A nuca permanece coerente e a assimetria do cabelo mantém o mesmo lado. [Expressões, 2:48](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=168s) |
| 4. Cabelo e profundidade | Colocar o volume de trás sob o contorno do rosto. Guardar a franja e as mechas que passam à frente da pele em um plano superior. Repetir a máscara por direção. Para movimento independente, desenhar uma margem sob a camada de cima. | As três partes usam a mesma tela e ponto de origem. Em perfil, o cabelo cobre a parte oculta da face. Em costas, os olhos e a boca somem. [Camadas, 3:34](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=214s) |
| 5. Rig e animações | Preparar repouso, corrida, ataque de uma mão, guarda, hit e eliminação. A cabeça usa a posição do osso do pescoço. O estado da animação escolhe a expressão, piscar é evento breve e esforço pode acompanhar o ataque. | Testar contato dos pés, arma atravessando a roupa, deslizamento do rosto no pescoço e transparência em câmera próxima e distante. [Rig, 10:58](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=658s) · [Correções, 13:18](https://www.youtube.com/watch?v=3LhJPAcUxgc&t=798s) |
| 6. Exportar e integrar | Exportar corpo, equipamento, rig e clipes em GLB. Entregar os atlas PNG e o manifesto da cabeça junto do asset. Aplicar as regras abaixo ao componente visual no jogo. | A mesma raiz pode receber outra cabeça com suas camadas, poses e pivô declarados. Validar a montagem sem o arquivo-fonte da arte aberto. |

## Contrato da cabeça em camadas

- **Canvas.** Cada célula do exemplo mede **192 × 192 px** e corresponde a **0,80 × 0,80 m** no mundo. O centro do encaixe do pescoço fica em **(96, 144)** a partir do canto superior esquerdo. O centro da célula fica 48 px acima do pivô. Usar a mesma proporção, tela e transformação nas três texturas. Manter borda transparente entre quadros.
- **Colunas.** Frente, frente em três-quartos esquerdo, perfil esquerdo, costas em três-quartos esquerdo, costas, costas em três-quartos direito, perfil direito e frente em três-quartos direito. Esquerda e direita são do personagem. Cada coluna representa 45° de variação entre a frente e a direção da câmera.
- **Linhas.** Neutro, piscar e esforço. As três texturas recebem o mesmo quadro no mesmo instante. Para futuras variações de expressão, trocar todas as camadas em conjunto ou replicar uma camada que seja idêntica.
- **Profundidade.** Trás, rosto e franja, com o mesmo pivô e planos separados por 1,5 mm no exemplo. O conjunto tem avanço de 0,30 m em direção à câmera para acomodar a gola da V0. Esse deslocamento altera a profundidade sem alterar o enquadramento ortográfico. Conferir por personagem, com o teste de profundidade do cenário ativo.
- **Cor.** PNG sRGB com alfa reto. O rosto tem cor própria e fica sem resposta à luz dinâmica. Tratar o pescoço de modo a casar com o rosto. Conferir franjas claras nas bordas sobre vegetação e fundos escuros. Preservar o RGB próximo às bordas e testar filtragem e mipmaps antes de adotar o atlas final.

## Integração no Godot

1. Usar `Camera3D` ortográfica inclinada 35° abaixo da horizontal, observando para o centro da arena. No Blender a frente local é `-Y` e o alto é `+Z`. Na cena Godot padronizar a raiz jogável com frente `-Z` e alto `+Y`, conferindo a rotação do asset importado no ponto de importação. [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html)
2. Obter a posição de mundo do pescoço a partir do esqueleto ou do encaixe do protótipo. O grupo visual usa a base da câmera e a posição do pescoço. A base girada do corpo continua disponível para selecionar o quadro. Aplicar o deslocamento de cada plano pela direção que aponta para a câmera.
3. Para câmera ortográfica, usar o eixo `+Z` da base da câmera como direção para a câmera, projetado no chão e expresso na base local da raiz do personagem. Calcular `ângulo = atan2(-dir_local.x, -dir_local.z)`. Escolher `coluna = posmod(round(ângulo / (PI / 4)), 8)`. Uma pequena faixa de tolerância junto às fronteiras pode evitar alternância rápida ao girar. O estado do personagem fornece a linha.
4. Montar três `Sprite3D` com `hframes = 8`, `vframes = 3`, `frame_coords = Vector2i(coluna, linha)` e `pixel_size = 0.80 / 192`. Com sprites centralizados, posicionar os centros 0,20 m para cima no eixo vertical da câmera em relação ao pescoço. Usar a inclinação completa da câmera no grupo, texturas sem luz dinâmica, prioridade coerente das três transparências e teste de profundidade ativo. [Sprite3D](https://docs.godotengine.org/en/stable/classes/class_sprite3d.html) · [Propriedades de profundidade e transparência](https://docs.godotengine.org/en/stable/classes/class_spritebase3d.html)
5. Fazer a primeira prova com câmera fixa, girando apenas o corpo pelas oito direções. Trocar os três estados faciais durante o teste. Depois conferir corrida e ataques ao lado de escadas, muros, telhados e ombreiras para ajustar a profundidade da cabeça. A cena Blender exemplifica a montagem. A integração no Godot é o próximo teste de runtime.

Para regenerar a referência na raiz do projeto com Blender 5.3, execute:

```powershell
blender -b personagens/cavaleiro/cavaleiro-v0.blend --gpu-backend opengl --python-exit-code 1 -P personagens/modelo-rosto/gerar_modelo.py
```

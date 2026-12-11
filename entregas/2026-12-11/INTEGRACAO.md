# Integração do Royal Crown 2 — 11 de dezembro de 2026

Esta é a primeira entrega da máquina secundária. Inclui o planejamento da alfa, o Palácio da Memória e as referências do primeiro personagem.

**Base:** a consulta ao GitHub retornou sem branches. Esta entrega inicial é material para importar na máquina principal e não tem SHA de desenvolvimento como base.

## Ordem de integração

1. Abra a branch de desenvolvimento na máquina principal e compare os caminhos do ZIP com o que já existe. Copie os arquivos novos e concilie manualmente qualquer arquivo que já tenha alterações.
2. Leia `docs/palacio-da-memoria/README.md` e `continuidade.md`. Preserve as decisões que já tenham sido registradas na máquina principal. As principais decisões desta entrega são a câmera ortográfica elevada a 35°, o olhar orientado pelo corpo, as três camadas da cabeça e o recorte de alfa documentado no roteiro.
3. Abra `personagens/cavaleiro/cavaleiro-v0.blend` no Blender 5.3 para ver a base 3D. Abra `personagens/modelo-rosto/integracao-cavaleiro.blend` para a montagem em camadas. Os três atlas estão empacotados na cena e também disponíveis como PNGs separados.
4. Na cena de integração, examine os quadros 1–8 para o neutro, 9–16 para o piscar e 17–24 para o esforço. Para recriar o pacote visual, rode o comando Blender no fim de `docs/palacio-da-memoria/modelo-criacao-personagens.md`, a partir da raiz do projeto.
5. Ao integrar no Godot, siga o pivô, a ordem de profundidade e o mapeamento de direções do `sprite-layout.json`. Teste rotação com câmera fixa, encaixe no pescoço e oclusão pelas peças da armadura antes de exportar para uma build.

## Verificações e pendências

O protótipo de referência foi validado no Blender com oito direções e três expressões. Nesta entrega, os caminhos locais da documentação e o conteúdo do ZIP são checados. O projeto Godot, o rig de jogo e o acabamento ilustrado dos sprites ainda estão pendentes. A referência bruta enviada no chat fica no workspace local. O pacote contém as pranchas produzidas para o projeto.

## Inventário de integração

Todos os arquivos abaixo são candidatos a adição na branch principal. A entrega inicial não propõe remoções ou renomeações.

- `docs/palacio-da-memoria/continuidade.md`
- `docs/palacio-da-memoria/direcao-de-arte.md`
- `docs/palacio-da-memoria/modelo-criacao-personagens.md`
- `docs/palacio-da-memoria/README.md`
- `docs/palacio-da-memoria/revisao-regras-e-itens.md`
- `docs/palacio-da-memoria/royal-crown-gameplay.md`
- `docs/palacio-da-memoria/royal-crown-wiki.md`
- `docs/pipeline-personagens.md`
- `docs/roteiro-dois-meses.md`
- `personagens/cavaleiro/cavaleiro-v0.blend`
- `personagens/cavaleiro/cavaleiro-v0.png`
- `personagens/cavaleiro/conceito-cavaleiro.png`
- `personagens/cavaleiro/gerar.py`
- `personagens/modelo-rosto/atlases/cabelo_tras.png`
- `personagens/modelo-rosto/atlases/franja.png`
- `personagens/modelo-rosto/atlases/rosto.png`
- `personagens/modelo-rosto/gerar_modelo.py`
- `personagens/modelo-rosto/integracao-cavaleiro.blend`
- `personagens/modelo-rosto/prancha-rostos.png`
- `personagens/modelo-rosto/previa-direcoes.png`
- `personagens/modelo-rosto/previa-integracao.png`
- `personagens/modelo-rosto/sprite-layout.json`

# Royal Crown 2 — revisão de regras e itens

**Status:** proposta para revisão. Baseada nas [regras documentadas](royal-crown-wiki.md) e nas [interações observadas](royal-crown-gameplay.md). O objetivo é que cada rota ofereça uma forma de se preparar para o próximo confronto, e que a zona limite quanto tempo se pode dedicar a isso.

## Regras iniciais de partida

1. **Entrar e escolher uma rota.** Começar com pontos de entrada distribuídos numa arena pequena para testar o primeiro saque. Um povoado favorece equipamento imediato. A mata tem coleta e inimigos comuns. Uma passagem exposta oferece atalho e disputa por recursos.
2. **Ficar apto para lutar.** O cavaleiro começa com ataque, guarda direcional e uma habilidade de avanço curto. Espada e escudo fazem parte da silhueta dele. Equipamentos encontrados ajustam atributos e efeitos. A cabeça e o corpo giram para a frente da ação.
3. **Ganhar força dentro da partida.** Equipamento vem de baús e encontros. Matar criaturas gera experiência. Materiais permitem preparar curas, utilidades e melhorar peças. A primeira melhoria fica ao alcance de uma rota normal.
4. **Tomar decisões sob pressão da zona.** O mapa avisa a próxima área segura e mostra o tempo até o avanço. Fora da área, o personagem sofre dano em pulsos. O último sobrevivente vence. A velocidade do campo e o dano serão ajustados após testar rotas.
5. **Disputar um objetivo voluntário.** No protótipo, um guardião de ruína desperta no meio da partida e é sinalizado no mapa. A recompensa proposta é um material para uma melhoria final e saque no próprio local. A zona continua avançando durante o combate.

## Interações para validar

| Ação | Regra proposta | Comportamento a testar |
| --- | --- | --- |
| Abrir baú | Interagir de perto inicia uma ação curta com progresso visível. Ao abrir, a lista de proximidade exibe as peças e quantidades disponíveis. | Sair do alcance ou receber dano cancela a abertura. Um baú aberto pode ser abordado por mais de um jogador. |
| Recolher | Coletar um item por seleção. A ação em lote recolhe o que cabe em uma ordem definida. Material igual acumula na mesma pilha dentro do limite. | O primeiro pedido válido recebe o item. O restante fica no chão. Feedback de bolsa cheia ou item já retirado. |
| Equipar, trocar e largar | Espaços iniciais de arma, proteção, adorno e um modificador passivo. Comparar os atributos antes de confirmar a troca. | Se a bolsa estiver cheia, pedir confirmação antes de largar a peça substituída. Recalcular os atributos uma única vez por troca concluída. |
| Coletar materiais | Trabalhar um nó de planta, madeira ou minério custa tempo. O nó esgota uma carga quando a interação termina. | Ação interrompida deixa a carga e a bolsa intactas. Mostrar quando o nó estiver esgotado. |
| Fabricar e melhorar | A receita mostra materiais disponíveis e faltantes, resultado e efeito. Melhorar preserva o tipo da peça e consome a peça-base e os ingredientes juntos. | Validar espaço, custo e peça-base no momento da conclusão. Uma ação incompleta preserva os materiais. Definir durante o teste se a melhoria pode ocorrer em movimento ou exige estação. |
| Usar consumível | Um acesso rápido para cura e outro para utilidade no primeiro protótipo. Exibir alcance, tempo de preparo e recarga se houver. | Consumir a carga ao concluir a ação válida. Cura pode ser interrompida antes de começar a agir. Uma utilidade de visão só é gasta se o ponto for válido. |
| Ocultar e revelar | Vegetação alta oculta inimigos à distância. Proximidade e uma utilidade de reconhecimento podem revelá-los. | Deixar o estado de ocultação legível para quem está dentro. Testar disparo de dentro do arbusto, entrada de terceiros e comportamento simultâneo. |
| Vencer o guardião | O guardião cai, a recompensa aparece no terreno e segue a regra normal de recolhimento. | Terceiros podem disputar a recompensa. Um jogador que iniciou o encontro deve conseguir abandoná-lo sem impedir o progresso da partida. |

## Um conjunto pequeno para testar

| Item de protótipo | Origem proposta | Efeito que precisa ser verificável |
| --- | --- | --- |
| Espada de patrulha | Arma-base de baú | Aumenta o dano do ataque do cavaleiro. Aceita uma melhoria com ferro e madeira. |
| Placa reforçada | Equipamento de baú | Melhora a proteção física. Permite medir o valor defensivo em relação a uma troca ofensiva. |
| Bálsamo de campo | Fabricação com ervas | Recupera vida em etapas. Testa a janela de interrupção e a disputa por cobertura. |
| Lamparina de vigia | Utilidade fabricável com resina e metal | Revela uma área por tempo limitado. Permite testar o custo de preparar reconhecimento antes da luta. |
| Selo de guarda | Modificador passivo encontrado no campo | Recompensa uma defesa bem-sucedida com um bônus temporário para o golpe seguinte. Permite comparar passiva condicional com bônus fixo. |
| Núcleo da ruína | Recompensa do guardião | Permite escolher uma melhoria final ofensiva ou defensiva. Dá motivo para contestar o guardião e preservar a escolha posterior. |

## Ordem da revisão

1. **Saque e inventário.** Decidir recolhimento manual e em lote, substituição com bolsa cheia e quantidade de espaços rápidos.
2. **Fabricação.** Comparar fabricação portátil de utilidades com melhorias em estação. Medir quantos desvios e quanto tempo uma melhoria exige.
3. **Combate e exploração.** Calibrar a guarda do cavaleiro, interrupção de cura, leitura de ataques, alcance da visão e ocultação.
4. **Objetivos e zona.** Verificar se dá para vencer por rotas diferentes e se o guardião cria encontros sem concentrar toda a vantagem num único ponto.

O primeiro teste completo passa por abrir um baú, equipar uma peça, coletar um recurso, fabricar ou melhorar um item, sobreviver a uma luta e entrar na zona final. Testar também uma tentativa com bolsa lotada e uma disputa pelo mesmo saque. O mapa definitivo, tamanho das partidas, regras de equipe, duração dos efeitos e números dos atributos ficam para revisão após esse teste.

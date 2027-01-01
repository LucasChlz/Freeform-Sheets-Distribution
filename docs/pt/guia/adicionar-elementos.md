# Adicionar elementos na ficha do sistema

Sua mesa usa sanidade, sorte, corrupção ou alguma regra que a ficha do sistema não tem onde anotar? Adicione na ficha que você já usa. Você copia um bloco dela, põe a cópia onde quiser e escolhe o que ela mostra. Como a cópia pega o visual da própria ficha, parece que sempre esteve ali.

![A ficha do D&D 5e com três elementos adicionados: Sanidade junto dos atributos, uma barra de Sorte abaixo dos dados de vida e uma caixa de Anotações da sessão](/img/pt/add-dnd5e-result.webp)

*Nesta ficha, **SAN**, **Sorte** e **Anotações da sessão** são elementos adicionados. Todo o resto é a própria ficha do D&D 5e, que aparece em inglês porque o sistema não traz tradução para o português.*

Funciona nas fichas do [D&D 5e](#d-d-5e), do [Pathfinder 2e](#pathfinder-2e), do [Daggerheart](#daggerheart) e do [FateX](#fatex), e cada uma tem um passo a passo mais abaixo. As [versões testadas](#versoes-testadas) estão no fim da página.

::: info Como funciona por baixo
Nada da ficha do sistema é substituído, e o módulo não traz uma cópia pronta dela. O elemento adicionado lê o visual do bloco que ele copia cada vez que a ficha é desenhada. Assim, quando uma atualização muda o visual do sistema, os seus elementos mudam junto. O que você escreve neles fica guardado no personagem pelo Sheet Tailor, separado dos dados do sistema.
:::

## Passo a passo

As imagens são do D&D 5e. Os passos são os mesmos em todas as fichas.

![Tudo em meio minuto: o Carisma é copiado, arrastado para antes da Força, vira SAN e recebe os valores](/media/18-add-elements-dnd5e.gif)

*O vídeo usa o Foundry em inglês. As imagens abaixo mostram cada passo em português.*

### 1. Escolha o bloco para copiar

1. Abra o personagem e clique em **Personalizar ficha** (no D&D 5e e no Daggerheart, fica no menu do topo da janela, no botão de três pontos).
2. Em **Elementos adicionados**, clique em **Adicionar elemento**.
3. Passe o mouse sobre a ficha. O bloco que será copiado fica destacado. Clique no que mais se parece com o que você quer: aqui, o atributo Carisma (CHA).

![O cursor sobre o atributo Carisma, que fica destacado, e o personalizador pedindo o bloco para copiar](/img/pt/add-dnd5e-pick.webp)

Para copiar um bloco de outra aba da ficha, clique em **Usar a ficha**, abra a aba, volte para **Selecionar e mover** e clique no bloco. <kbd>Esc</kbd> ou **Cancelar** desiste.

### 2. Arraste até o lugar

A cópia aparece ao lado do original. Arraste: uma linha laranja mostra onde ela vai ficar.

![A cópia sendo arrastada, com uma linha laranja antes da Força](/img/pt/add-dnd5e-drag.webp)

Para levar a outra aba, clique em **Mover para outro lugar**, depois em **Usar a ficha**, abra a aba, volte para **Selecionar e mover** e clique onde ela vai ficar.

### 3. Escolha o que ele mostra

Os números da cópia já vêm como valores para preencher. Falta o nome:

1. Em **Nome**, escreva como chamar este elemento na lista.
2. Clique no rótulo da cópia, na ficha, ou escolha-o em **O que ele mostra**.
3. Escreva o texto novo. Aqui, **SAN**.

![O elemento Sanidade selecionado, com as partes dele no painel: o texto SAN e dois valores](/img/pt/add-dnd5e-fill.webp)

Cada parte do bloco pode mostrar uma coisa diferente. Veja [O que cada parte pode mostrar](#o-que-cada-parte-pode-mostrar).

### 4. Alargue a janela, se precisar

Se o elemento não couber, o painel diz quantos pixels faltam. Clique em **Alargar a janela**: a largura nova fica salva com a personalização.

![O aviso de que a janela está estreita, com o botão Alargar a janela](/img/pt/add-dnd5e-narrow.webp)

### 5. Salve e use

Clique em **Salvar personalização** e feche o personalizador. Agora é só escrever no elemento, como em qualquer campo da ficha. Todos que abrem a ficha do personagem veem o elemento, e só quem pode editar o personagem muda os valores.

## O que cada parte pode mostrar

Selecione um elemento e depois uma parte dele, na ficha ou na lista de **O que ele mostra**.

| Opção | O que faz |
| --- | --- |
| **O mesmo que o original** | Mostra o que o bloco original mostra, e acompanha as mudanças dele. |
| **Um texto** | Um texto fixo, como o nome do elemento. |
| **Um valor para preencher** | Um campo para escrever: **Número**, **Uma linha** ou **Várias linhas**. Uma caixa de marcar continua sendo caixa de marcar. |
| **Uma barra que enche** | Para barras: escolha quais valores do elemento são o valor atual e o máximo. |
| **Nada (removida)** | Tira essa parte da cópia. |

Em **Vinculado a**, cada valor para preencher tem duas opções:

- **Valor personalizado**: guardado pelo Sheet Tailor neste personagem, com o nome que está em **Chave**. Dois elementos com a mesma chave mostram o mesmo valor, por exemplo em duas abas.
- **Dados do personagem**: um valor que o sistema já tem, pelo caminho dele, como `system.attributes.hp.value`. Valores que o sistema calcula aparecem só para leitura. Veja [Vínculos com os dados](/pt/guia/vinculos).

## Ideias para começar

### Um recurso com barra

Copie uma barra, como a dos **dados de vida** (*Hit Dice*). A cópia já vem pronta: escreva o valor atual e o máximo, e a barra enche sozinha. É só trocar o nome.

![A barra de Sorte selecionada: a parte da barra acompanha o Valor 1 e o Valor 2 do elemento](/img/pt/add-dnd5e-bar.webp)

### Uma caixa de anotações

Copie uma caixa com título e lista, como a de **ferramentas** (*Tools*). A lista vira um campo de **Várias linhas**. Troque o título e, se não quiser o ícone, ponha **Nada (removida)** nele.

![A caixa Anotações da sessão selecionada, com a lista transformada em campo de várias linhas](/img/pt/add-dnd5e-notes.webp)

### Um bloco que rola dados

Em **Ao clicar**, escolha o que acontece quando alguém clica no elemento:

- **Faz uma rolagem do sistema**: um teste, uma salvaguarda, uma perícia e assim por diante, com a janela e a mensagem do próprio sistema. No D&D 5e, no Pathfinder 2e, no Daggerheart e no FateX.
- **Rola uma fórmula**: por exemplo `1d20 + 2`.
- **Usa um item**: uma arma, uma magia ou uma habilidade do personagem.

Aqui, uma cópia da Percepção fica na aba de efeitos e rola Percepção:

![A aba de efeitos da ficha do D&D 5e com uma linha de Percepção abaixo das condições, que faz uma rolagem do sistema](/img/pt/add-dnd5e-roll.webp)

### Uma caixa de marcar

Copie uma caixa de marcar, como a de estresse do FateX. A cópia tem a própria marca, que não mexe na original.

![Uma quarta caixa ao lado das caixas de estresse físico da ficha do FateX, com o número trocado para 4](/img/pt/add-fatex-check.webp)

## Em cada sistema

### D&D 5e

É o exemplo do [passo a passo](#passo-a-passo) acima. Bons blocos para copiar:

| Para adicionar | Copie |
| --- | --- |
| Um valor com modificador (Sanidade, Honra) | Um atributo |
| Um recurso com máximo (Sorte, Corrupção) | A barra de **dados de vida** (*Hit Dice*) |
| Uma caixa de texto (anotações, regras da mesa) | A caixa de **ferramentas** (*Tools*) |
| Um atalho para uma rolagem | Uma perícia |

### Pathfinder 2e

**Personalizar ficha** fica no topo da janela da ficha.

**1.** Clique em **Adicionar elemento** e clique num atributo, como a Força (**Str**).

![O atributo Força da ficha do Pathfinder 2e destacado, para ser copiado](/img/pt/add-pf2e-pick.webp)

**2.** Arraste a cópia até o fim da fileira, depois do Carisma (**Cha**). A ficha põe seis atributos em cada linha, então o sétimo começa a linha de baixo.

![A cópia sendo arrastada para a direita do Carisma, com uma linha laranja](/img/pt/add-pf2e-drag.webp)

**3.** Clique no nome curto e escreva **San**. Depois clique no nome comprido, embaixo da caixa, escolha **Um texto** e escreva **Sanidade**.

![O elemento Sanidade selecionado, com os dois textos e o valor no painel](/img/pt/add-pf2e-fill.webp)

**4.** Salve. Neste exemplo, a **Sorte** é uma cópia da caixa de PV máximos (*Max HP*) da barra lateral, e as **Anotações da sessão**, uma cópia dos idiomas (*Languages*).

![A ficha do Pathfinder 2e com Sanidade, Sorte e Anotações da sessão](/img/pt/add-pf2e-result.webp)

### Daggerheart

**Personalizar ficha** fica no menu de três pontos do topo da janela.

**1.** Clique em **Adicionar elemento** e clique num atributo, como o Conhecimento (*Knowledge*).

![O atributo Conhecimento da ficha do Daggerheart destacado, para ser copiado](/img/pt/add-daggerheart-pick.webp)

**2.** Arraste a cópia para onde quiser na fileira de atributos. Aqui, antes da Agilidade (*Agility*).

![A cópia sendo arrastada para a esquerda da Agilidade, com uma linha laranja](/img/pt/add-daggerheart-drag.webp)

**3.** Clique no nome e escreva **Sanidade**. Sete atributos não cabem na janela padrão, então clique em **Alargar a janela** quando o aviso aparecer.

![O elemento Sanidade selecionado, numa janela mais larga](/img/pt/add-daggerheart-fill.webp)

**4.** Salve. A **Sorte**, abaixo dos espaços de armadura (*Armor Slots*), é uma cópia da caixa de proficiência (*Proficiency*).

![A ficha do Daggerheart com Sanidade e Sorte](/img/pt/add-daggerheart-result.webp)

### FateX

**Personalizar ficha** fica no topo da janela da ficha.

**1.** Clique em **Adicionar elemento** e clique numa perícia, como **Athletics**.

![A perícia Athletics da ficha do FateX destacada, para ser copiada](/img/pt/add-fatex-pick.webp)

**2.** Arraste a cópia para onde quiser na lista. Aqui, acima de **Lore**.

![A cópia sendo arrastada para cima de Lore, com uma linha laranja](/img/pt/add-fatex-drag.webp)

**3.** Clique no nome e escreva **Sanidade**. Os botões que uma perícia tem na ficha já vêm removidos da cópia.

![O elemento Sanidade selecionado, com o texto, o valor e os botões removidos](/img/pt/add-fatex-fill.webp)

**4.** Salve. A **Sorte**, no cabeçalho, é uma cópia dos **Pontos de Destino**, e as **Anotações da sessão**, uma cópia da caixa de **Consequência**.

![A ficha do FateX com Sanidade, Sorte e Anotações da sessão](/img/pt/add-fatex-result.webp)

## Mudar, duplicar ou remover

Clique no elemento, na ficha, ou no nome dele em **Elementos adicionados**:

- **Mover para outro lugar**, ou arrastar, leva o elemento para outro canto.
- **O botão de cópia** duplica o elemento, com valores próprios.
- **O botão da lixeira** ou <kbd>Delete</kbd> remove. <kbd>Ctrl</kbd>+<kbd>Z</kbd> traz de volta.
- **Copiado de** mostra os blocos maiores em volta do bloco copiado: clique em um para copiar ele no lugar.
- **Posição** e **Estilo** funcionam como em qualquer bloco da ficha. Veja [Personalizar ficha](/pt/guia/personalizar-a-ficha#mover-e-mudar-o-tamanho).

::: tip Trocar um bloco da ficha
Adicione o seu elemento, selecione o bloco original e ligue **Escondido**. A cópia não some com ele.
:::

## Passar para a mesa inteira

Os elementos adicionados fazem parte da personalização. Quando o Mestre usa **Salvar como modelo para todos**, cada jogador pode aplicar o modelo e recebe os mesmos elementos, com valores próprios. **Exportar personalização** também leva os elementos. Veja [Modelos e compartilhamento](/pt/guia/personalizar-a-ficha#modelos-e-compartilhamento).

## Versões testadas

Testei adicionar elementos com estas versões:

| Sistema | Foundry 13.351 | Foundry 14.369 |
| --- | --- | --- |
| D&D 5e | 5.3.3 | 6.0.6 |
| Pathfinder 2e | 7.12.2 | 8.6.0 |
| Daggerheart | 1.9.14 | 2.10.11 |
| FateX | 1.5.4 | 1.5.4 |

Com outro sistema, ou outra versão destes, você ainda pode adicionar elementos, e o personalizador avisa que aquela versão não foi testada. Confira o resultado antes de salvar.

## Bom saber

- **Os valores são seus, não do sistema.** Uma Sanidade que você adiciona não entra nas regras do sistema, e as outras rolagens não usam esse valor.
- **Quando o bloco copiado não está na ficha** (um item que sumiu, uma parte que o sistema não mostra mais), o elemento não aparece, mas não se perde: o painel marca o elemento, e ele volta junto com o bloco. Em **Copiado de** você pode escolher outro.
- **O Tidy 5e Sheets** também funciona, a partir da versão 0.8.1 do Sheet Tailor: testado com o Tidy 13.10.5 no Foundry 13 (clássica e Quadrone) e o 14.1.2 no Foundry 14 (Quadrone). Na ficha clássica, uma cópia do bloco de idiomas e proficiências pode mostrar a linha errada enquanto a ficha está destravada para edição; ela volta ao normal quando você trava a ficha.
- **Fichas em janela separada** mantêm os elementos adicionados: testado com o módulo PopOut! no Foundry 13 (D&D 5e, Tidy e FateX) e com o **Detach Window** do Foundry 14 (D&D 5e, Tidy e Daggerheart).
- **Voltar para a versão 0.7:** ela não conhece os elementos adicionados. Eles não aparecem lá, e salvar uma personalização nela remove os elementos.

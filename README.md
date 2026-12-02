# Meu Kit de IA

Desafio de Projeto da [DIO](https://dio.me): monte o seu kit de IA para o dia a dia e delegue uma tarefa real, com você no comando.

O kit foi criado pelo Expert Bruno Lima com os prompts, templates, checklists e skills usados nas Aulas. Ele não é uma apostila: abra a pasta que resolve o seu problema, copie o modelo, adapte e use.

**Copie → adapte → teste → confira → melhore**

## Como Fazer o Desafio

Você não precisa instalar nada nem saber programar. Tudo acontece no navegador.

1. Clique em **Use this template**, depois em **Create a new repository**. Dê um nome simples, como `meu-kit-de-ia`, deixe **Public** e confirme.
2. Siga os passos abaixo com uma tarefa real da sua semana.
3. Preencha a seção [Minha Entrega](#minha-entrega) da sua cópia e entregue o link dela na DIO.

## Os Passos

1. **Escolha uma tarefa real.** Comece pelo trabalho que se repete na sua semana, como preparar uma reunião ou montar um relatório, e não pela ferramenta.
2. **Pegue um modelo.** Abra a pasta do kit que combina com a sua tarefa. Cada modelo tem um botão de copiar no canto.
3. **Adapte.** Troque o que está entre colchetes pelo seu contexto, objetivo, dados, limites e formato.
4. **Teste.** A primeira resposta é um ponto de partida. Ajuste até funcionar para a sua realidade.
5. **Delegue.** Com o [template de delegação](02-templates/03-delegacao.md), entregue a tarefa à IA. Peça o plano antes de ela começar, acompanhe e valide o resultado.
6. **Confira.** Provável não é o mesmo que verdadeiro. Revise com o [Pare, Confira, Use](03-checklists/01-pare-confira-use.md) antes de usar.

## O Que Tem no Kit

| Pasta | Para que serve |
|---|---|
| [01-prompts](01-prompts) | Pedidos prontos para adaptar: escrita, comunicação, pesquisa, comparação e preparação de reuniões |
| [02-templates](02-templates) | Estruturas para preencher: bom pedido, pesquisa e decisão, e delegação |
| [03-checklists](03-checklists) | Revisão de respostas, de textos e de tarefas delegadas |
| [04-skills](04-skills) | Como criar uma skill, e a Skill Preparador de Reuniões usada nas Aulas |
| [05-delegacao-e-automacao](05-delegacao-e-automacao) | Gatilhos de automação, supervisão e checkpoints |

## Os Frameworks das Aulas

- **Bom pedido:** contexto + instrução + objetivo + formato. Quanto menos a IA precisa adivinhar, melhor você consegue avaliar a resposta.
- **Pesquisa e decisão:** pergunta → pesquisa → critérios → comparação → você. Peça fontes quando precisar de informação externa. A decisão final é sua.
- **Segurança:** pare → confira → use. Valide fatos, números, datas, fontes e contexto.
- **Atalhos reutilizáveis:** criar → testar → ajustar → salvar. Separe as instruções fixas das informações que mudam a cada uso.
- **Delegação:** objetivo + contexto + recursos + limites + sucesso. Autonomia funciona melhor quando o resultado esperado está claro.
- **Supervisão:** definir → delegar → acompanhar → validar. Em tarefas maiores, confira o plano, acompanhe os checkpoints e valide o resultado.

> A IA pode ajudar você a escrever, pesquisar, organizar e executar. A responsabilidade pelo resultado continua sendo sua.

---

## Minha Entrega

Na sua cópia, abra este README, clique no lápis (**Edit this file**) e role até aqui. Troque cada frase em itálico pelo que você fez e cole o texto dentro dos blocos já prontos. Para pôr um print, é só colar a imagem com Ctrl+V. No fim, clique em **Commit changes**.

Nada de e-mail, nome de cliente, dado da empresa, senha ou informação pessoal nos textos e nos prints.

### Minha Tarefa Real

Utilizei meu trabalho atual, manutenção de aeronaves, informei as falhas mais presentes no meu dia a dia para ela escrever um relatorio de falhas, consultando o manual da aeronave, modelo escolhido foi o B-737 Max 8 e NG

### Meus Atalhos

Utilizei o kit de reunião para uma apresentação semanal e soluções encontradas, como prevenir a falha e como lidar com ela, sendo na manutenção ou na liberação MEL prevista no manual da aeronave.

```text
Quero chegar preparado para uma apresentação.

OBJETIVO
Trabalho atualmente na area de manutenção de aeronaves, vou para uma reunião com meus  superiores referente a manutenção das aeronaves B-737 Max 8 e NG; preciso de detalhes da manutenção dessa nave, referencias em manual e como identificar falhas, me traga 3 panes frequentes.

CONTEXTO
Será uma reunião de desempenho, onde será avaliado a qualidade de pesquisa e as referencias no manual.

RECURSOS
Pode pesquisar no google ou no próprio manual do Boeing, no site myboeingfleet

LIMITES
Antes de gerar uma reposta, me consulte, me diga a pane que utilizou, ata em que ela se encontra, e como resolver, step by step

SUCESSO
preciso que vc traga o maxio de detalhes possiveis para essa reunião, contendo o modelo de aeronave abordado, qual pane, quando deu a falha e como a manutenção vai agir.

Organize a entrega em:
1. contexto;
2. pauta;
3. pontos de atenção;
4. dúvidas;
5. próximos passos.
Antes de executar ações externas, peça minha aprovação.
```

```text
Minhas definições para a pesquisa:
Aeronaves: ambos
Motorização: ambos
Documentação: publicos
Autorização: sim
Informações adicionais: As falhas recorrentes são no motor, vazamento de oleo, PRSOV e a TCV
Pode avançar com a pesquisa das três panes.
```

### Minha Delegação

```text
1. Contexto
Modelos abordados:
- Boeing 737 NG — incluindo 737-700, -800 e -900, conforme aplicável.
- Boeing 737 MAX 8.
Documentação técnica que pretendo utilizar:
Manual	Aplicação
AMM	Aircraft Maintenance Manual — procedimentos de manutenção.
FIM	Fault Isolation Manual — isolamento de falhas.
TSM	Trouble Shooting Manual — pesquisa de panes, quando aplicável à documentação da frota.
WDM	Wiring Diagram Manual — diagramas elétricos.
SWPM	Standard Wiring Practices Manual — práticas de manutenção de fiação.
IPC	Illustrated Parts Catalog — identificação de componentes e peças.
MEL	Minimum Equipment List — condições de despacho com equipamentos inoperantes.

Também utilizaremos a classificação ATA 100/ATA iSpec 2200 para localizar os capítulos correspondentes.
2. Pauta proposta
Minha sugestão é selecionar três ocorrências técnicas, com esta estrutura:
1. Descrição da pane: o que aconteceu e em quais condições.
2. Modelo afetado: 737 NG ou MAX 8.
3. ATA Chapter: capítulo relacionado ao sistema.
4. Identificação: mensagens de falha, indicações no cockpit, BITE e sintomas observáveis.
5. Referência documental: manual e tarefa aplicável.
6. Diagnóstico: sequência de investigação.
7. Ação corretiva: procedimento de manutenção, inspeções e testes.
8. Liberação: verificações e documentação necessárias antes do retorno ao serviço.
3. Pontos de atenção
- Não assumir que um procedimento do 737 NG é aplicável ao MAX 8.
- Não utilizar números de tarefas AMM ou FIM sem confirmar sua correspondência na revisão vigente.
- Diferenciar falha efetiva de componente, falha intermitente, indicação falsa e problema de fiação.
- Não confundir uma ocorrência frequente em relatos de operadores com uma taxa de falha comprovada.
- Não apresentar procedimentos de manutenção como instruções executáveis sem consultar a documentação aprovada da aeronave.
```

Plano de IA e o resultado: Abaixo vou deixar um link para a conversa, por ser um documento muito extenso, prefiro deixar para os interessados terem acesso do que a um print

Link: https://chatgpt.com/share/6b103242-e4e0-83e9-8746-1c6f83c77d9a

### Como Foi para Você

Facilita bastante coisa no dia a dia, a IA literalmente se assemelha a um copiloto na nossas vidas.

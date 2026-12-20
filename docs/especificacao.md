# Especificação do sistema: Igreja virtual

Documento de referência com tudo o que foi definido até 20/12/2026. O protótipo interativo (`prototipo/index.html`) demonstra o comportamento descrito aqui. Onde há dúvida ou decisão pendente, a seção **Decisões abertas** a registra.

## 1. Objetivo

Coordenar todas as programações de uma igreja adventista local. O núcleo é o **lembrete automático das equipes pelo WhatsApp**, alimentado pela escala. Como a agenda de um departamento interfere na dos outros, o sistema cobre a igreja inteira desde o início.

## 2. Quem usa

Só a liderança usa o sistema, pelo celular.

| Papel | O que faz |
| --- | --- |
| Diretor de departamento | Mexe apenas na escala, equipe, lembretes e configurações do próprio departamento. |
| Pastor, anciãos e secretaria | Acompanham todas as escalas, mas **não as alteram** (quem escala é o diretor do departamento). Coordenam programações especiais, escala regional e ancião do mês. A secretaria confirma nomes não reconhecidos da escala regional. |
| Tesoureiro | Acesso a definir. No protótipo vê só a programação. |
| Administrador técnico | Papel do autor do sistema, para a primeira configuração e para suporte. Não aparece como líder da igreja. |

**Quem cadastra os líderes:** o pastor e os anciãos cadastram os líderes e definem o papel de cada um, inclusive na troca anual de cargos. A secretaria não cadastra líderes.

**Entrada no sistema:** a liderança entra com o número de celular e um código recebido pelo WhatsApp, sem senha.

Os **membros das equipes não entram no sistema**. Ficam cadastrados com nome completo e celular e recebem tudo pelo WhatsApp, onde também respondem.

## 3. Programações

- **Normais, toda semana:** Escola Sabatina e Culto Divino (sábado de manhã), Culto Jovem (sábado à tarde), Culto de Oração (quarta à noite) e Culto de Domingo. Os horários do protótipo são exemplos.
  - **Cada uma pode estar ligada ou desligada.** A igreja nem sempre faz todas: o Culto Jovem, por exemplo, não tem acontecido. Pastor e anciãos ligam e desligam cada programação semanal. Desligada, ela deixa de aparecer na agenda, nas escalas e nos lembretes a partir da data da mudança; escalas futuras dela são descartadas e quem já foi avisado recebe o cancelamento. No protótipo, o Culto Jovem começa desligado.
- **Especiais:** podem ocupar vários dias, às vezes de um departamento específico (seção 4).
- **Extras:** programações pontuais em qualquer semana (batismo, ensaio, reunião). Não suspendem os cultos normais.

## 4. Programações especiais

- A associação sugere datas todo ano. A igreja **decide se faz ou não, em quais datas e horários**, e pode **acrescentar programações próprias** (uma ou mais, em datas especiais).
- Sugestões da Agenda APSo 2027:

| Programação | Datas sugeridas |
| --- | --- |
| Evangelismo do Ancionato | 23 a 31 de janeiro de 2027 |
| Evangelismo Semana Santa | 20 a 27 de março de 2027 |
| Evangelismo da Mulher | 29 de maio a 5 de junho de 2027 (o texto da agenda diz "29 a 31 de maio a 05 de junho"; confirmar) |
| Evangelismo da Primavera (Jesus Faz Tudo Novo) | 11 a 26 de setembro de 2027 |
| Evangelismo Reencontro | 13 a 20 de novembro de 2027 |

- Para cada uma o sistema guarda: vamos fazer / não vamos fazer / a decidir, datas, horário, dias da semana incluídos e departamento responsável (opcional). Se as datas diferem da sugestão, isso fica sinalizado, com opção de voltar à sugerida.
- **Durante uma especial, os cultos normais do período deixam de existir** (não são escalados e não geram lembrete). Escalas já feitas neles são descartadas e quem já foi avisado recebe um aviso de cancelamento.
- **Aviso de sobreposição:** só entre duas programações especiais. Não se avisa sobre sobreposição de extras ou de normais.

## 4.1 Configuração por departamento

1. **Programações juntas ou separadas.** O departamento decide se Escola Sabatina e Culto Divino contam como **uma programação só** (a Sonoplastia usa assim: a mesma equipe serve em ambas) ou como duas. Ao juntar, a escala da segunda passa a seguir a da primeira. Ao separar, as duas começam com as mesmas pessoas.
2. **Pessoas por programação.** Cada departamento define quantas pessoas servem em cada tipo de programação (Escola Sabatina, Culto Divino, Culto Jovem, Culto de Oração, Culto de Domingo, especiais, extras). Cultos de sábado costumam pedir equipe maior que os de domingo e quarta. Vale para vagas ainda vazias.

## 5. Departamentos e presença obrigatória

Lista base: Manual da Igreja 2025 (Escola Sabatina, Ministério Pessoal, Ministério da Mulher, Ministério da Família, Ministério Jovem com Desbravadores e Aventureiros, Mordomia Cristã, Comunicação, Ação Solidária Adventista, Ministério das Possibilidades, Educação, Diaconia e Diaconisas). A lista final é configurável por igreja.

**Presença obrigatória em toda programação** (só estes seis por ora, outros podem entrar depois):

| Departamento | Como entra |
| --- | --- |
| Ancionato | Não se escala por evento. Existe o **ancião do mês**, que cobre todas as programações do mês. |
| Diaconato | O diretor escala os diáconos de cada programação. |
| Recepção | O diretor escala a equipe de cada programação. |
| Sonoplastia | A equipe se reveza para estar em todas, porque sem som não há programação. |
| Louvor | Quem conduz o louvor da congregação. Um dirigente por programação. |
| Música | Cânticos especiais, normalmente solo. Pode haver mais de um por programação; o número varia por tipo de programação, como as vagas dos outros departamentos. |

Louvor e Música usam os mesmos três modos de escala dos demais (manual, rodízio, disponibilidade) e valem também na Escola Sabatina, em especiais e em extras.

### 5.1 Escola Sabatina (classes e professores)

A Escola Sabatina tem estrutura própria. Não é obrigatória em toda programação: só aparece na programação de sábado de manhã, e a escala dela é só de **professores por classe**.

- **Classes:** o diretor da Escola Sabatina cria, renomeia e remove as classes de cada ano e pode mudar no meio do ano.
- **Professores:** cada classe tem a sua lista de professores, tirados da equipe do ano.
- **Forma de rodízio:** o diretor define uma **regra padrão para todas as classes** e, se quiser, uma **regra própria para cada classe**: titular fixo (o primeiro da lista), revezar a cada sábado, a cada mês ou a cada trimestre. Os revezamentos seguem a ordem da lista. A ferramenta mostra quem dá aula nos próximos sábados. As regras preenchem as vagas vazias; o diretor corrige as exceções.
- **Substituto reserva:** cada classe tem um. Quando o professor avisa que não pode, o sistema indica o reserva ao diretor, que pode escalá-lo com um toque ou escolher outra pessoa.
- **Bloqueio:** quem é professor de uma classe não pode ser escalado em outro departamento no mesmo horário, e quem já está escalado em outro departamento não pode ser professor nesse horário. É bloqueio, não só aviso.

Um departamento responsável por uma especial (por exemplo, Ministério da Família) entra além desses.

## 6. Escala

- A ferramenta não impõe método. O diretor pode misturar e trocar até no meio do ano:
  1. **Manual:** vê as programações e marca quem vai em cada uma.
  2. **Rodízio automático:** a equipe gira na ordem cadastrada; o diretor corrige só as exceções.
  3. **Por disponibilidade:** cada membro informa pelo WhatsApp as datas em que pode; o sistema sugere a escala, equilibrando a carga.
- **Por ano:** equipe, membros e método de cada departamento valem para o ano. O histórico anterior fica guardado sem interferir. Dá para copiar a equipe do ano anterior.
- **Por mês:** o diretor monta o mês em rascunho e **fecha a escala**. Ao fechar, cada pessoa recebe uma mensagem com todas as suas datas. Depois de fechada, qualquer inclusão, troca ou retirada avisa a pessoa na hora.
- **Estados de cada pessoa na escala:** rascunho, avisada, confirmou, não pode.
- **Conflitos:** o sistema avisa quando alguém está em dois lugares no mesmo horário, inclusive entre departamentos. Com programações juntas, vale o horário inteiro.
- **Restrições por membro:** o diretor registra dias da semana e horários em que a pessoa não pode (trabalho, estudo), com motivo opcional. Rodízio e sugestão por disponibilidade respeitam essas restrições. Na escala manual a pessoa pode ser escolhida, com aviso. A restrição vale para a pessoa em qualquer departamento.

## 7. Lembretes automáticos (prioridade da v1)

- Envio agendado pelo WhatsApp já na primeira versão.
- **Aviso ao escalar:** sempre ligado (ao fechar a escala e nas mudanças posteriores).
- **Lembretes configuráveis pelo diretor**, mais de um por escala: no começo do mês, na semana do evento (7 dias antes), na véspera, no dia, cada um com horário. Só valem para meses com escala fechada e para pessoas que não recusaram.
- Quem recebe pode responder por botões: confirmar ou avisar que não pode.
- O envio automático usa a **API oficial do WhatsApp Business**, com um número novo e exclusivo do sistema. Cada texto enviado por iniciativa do sistema usa um modelo aprovado pela Meta. Custo estimado: cerca de R$ 0,035 por mensagem (a confirmar na tabela da Meta).

### 7.1 Aceite do membro (LGPD)

- O membro dá o primeiro passo: o diretor lhe manda um **link ou QR** que abre o WhatsApp com uma mensagem pronta para o número do sistema. Ao enviar, o membro registra o aceite (com data) e passa a poder receber mensagens.
- O membro pode pedir para parar a qualquer momento. O pedido é respeitado na hora.
- **Quem ainda não aceitou pode ser escalado.** O sistema alerta o diretor de que essa pessoa não recebe lembretes, e o diretor avisa por conta própria.

### 7.2 Falhas e retenção

- **Lembrete que falha** (número errado, WhatsApp fora do ar): o sistema tenta de novo enquanto o lembrete ainda é útil. Se não conseguir, vira pendência na tela Início do diretor.
- **Texto das mensagens** é guardado por 90 dias. Depois disso fica só o resultado: avisado, confirmou ou não pode.

## 8. Indisponibilidade e escala regional

- A região tem várias igrejas e as pessoas ajudam em outras. Há uma **escala regional de pregadores, trimestral**, que alimenta o sistema.
- Quem está escalado em outra igreja numa data fica **bloqueado** nela. Rodízio e sugestão pulam a pessoa, e a escala manual não permite escolhê-la. Se a pessoa já estava escalada, o diretor vê o alerta.
- **Entrada oficial: planilha** com colunas fixas (nome completo igual ao cadastro, data, igreja). Hoje chega em PDF gerado de uma planilha, então a ideia é pedir o modelo padronizado. O PDF fica como plano B.
- Nome não reconhecido: o sistema **não ignora nem adivinha**. Mostra para a secretaria, que escolhe quem é ou descarta.

## 9. Quando alguém não pode ir

A pessoa avisa pelo WhatsApp e o sistema avisa o diretor (no app e por mensagem). O diretor escolhe o substituto entre os membros da equipe, e o substituto é avisado. Sugestão automática de substituto fica para depois. **Troca de escala entre membros fica fora da v1.**

## 10. Dados principais

Ver `docs/modelo-de-dados.md` (rascunho). Acréscimos definidos depois dela: configuração de programações juntas por departamento, vagas por tipo de programação, restrições semanais por pessoa, programações especiais configuráveis (sugestão da associação ou própria da igreja).

## 11. Protótipo

`prototipo/index.html` é um arquivo único, sem servidor. Simula o app da liderança e um WhatsApp dos membros lado a lado, com calendário avançável. Não envia mensagens reais. Começa por uma tela de escolha de papel (isso não existirá no produto final).

## 12. Decisões abertas

- Níveis de acesso exatos, principalmente o do tesoureiro.
- Se o login por código funciona antes da verificação da empresa na Meta (plano B em `docs/stack.md`).
- CNPJ e documentos que a igreja usará na verificação da Meta.
- Valores finais do WhatsApp (os de hoje vêm de sites de terceiros).
- Como o sistema calcula o ancião do mês e os conflitos entre departamentos.
- Horários reais dos cultos e das especiais.
- Datas exatas do Evangelismo da Mulher.
- Se programações extras (como um batismo) também podem suspender o culto normal.

## 13. Próximos passos

Stack decidida (`docs/stack.md`). O plano por etapas até o piloto com a Sonoplastia está em `docs/plano-de-implementacao.md`. Em resumo:

1. Abrir a conta da Meta e pedir a verificação (em paralelo, já).
2. Esqueleto do projeto, depois o módulo de regras com testes.
3. WhatsApp: webhook, aceite por link, envio de modelos e respostas por botão.
4. Login, papéis e a escala da Sonoplastia de ponta a ponta, com lembretes.
5. Piloto real. Só depois entram os demais departamentos, as especiais e a escala regional.

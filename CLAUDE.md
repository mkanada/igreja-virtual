# Igreja virtual

Sistema para coordenar as programações de uma igreja adventista local. O núcleo da v1 é o **lembrete automático das equipes pelo WhatsApp**, alimentado pela escala. Fonte do desenho: doc "Igreja virtual: resumo do desenho" (20/12/2026), resumido abaixo.

## Domínio

- **Programações:** reuniões semanais fixas, especiais (podem ocupar vários dias; algumas são de um departamento) e extras em qualquer semana.
- **Departamentos:** base do Manual da Igreja 2025 (Escola Sabatina, Ministério Pessoal, da Mulher, da Família, Jovem com Desbravadores e Aventureiros, Mordomia Cristã, Comunicação, Ação Solidária Adventista, Possibilidades, Educação, Diaconia e Diaconisas). Lista configurável por igreja.
- **Presença obrigatória em toda programação (só estes seis por ora):**
  - Ancionato: não se escala por evento; há o *ancião do mês*, que cobre todas as programações do mês.
  - Diaconato: o diretor escala os diáconos de cada programação.
  - Recepção: o diretor escala a equipe de cada programação.
  - Sonoplastia: a equipe se reveza para estar em todas.
  - Louvor: um dirigente por programação, que conduz o louvor da congregação.
  - Música: cânticos especiais (normalmente solo); pode haver mais de um por programação.
- **Escola Sabatina (classes):** só aparece na programação de sábado de manhã e escala só professores por classe. O diretor cria as classes do ano, define a regra de rodízio padrão (titular fixo, ou revezar por sábado, mês ou trimestre) e pode dar uma regra própria a cada classe; cada classe tem um substituto reserva. Professor de ES fica **bloqueado** em outro departamento no mesmo horário.
- **Escala:** a ferramenta não impõe método. Modos: manual, rodízio automático (corrige exceções) e por disponibilidade (sistema sugere). O diretor pode misturar e trocar até no meio do ano. Organizada **por ano**: equipe, membros e método valem para o ano; o histórico fica guardado. O sistema avisa conflito (mesma pessoa em dois lugares no mesmo horário).
- **Configuração por departamento (definida no protótipo):** (1) o departamento escolhe se Escola Sabatina e Culto Divino são uma programação só ou duas (a Sonoplastia usa uma só); (2) quantas pessoas servem em cada tipo de programação (sábado costuma pedir equipe maior que quarta e domingo).
- **Restrições por membro:** o diretor registra dias da semana e horários em que a pessoa não pode (trabalho, estudo). Rodízio e sugestão por disponibilidade respeitam; escalar à mão é permitido, com aviso.
- **Programações semanais opcionais:** nem toda reunião semanal acontece sempre (ex.: o Culto Jovem de sábado à tarde não tem acontecido). Pastor e anciãos ligam e desligam cada programação semanal; desligada, ela sai da agenda, das escalas e dos lembretes a partir da data da mudança.
- **Programações especiais:** a associação sugere datas (Agenda APSo 2027: Evangelismo do Ancionato 23–31/01, Semana Santa 20–27/03, da Mulher 29/05–05/06 (texto da agenda confuso, confirmar), da Primavera 11–26/09, Reencontro 13–20/11). A igreja decide por programação se faz ou não, em quais datas e horários, e pode acrescentar programações próprias. Durante uma especial os cultos normais (sábado, domingo, quarta) do período deixam de existir. O aviso de sobreposição vale só entre duas especiais.
- **Usuários (só a liderança, pelo celular):** diretores mexem só na escala do próprio departamento; pastor, anciãos e secretaria (coordenação) acompanham todas as escalas **sem alterá-las** (coordenam só programações especiais, escala regional e ancião do mês); tesoureiro talvez veja só o financeiro (a definir). **Membros das equipes não entram no sistema**: ficam cadastrados com celular e recebem tudo pelo WhatsApp.
- **Lembretes (prioridade da v1):** envio agendado pelo WhatsApp. O diretor define quando (ao fechar a escala, começo do mês, semana do evento, véspera, dia); pode haver vários por escala. O membro também é avisado ao ser escalado. Envio automático exige a API oficial do WhatsApp Business (custo por mensagem, modelos aprovados): confirmar preços e regras antes de implementar.
- **Indisponibilidade e escala regional:** há escala regional trimestral de pregadores. Quem está escalado em outra igreja numa data fica bloqueado; rodízio e sugestão pulam essa pessoa. Entrada oficial: planilha com colunas fixas (nome completo igual ao cadastro, data, igreja); PDF é plano B. Nome não reconhecido **nunca é ignorado nem adivinhado**: vai para a secretaria confirmar.
- **Quando alguém não pode ir:** a pessoa avisa, o sistema avisa o diretor, que resolve o substituto. Sugestão automática de substituto fica para depois. Troca de escala entre membros está fora da v1.

## Decisões abertas

Níveis de acesso (tesoureiro), cálculo do ancião do mês e dos conflitos entre departamentos, CNPJ para a verificação da Meta e se o login por código funciona antes dessa verificação.

**Stack decidida (20/12/2026):** Flutter Web (PWA), Rust em Cloudflare Workers, D1, API oficial do WhatsApp com número novo, login por código pelo WhatsApp. Detalhes e riscos em `docs/stack.md`; modelo de dados em rascunho em `docs/modelo-de-dados.md`; etapas até o piloto (Sonoplastia, 1º trimestre de 2027) em `docs/plano-de-implementacao.md`. Ordem: WhatsApp primeiro.

## Convenções

- Idioma do produto, do código de domínio e dos docs: português do Brasil.
- Dados pessoais (nome, celular) são sensíveis (LGPD): não registrar em log nem em exemplos.
- O autor trabalha com Rust e Flutter.

# Plano de implementação

Escrito em 20/12/2026, depois da entrevista técnica. Meta: **a Sonoplastia usando o sistema de verdade no 1º trimestre de 2027**, com o WhatsApp construído primeiro. Stack em `docs/stack.md`; regras de negócio em `docs/especificacao.md`.

As durações são **estimativas minhas**, para uma pessoa (o autor), e não consideram a disponibilidade real dele. A de maior risco é a Etapa 0, que depende da Meta e não do código.

## O que entra no piloto e o que fica de fora

**Entra:** cadastro de pessoas e da equipe de Sonoplastia, programações semanais (com opção de ligar e desligar), escala da Sonoplastia (manual e rodízio, com restrições por membro), fechamento do mês, aviso ao escalar, lembretes configuráveis, aceite por link, resposta por botão (confirmo / não posso), aviso ao diretor e escolha de substituto, login por código, papéis básicos.

**Fica para depois do piloto:** os outros departamentos (Recepção, Diaconato, Louvor, Música, Família), Escola Sabatina com classes, programações especiais e extras, escala por disponibilidade, escala regional, ancião do mês, acesso do tesoureiro.

Se o prazo apertar, o corte seguinte é: lembretes só "na véspera" e "no dia", e sem restrições por membro (entram na semana seguinte ao piloto).

## Etapa 0: Meta e WhatsApp (em paralelo, começar já)

Depende de você, não do código. É o maior risco de prazo.

1. Decidir qual CNPJ e quais documentos a igreja usará (talvez seja preciso falar com a associação).
2. Conseguir o número novo (chip ou linha exclusiva, que nunca tenha sido usado no WhatsApp comum).
3. Criar o portfólio comercial e a conta do WhatsApp Business na Meta e pedir a **verificação da empresa**.
4. Escrever e enviar para aprovação os **modelos de mensagem**:

| Modelo | Quando é usado |
| --- | --- |
| `aceite_confirmado` | Resposta à mensagem do link de aceite |
| `escalado` | Aviso ao ser escalado (com botões "Confirmo" e "Não posso ir") |
| `resumo_do_mes` | Ao fechar a escala: todas as datas da pessoa (botão "Confirmo todas") |
| `lembrete` | Lembretes configurados (com os mesmos botões) |
| `retirado_da_escala` | Quando alguém sai da escala |
| `aviso_ausencia` | Ao diretor, quando alguém avisa que não pode |
| `codigo_login` | Código de acesso da liderança (categoria autenticação) |

5. Confirmar na tabela da Meta os preços e a regra de login antes da Etapa 4.

**Pronto quando:** conta aprovada, número ativo, modelos aprovados, enviando uma mensagem de teste para o seu celular.

## Etapa 1: Esqueleto (1 semana)

- Repositório com `api/` (Worker em Rust), `regras/` (crate Rust sem nada da Cloudflare), `app/` (Flutter Web) e `migracoes/` (SQL do D1).
- Worker que responde, ligado a um D1 local e a um D1 de teste na nuvem; migrações versionadas.
- Publicação de teste e rotina de checagem (formatação, testes).
- Medir **já** o tamanho do Worker compilado e o tempo de processamento de uma operação simples.

**Pronto quando:** uma chamada do app Flutter Web publicado lê e grava uma linha no D1 de teste.

## Etapa 2: Módulo de regras (2 a 3 semanas)

Portar para Rust a lógica que o protótipo já demonstra, com testes:

1. Geração das ocorrências a partir das programações semanais (com liga/desliga e vigência).
2. Equipe por ano, rodízio com restrições por membro e bloqueios.
3. Detecção de conflitos de horário entre departamentos.
4. Vagas por tipo de programação.

Regras do piloto primeiro; as da Escola Sabatina, das especiais e da disponibilidade ficam para depois, mas a estrutura já as comporta. Os casos do protótipo viram testes.

**Pronto quando:** testes cobrem rodízio, restrição, conflito e geração de ocorrências, e rodam sem Cloudflare.

## Etapa 3: WhatsApp (2 a 3 semanas)

1. Interface `Mensageiro` com duas versões: **simulada** (grava no banco, para testes e para o desenvolvimento) e **real** (Cloud API).
2. Webhook de entrada: assinatura conferida, id da mensagem guardado para ignorar repetições.
3. Aceite pelo link: o membro envia a mensagem pronta, o sistema registra o consentimento e responde com `aceite_confirmado`. Pedido para parar é respeitado na hora.
4. Envio de modelos com botões e leitura das respostas ("Confirmo", "Não posso ir").
5. Fila de envio com tentativas e a tabela `mensagem` (texto apagado após 90 dias).

**Pronto quando:** você aceita por link, recebe um modelo no seu celular, toca num botão e o banco registra a resposta.

## Etapa 4: Login e papéis (1 semana)

- Código pelo WhatsApp (ou o plano B descrito em `docs/stack.md`, se a Etapa 0 mostrar que é necessário).
- Papéis: administrador, pastor, ancião, secretaria, diretor (com departamento). Pastor e ancião cadastram líderes.
- Permissões conferidas no servidor: diretor só edita o próprio departamento; coordenação só lê escalas.

**Pronto quando:** cada papel entra e só enxerga e altera o que a especificação permite.

## Etapa 5: Núcleo da escala (2 a 3 semanas)

- Telas do app (Flutter Web): Início, Programações, Escala, Equipe, Lembretes, com o visual e o fluxo do protótipo (barra inferior no celular).
- Cadastro de pessoas e da equipe da Sonoplastia de 2027, restrições por membro.
- Escala manual e por rodízio, fechamento do mês, aviso ao escalar e ao mudar a escala já fechada.
- Alerta de pessoa escalada sem aceite.

**Pronto quando:** o diretor de Sonoplastia monta e fecha janeiro de 2027 pelo celular e cada membro com aceite recebe o resumo.

## Etapa 6: Lembretes e ausências (2 semanas)

- Regras de lembrete por departamento (começo do mês, semana do evento, véspera, dia, com horário).
- Cron Trigger que gera e envia o que venceu, com novas tentativas; falha definitiva vira pendência na tela Início.
- Fluxo de "não posso ir": aviso ao diretor, escolha do substituto, aviso ao substituto.
- Horário de Brasília convertido para UTC em todos os lugares.

**Pronto quando:** num ambiente de teste com relógio avançado, os lembretes saem na hora certa, nenhum sai duplicado, e uma falha forçada vira pendência.

## Etapa 7: Piloto (mínimo de 4 semanas)

1. Ensaio com 2 ou 3 pessoas da Sonoplastia usando o número real, antes de abrir para todos.
2. Recolher o aceite da equipe por link ou QR (num culto, por exemplo).
3. Rodar um mês de escala real em paralelo com o método atual.
4. Conferir custos reais de mensagens e uso do plano grátis da Cloudflare; passar ao plano pago se necessário.
5. Ajustar o que a equipe e o diretor apontarem.

**Pronto quando:** um mês inteiro de escala da Sonoplastia foi lembrado sem intervenção manual e o diretor aprova.

## Depois do piloto

Em ordem sugerida: Recepção e Diaconato (reaproveitam tudo), Louvor e Música, Escola Sabatina (classes, rodízio por classe, reserva e bloqueio), programações especiais e extras, escala por disponibilidade, escala regional, ancião do mês, acesso do tesoureiro.

## Cronograma estimado

| Período | Etapas |
| --- | --- |
| Agora a janeiro | Etapa 0 (em paralelo com todas as outras) |
| Semana 1 de janeiro | Etapa 1 |
| Semanas 2 a 4 | Etapa 2 |
| Semanas 5 a 7 | Etapa 3 |
| Semana 8 | Etapa 4 |
| Semanas 9 a 11 | Etapa 5 |
| Semanas 12 e 13 | Etapa 6 |
| A partir da semana 14 | Etapa 7 (piloto) |

Isso soma cerca de 13 semanas de desenvolvimento, e o primeiro trimestre tem 13. **O piloto começa no fim do trimestre**; um mês completo de uso real só fecha em abril. Para antecipar: cortar o que está listado em "O que entra no piloto" ou começar o piloto com o mês corrente já em andamento.

## Riscos que mudam o plano

| Risco | Efeito | O que fazer |
| --- | --- | --- |
| Verificação da Meta demora ou exige documento que a igreja não tem | Sem envio real; só simulado | Seguir com o `Mensageiro` simulado nas etapas 1 a 6 e adiar o piloto |
| Login por código exige empresa verificada | Etapa 4 muda | Usar o plano B (a pessoa envia o código por link) |
| Limite de 10 ms do plano grátis | Operações pesadas falham | Medir na Etapa 1; subir para o plano pago (a partir de US$ 5 por mês) |
| Worker em WebAssembly grande demais | Não publica | Medir na Etapa 1 e vigiar dependências |
| Modelos de mensagem reprovados | Atrasa envios | Escrever textos simples, de utilidade, sem tom de propaganda |
| Pouco tempo livre | Prazo estoura | Aplicar os cortes listados acima |

## Decisões abertas que afetam o plano

- Acesso exato do tesoureiro (não afeta o piloto).
- Cálculo do ancião do mês (depois do piloto).
- CNPJ e documentos para a verificação da Meta (Etapa 0).
- Domínio do sistema (necessário para o webhook e o link de aceite).

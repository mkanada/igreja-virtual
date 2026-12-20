# Stack da v1

Decidida em 20/12/2026, na entrevista técnica. O que ainda falta confirmar está em "Riscos e pontos a confirmar".

| Parte | Escolha | Motivo |
| --- | --- | --- |
| App da liderança | Flutter Web (PWA) | Abre por link, sem loja, em Android e iPhone com um só código. O autor já trabalha com Flutter. |
| Servidor | Cloudflare Workers, escrito em Rust (`workers-rs`) | Sem servidor para manter. Os arquivos do app ficam no mesmo lugar (arquivos estáticos são grátis e ilimitados). |
| Banco | Cloudflare D1 (SQLite gerenciado) | Pouca manutenção. Recuperação a qualquer minuto dos últimos 7 dias no plano grátis e 30 no pago. |
| Agendador | Cron Trigger + tabela `lembrete_envio` | O Worker varre o que venceu. O estado fica no banco, então reinício não perde envio. |
| WhatsApp | API oficial (Cloud API da Meta) atrás de uma interface `Mensageiro` | Número novo e exclusivo. A interface permite trocar o provedor e simular o envio nos testes. |
| Login | Código pelo WhatsApp | A liderança já usa o aplicativo e não precisa de senha. Há um plano B (ver riscos). |

## Como as peças se encaixam

```
Flutter Web (PWA) ──HTTPS──▶ Worker (Rust) ──▶ D1
                                │  ▲
              Cron Trigger ─────┘  │ webhook (respostas, aceite)
                                ▼  │
                          API do WhatsApp (Meta)
```

- **Regras de escala em um módulo à parte.** Rodízio, conflitos, restrições, bloqueios, geração das ocorrências a partir das recorrências e rodízio das classes da Escola Sabatina ficam num crate Rust sem nada da Cloudflare. Rodam em testes comuns e podem ir para outro servidor se um dia for preciso.
- **O Worker só orquestra:** lê e grava no D1, chama o módulo de regras, fala com a Meta e responde ao app.
- **Datas e horas:** guardadas em UTC e mostradas no horário de Brasília. O Cron Trigger também usa UTC. A data de uma programação (sem hora de relógio) é texto `AAAA-MM-DD`.
- **Conflito de horário:** o SQLite não tem restrição de exclusão por intervalo como o PostgreSQL. A verificação (inclusive o bloqueio dos professores da Escola Sabatina) é feita no código, dentro da mesma operação que grava a escala.

## Diferenças em relação à proposta anterior

| | Proposta anterior | Decidido |
| --- | --- | --- |
| Servidor | Rust com axum e sqlx em uma VPS | Rust em Cloudflare Workers |
| Banco | PostgreSQL | D1 (SQLite) |
| Agendador | Tarefa tokio | Cron Trigger |
| Conflitos de horário | O banco impede | O código impede |
| Manutenção | Servidor e backup por conta do autor | Quase nenhuma |

## Custos (valores consultados em 20/12/2026, a confirmar nas páginas oficiais)

- **Cloudflare:** o plano grátis dá 100 mil requisições por dia, 5 milhões de linhas lidas por dia no D1 e 100 mil gravadas por dia, mas só 10 ms de processamento por requisição. O plano pago custa a partir de US$ 5 por mês e dá 30 s por padrão. Começar no grátis e subir se o limite de 10 ms atrapalhar.
- **WhatsApp:** cerca de R$ 0,035 por mensagem de utilidade ou de código de login, segundo sites de terceiros. Falta conferir na tabela da Meta. Mil mensagens por mês custariam algo perto de R$ 35.

## Riscos e pontos a confirmar

1. **Verificação da empresa na Meta.** Precisa de CNPJ e documentos. Pode levar dias ou semanas e é o maior risco de prazo. Sem ela, o limite inicial é de 250 pessoas por 24 horas (suficiente para o piloto).
2. **Login por código.** Um guia de terceiros diz que contas sem verificação não podem enviar códigos de login. Não há confirmação da Meta. Plano B: o líder toca num link que abre o WhatsApp com uma mensagem pronta para o número do sistema; o sistema reconhece o celular e libera o acesso (a pessoa envia o código em vez de recebê-lo).
3. **Limite de 10 ms no plano grátis.** Operações pesadas (gerar o rodízio do ano) podem estourar. Medir cedo; subir para o plano pago ou dividir o trabalho em lotes.
4. **Tamanho do Worker em Rust compilado para WebAssembly.** Existe limite de tamanho por Worker. Verificar na documentação antes de adicionar dependências grandes.
5. **Maturidade do `workers-rs`.** Funciona e é mantido pela Cloudflare, mas muda mais que o ecossistema do axum. Fixar versões.
6. **Dependência de fornecedor.** Mitigada pelo módulo de regras independente e pela interface `Mensageiro`.
7. **Modelos de mensagem aprovados.** Cada texto enviado fora da janela de 24 horas precisa de um modelo aprovado pela Meta. Planejar a lista cedo (ver `docs/plano-de-implementacao.md`).

## Segurança e privacidade

- Segredos (token da Meta, chave do webhook) como segredos do Worker, nunca no repositório.
- Webhook do WhatsApp só aceita chamadas com assinatura válida.
- Respostas repetidas da Meta (reenvio do mesmo evento) não podem duplicar efeitos: guardar o id da mensagem recebida.
- Código de login: guardado só como hash, vale poucos minutos, com limite de tentativas por celular.
- Permissões conferidas no servidor, nunca só no app.
- Nome e celular são dados pessoais (LGPD): fora de logs, de exemplos e de mensagens de erro.
- Texto das mensagens guardado por 90 dias; depois fica só o resultado (avisado, confirmou, não pode).

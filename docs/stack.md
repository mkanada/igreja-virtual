# Proposta de stack (não decidida)

| Parte | Escolha | Motivo |
| --- | --- | --- |
| App da liderança | Flutter (celular; web depois se precisar) | Uso só pelo celular; o Maurício já trabalha com Flutter |
| API | Rust com axum e sqlx | Stack que o Maurício domina; um binário simples de hospedar |
| Banco | PostgreSQL | Datas, intervalos e restrições de exclusão ajudam nos conflitos de horário |
| Agendador | Tabela `lembrete_envio` + tarefa tokio que varre o que venceu | Sem fila externa na v1; reinício não perde envio porque o estado está no banco |
| WhatsApp | API oficial (Cloud API da Meta ou BSP) atrás de uma interface `Mensageiro` | O provedor está em aberto; a interface permite trocar |
| Login | Número de celular com código por WhatsApp/SMS | A liderança já tem o número; evita senha |

Pontos a confirmar antes de codar:
- Preço por mensagem e categorias de modelo (utilidade) da API do WhatsApp Business; abrir conversa por lembrete conta como mensagem iniciada pela empresa e exige modelo aprovado.
- Hospedagem e custo mensal (uma igreja, tráfego mínimo).
- Consentimento (LGPD) dos membros para receber mensagens.

# Modelo de dados (rascunho)

Convenção: tudo pertence a uma `igreja` (a v1 atende uma só, mas o campo existe desde o início). Escala e equipe são por `ano`.

Banco: **D1 (SQLite)**. Datas de programação em texto `AAAA-MM-DD`; horários de relógio em `HH:MM`; instantes (envios, aceites, logins) em UTC. Chaves primárias em texto (identificador gerado no servidor). O SQLite não tem restrição de exclusão por intervalo: conflitos de horário são verificados no código.

| Entidade | Campos principais | Observações |
| --- | --- | --- |
| igreja | nome, regiao | Várias igrejas na região, por causa da escala regional |
| departamento | igreja, nome, obrigatorio_em_todas | Os seis obrigatórios têm a marca (Escola Sabatina não: só entra na programação de sábado de manhã) |
| pessoa | igreja, nome completo, celular (formato internacional) | Membro de equipe; não faz login |
| consentimento | pessoa, aceito_em, origem (link, qr), revogado_em | O aceite vem da mensagem que o próprio membro envia; `revogado_em` quando pede para parar |
| codigo_login | usuario, hash_do_codigo, expira_em, tentativas, usado_em | Código só guardado como hash; vale poucos minutos |
| sessao | usuario, hash_do_token, criada_em, expira_em | Sessão do app |
| usuario | pessoa, papel (diretor, pastor, ancião, secretaria, tesoureiro, administrador), ativo | Só liderança. Cadastrado por pastor ou ancião; o administrador é o autor do sistema |
| usuario_departamento | usuario, departamento | Define o que o diretor pode editar |
| departamento_ano | departamento, ano, metodo (manual, rodizio, disponibilidade) | Método pode mudar no ano |
| equipe_membro | departamento_ano, pessoa, ordem_rodizio | Equipe do ano |
| programacao | igreja, titulo, tipo (semanal, especial, extra), departamento (opcional), inicio, fim | Semanal gera ocorrências a partir de regra de recorrência |
| classe_es | departamento_ano (Escola Sabatina), nome, regra_rodizio (nula = usa a padrão do ano: titular_fixo, sabado, mes, trimestre), reserva (pessoa) | Regra padrão fica em `departamento_ano` |
| classe_professor | classe_es, pessoa, ordem | Titular é o primeiro quando a regra é fixa |
| escala | programacao, departamento, pessoa, funcao, classe_es (só Escola Sabatina) | Aviso de conflito: mesma pessoa, intervalos que se cruzam |
| ancao_do_mes | igreja, ano, mes, pessoa | Cobre todas as programações do mês; cálculo do rodízio em aberto |
| indisponibilidade | pessoa, data_inicio, data_fim, origem (regional, manual), igreja_destino | Bloqueia rodízio e sugestão |
| importacao_regional | arquivo, trimestre, status | Linhas com nome não reconhecido ficam `pendente` para a secretaria |
| lembrete_regra | departamento_ano ou programacao, ancora (fechar escala, inicio do mes, semana, vespera, dia), deslocamento | Várias por escala |
| lembrete_envio | regra, pessoa, agendado_para, status (pendente, enviado, falhou, cancelado), tentativas, id_externo | Gerado a partir das regras; o Cron Trigger lê daqui; falhas repetidas viram pendência do diretor |
| mensagem | pessoa, direcao (enviada, recebida), modelo, texto, id_externo, criada_em | `id_externo` único para ignorar reenvios do webhook; o texto é apagado após 90 dias |
| aviso_ausencia | escala, pessoa, motivo, criado_em | Notifica o diretor; substituto é decisão dele |

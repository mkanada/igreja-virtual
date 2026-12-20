# Proposta de modelo de dados (não decidida)

Convenção: tudo pertence a uma `igreja`. Escala e equipe são por `ano`.

| Entidade | Campos principais | Observações |
| --- | --- | --- |
| igreja | nome, regiao | Várias igrejas na região, por causa da escala regional |
| departamento | igreja, nome, obrigatorio_em_todas | Os seis obrigatórios têm a marca (Escola Sabatina não: só entra na programação de sábado de manhã) |
| pessoa | igreja, nome completo, celular, consentimento_whatsapp | Membro de equipe; não faz login |
| usuario | pessoa, papel (diretor, pastor, ancião, secretaria, tesoureiro) | Só liderança |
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
| lembrete_envio | regra, pessoa, agendado_para, status, id_externo | Gerado a partir das regras; o agendador lê daqui |
| aviso_ausencia | escala, pessoa, motivo, criado_em | Notifica o diretor; substituto é decisão dele |

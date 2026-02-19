# Diagrama Casos de Uso

<img width="1054" height="707" alt="image" src="https://github.com/user-attachments/assets/b41f297c-7e9c-4b29-88a4-5d7dacbf44eb" />

# Descrição Casos de Uso

Identificação | CU-01
-- | --
Função | Permite que o cliente compre ingresso selecionando sessão e assentos.
Atores | Cliente (Inteira, Meia, Fidelidade, Fidelidade Meia), Instituição de Pagamento
Pré-condição | Filmes e sessões estão cadastrados e disponíveis no sistema.
Pós-condição | Ingresso emitido e assento marcado como indisponível.
Fluxo principal | 1. O cliente consulta filmes em cartaz. 2. O cliente seleciona cinema, sala e sessão. 3. O cliente escolhe os assentos. 4. O sistema controla a disponibilidade dos assentos. 5. O cliente escolhe a forma de pagamento. 6. O sistema envia a solicitação para a Instituição de Pagamento. 7. O pagamento é autorizado. 8. O sistema gera o ingresso. 9. O sistema registra a venda.
Fluxo Alternativo | 4a. Assento indisponível: O sistema informa que o assento já foi reservado e solicita nova escolha.
Fluxo Exceção | 6a. Pagamento recusado: O sistema informa erro e permite nova tentativa.

Identificação | CU-02
-- | --
Função | Controla a disponibilidade de assentos em tempo real.
Atores | Sistema
Pré-condição | Cliente selecionou assentos para reserva.
Pós-condição | Assentos confirmados ou bloqueados temporariamente.
Fluxo principal | 1. O sistema verifica a disponibilidade dos assentos. 2. O sistema bloqueia temporariamente os assentos. 3. O sistema confirma a disponibilidade para o cliente.
Fluxo Alternativo | 1a. Assento já reservado: O sistema informa indisponibilidade.
Fluxo Exceção | 2a. Falha no controle em tempo real: O sistema cancela a operação.

Identificação | CU-03
-- | --
Função | Permite aplicar desconto de meia-entrada conforme legislação.
Atores | Cliente Meia, Cliente Fidelidade Meia
Pré-condição | Cliente informa que possui direito à meia-entrada.
Pós-condição | Desconto aplicado e categoria registrada para relatórios obrigatórios à Agência Nacional do Cinema.
Fluxo principal | 1. O cliente informa a categoria (estudante, maior de 65 anos ou professor). 2. O sistema solicita comprovação. 3. O sistema valida os dados. 4. O sistema aplica o desconto.
Fluxo Alternativo | 3a. Comprovação inválida: O sistema não aplica o desconto.
Fluxo Exceção | 3b. Erro na validação: O sistema impede a finalização da compra.

Identificação | CU-04
-- | --
Função | Aplica benefícios do programa de fidelidade.
Atores | Cliente Fidelidade, Cliente Fidelidade Meia
Pré-condição | Cliente cadastrado no programa de fidelidade.
Pós-condição | Benefícios aplicados (melhores assentos ou ingresso gratuito).
Fluxo principal | 1. O sistema verifica participação no programa. 2. O sistema verifica se a compra ocorre com dois dias de antecedência. 3. O sistema libera melhores assentos. 4. O sistema verifica se o cliente está no mês de aniversário. 5. O sistema concede ingresso gratuito.
Fluxo Alternativo | 2a. Compra fora do prazo: O benefício de melhores assentos não é aplicado.
Fluxo Exceção | 4a. Benefício já utilizado no mês: O sistema não concede novo ingresso gratuito.

Identificação | CU-05
-- | --
Função | Permite ao administrador cadastrar filme, sala ou sessão.
Atores | Administrador
Pré-condição | Administrador autenticado no sistema e lista oficial recebida da Agência Nacional do Cinema.
Pós-condição | Filme, sala ou sessão cadastrados com sucesso.
Fluxo principal | 1. O administrador acessa o módulo de cadastro. 2. O sistema exibe a lista oficial de filmes. 3. O administrador seleciona o título. 4. O administrador informa sala, data e horário. 5. O sistema valida as informações. 6. O sistema salva os dados.
Fluxo Alternativo | 5a. Dados inválidos: O sistema solicita correção.
Fluxo Exceção | 6a. Falha no salvamento: O sistema informa erro.

Identificação | CU-06
-- | --
Função | Permite ao administrador gerenciar filme, sala ou sessão.
Atores | Administrador
Pré-condição | Item previamente cadastrado no sistema.
Pós-condição | Dados atualizados ou removidos.
Fluxo principal | 1. O administrador seleciona o item desejado. 2. O administrador realiza alteração ou exclusão. 3. O sistema valida as alterações. 4. O sistema salva as mudanças.
Fluxo Alternativo | 2a. Sessão com ingressos vendidos: O sistema impede exclusão.
Fluxo Exceção | 4a. Falha na atualização: O sistema informa erro.

Identificação | CU-07
-- | --
Função | Permite gerar relatório de vendas e renda por sessão.
Atores | Administrador
Pré-condição | Sessão finalizada.
Pós-condição | Relatório disponível para consulta e exportação.
Fluxo principal | 1. O administrador acessa a área de relatórios. 2. O administrador seleciona a sessão. 3. O sistema calcula quantidade de ingressos vendidos, meias-entradas por categoria e renda total. 4. O sistema exibe o relatório.
Fluxo Alternativo | 2a. Sessão sem vendas: O sistema informa ausência de dados.
Fluxo Exceção | 3a. Erro na geração do relatório: O sistema informa falha.

Identificação | CU-08
-- | --
Função | Permite enviar relatórios obrigatórios para a Agência Nacional do Cinema.
Atores | Administrador, Agente ANCINE
Pré-condição | Relatórios gerados e validados.
Pós-condição | Relatórios enviados com confirmação de recebimento.
Fluxo principal | 1. O administrador solicita o envio. 2. O sistema consolida os dados. 3. O sistema envia os relatórios à ANCINE. 4. O sistema recebe confirmação.
Fluxo Alternativo | 4a. Confirmação não recebida: O sistema permite reenvio.
Fluxo Exceção | 3a. Falha de conexão com a ANCINE: O sistema registra erro.

Identificação | CU-09
-- | --
Função | Permite que a ANCINE envie a lista oficial de filmes disponíveis.
Atores | Agente ANCINE
Pré-condição | Lista oficial atualizada.
Pós-condição | Lista armazenada no sistema.
Fluxo principal | 1. A ANCINE envia a lista oficial. 2. O sistema recebe os dados. 3. O sistema atualiza a base interna.
Fluxo Alternativo | 2a. Lista já atualizada: O sistema apenas confirma.
Fluxo Exceção | 2b. Erro no envio: O sistema rejeita os dados.

Identificação | CU-10
-- | --
Função | Permite que a ANCINE receba a lista de filmes escolhidos para exibição.
Atores | Agente ANCINE
Pré-condição | Administrador selecionou filmes da lista oficial.
Pós-condição | ANCINE registra os títulos exibidos.
Fluxo principal | 1. O sistema consolida os títulos selecionados. 2. O sistema envia a lista para a ANCINE. 3. A ANCINE confirma o recebimento.
Fluxo Alternativo | 3a. Confirmação pendente: O sistema mantém status aguardando.
Fluxo Exceção | 2a. Falha de transmissão: O sistema registra erro.

Identificação | CU-11
-- | --
Função | Permite que a Instituição de Pagamento gerencie o processamento do pagamento.
Atores | Instituição de Pagamento
Pré-condição | Cliente confirmou a compra do ingresso.
Pós-condição | Pagamento autorizado ou recusado com retorno ao sistema.
Fluxo principal | 1. O sistema envia os dados da transação. 2. A Instituição de Pagamento valida os dados. 3. A transação é processada. 4. A Instituição de Pagamento retorna o status. 5. O sistema confirma ou cancela a compra.
Fluxo Alternativo | 2a. Dados inválidos: A transação é rejeitada.
Fluxo Exceção | 3a. Falha de comunicação: O sistema informa indisponibilidade temporária.

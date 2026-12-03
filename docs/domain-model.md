# CNT Gestor — Modelo de Domínio

## 1. Objetivo e escopo

O CNT Gestor tem como objetivo auxiliar no controle administrativo de canetas aplicadoras reutilizáveis de insulina, abrangendo o acompanhamento dos pacientes, o registro de tratamentos, a gestão de estoque, as dispensações e o histórico de ocorrências.

O sistema contempla:

- Cadastro e acompanhamento de pacientes.
- Cadastro de tipos de insulina e modelos de caneta.
- Associação entre modelos de caneta e tipos de insulina compatíveis.
- Controle da situação dos tipos de insulina e modelos de caneta.
- Histórico de tratamentos.
- Controle de estoque por lote.
- Registro de entradas, saídas, segregações, liberações e ajustes de estoque.
- Registro de dispensações realizadas pela instituição responsável pelo estoque e por instituições externas.
- Controle da quantidade de canetas utilizáveis em posse dos pacientes.
- Registro de ocorrências que tornam quantidades não utilizáveis.
- Controle do prazo administrativo para substituição.
- Acompanhamento das necessidades e do atendimento dos pacientes.
- Histórico e rastreabilidade das operações.

O controle abrange exclusivamente as canetas aplicadoras reutilizáveis. Não fazem parte do escopo o estoque de insulinas, refis, agulhas ou outros materiais.

As canetas serão controladas por quantidade e lote, sem identificação individual das unidades físicas.

## 2. Tipos de insulina e modelos de caneta

O sistema deverá permitir o cadastro de novos tipos de insulina e modelos de caneta, sem depender exclusivamente dos modelos inicialmente utilizados.

Os tipos de insulina e os modelos de caneta serão cadastros independentes. Um tipo poderá estar associado a um ou mais modelos, e um modelo poderá ser compatível com um ou mais tipos.

Um tipo de insulina poderá ser cadastrado mesmo que ainda não exista modelo de caneta compatível. Entretanto, o sistema deverá impedir sua inclusão em um novo tratamento enquanto não houver modelo compatível ativo, alertando o operador.

### 2.1. Modelos iniciais

| Modelo de caneta | Insulinas compatíveis |
|---|---|
| NPH/Regular | NPH e Regular |
| Glargina/Lantus | Glargina |

NPH e Regular utilizam o mesmo modelo físico de caneta. Quando ambas estiverem prescritas, serão necessárias duas unidades do modelo NPH/Regular.

### 2.2. Cálculo da necessidade

A quantidade necessária será calculada automaticamente com base nos tipos de insulina do tratamento vigente e nos modelos compatíveis.

| Tratamento prescrito | NPH/Regular | Glargina/Lantus |
|---|---:|---:|
| NPH | 1 | 0 |
| Regular | 1 | 0 |
| NPH + Regular | 2 | 0 |
| Glargina | 0 | 1 |
| Glargina + Regular | 1 | 1 |

A tabela representa a configuração inicial.

A necessidade atual deverá ser comparada com a quantidade de canetas utilizáveis que o paciente possui, considerando cada modelo separadamente.

A quantidade a dispensar será calculada pelo sistema. O operador não deverá definir livremente a necessidade do paciente.

O estoque disponível limita a quantidade que pode ser efetivamente entregue. Quando insuficiente, o sistema deverá permitir atendimento parcial e manter a quantidade restante como pendência.

### 2.3. Situação dos tipos de insulina e modelos de caneta

Os tipos de insulina e modelos de caneta possuirão situação cadastral ativa ou inativa.

- Cadastros ativos poderão ser utilizados nas operações permitidas pelo sistema.
- Cadastros inativos permanecerão disponíveis para consulta e preservação do histórico, mas não poderão ser utilizados em novas operações.
- A inativação não excluirá o cadastro nem seus relacionamentos históricos.
- A reativação restabelecerá a possibilidade de utilização do cadastro, sem modificar registros anteriores.

A situação de um tipo de insulina e a situação de um modelo de caneta serão independentes. A reativação de um não implicará a reativação automática do outro.

A alteração de situação deverá registrar o operador responsável, a data e hora, a situação anterior, a nova situação e uma justificativa.

## 3. Conceitos do domínio

### 3.1. Paciente

Pessoa cadastrada para controle das necessidades, posse e dispensações de canetas.

O cadastro deverá conter:

- Nome.
- Data de nascimento.
- CPF.
- CNS.

Pelo menos um entre CPF e CNS deverá ser informado. Os documentos deverão ser únicos quando presentes. A ausência de um documento será representada por valor nulo, nunca por texto vazio.

O cadastro da pessoa será único e independente da UBS de acompanhamento ou da instituição que realiza uma dispensação.

O sistema deverá distinguir:

- Situação cadastral.
- Acompanhamento territorial.
- Posse de canetas.
- Necessidade atual de canetas.

A situação cadastral poderá ser `active`, `inactive` ou `merged`.

Um paciente poderá estar ativo sem acompanhamento territorial vigente. Isso não apaga seu histórico nem sua posse.

### 3.2. Acompanhamento territorial

Representa o período em que o paciente está vinculado à área de uma UBS para fins de acompanhamento.

Cada período deverá registrar a UBS e as datas de início e término.

Regras:

- O paciente poderá ter, no máximo, um acompanhamento vigente.
- A mudança para outra UBS encerra o período anterior e inicia outro imediatamente.
- O encerramento do acompanhamento ocorre quando o paciente sai da área de cobertura da UBS.
- O retorno à mesma UBS cria um novo período; não reabre o anterior.
- O encerramento do acompanhamento não altera a posse nem o histórico de dispensações.
- Um paciente ativo poderá permanecer sem acompanhamento vigente.
- Pacientes sem acompanhamento não serão contabilizados como pendências de atendimento local.

O acompanhamento territorial não determina a instituição responsável por uma dispensação.

### 3.3. Tipo de insulina

Representa um tipo de insulina utilizado nos tratamentos registrados.

Os tipos serão cadastráveis e independentes dos modelos de caneta.

Cada tipo possuirá situação ativa ou inativa. Tipos inativos permanecerão disponíveis para consulta nos tratamentos e registros históricos, mas não poderão ser utilizados em novos tratamentos ou associações operacionais.

### 3.4. Modelo de caneta

Representa um modelo físico de caneta reutilizável.

O cadastro deverá contemplar identificação, marca, situação e associação com os tipos de insulina compatíveis.

A associação entre modelos e insulinas será utilizada no cálculo automático da necessidade.

Modelos inativos permanecerão disponíveis para consulta e preservação do histórico, mas não poderão ser utilizados em novas operações, incluindo novos lotes, recebimentos, dispensações e movimentações de estoque.

A desativação não excluirá o modelo, suas associações, lotes ou movimentações anteriores. Eventual saldo existente permanecerá registrado, mas indisponível para novas operações enquanto o modelo estiver inativo.

A reativação permitirá que o modelo volte a ser utilizado, respeitando as demais regras do sistema.

### 3.5. Tratamento

Representa os tipos de insulina prescritos para o paciente durante determinado período.

Cada registro deverá conter:

- Paciente.
- Tipos de insulina prescritos.
- Data de início da vigência.
- Data de término, quando aplicável.
- Nome do médico prescritor.
- CRM e UF do prescritor.
- Operador responsável pelo registro.
- Data e hora do registro.
- Observação, quando necessária.

Toda alteração deverá ser realizada mediante apresentação de prescrição.

A data de início da vigência representa quando o tratamento passou a valer, independentemente da data do lançamento no sistema.

Os tratamentos anteriores deverão permanecer disponíveis para consulta.

O sistema registra informações administrativas da prescrição, mas não prescreve nem avalia a adequação clínica do tratamento.

Novos tratamentos deverão utilizar tipos de insulina ativos e que possuam ao menos um modelo de caneta compatível ativo. Tipos inativos poderão permanecer nos registros de tratamentos anteriores.

### 3.6. Lote

Representa um lote de fabricação de determinado modelo de caneta.

O lote deverá possuir código de identificação e modelo de caneta. A data de fabricação será obrigatória para lotes recebidos no estoque local. Para registros externos ou históricos, poderá permanecer desconhecida.

A validade do fabricante deverá ser registrada quando disponível.

Um mesmo lote poderá ser recebido em diferentes entregas. Cada recebimento constituirá uma movimentação independente, preservando sua data e quantidade.

A validade do fabricante é independente do prazo administrativo de três anos aplicado à posse do paciente.

### 3.7. Estoque e movimentação

O estoque local será controlado por modelo de caneta e lote.

O controle deverá distinguir:

- **Saldo disponível:** unidades que podem ser utilizadas em novas dispensações.
- **Saldo segregado:** unidades fisicamente mantidas sob controle, mas bloqueadas para dispensação enquanto aguardam avaliação ou destinação.
- **Saídas efetivas:** unidades que deixaram o estoque local por devolução, transferência, perda ou outro motivo registrado.

Toda movimentação deverá conter:

- Tipo de operação.
- Lote.
- Quantidade.
- Data efetiva.
- Data e hora do registro.
- Operador responsável.
- Origem ou destino, quando aplicável.
- Motivo e justificativa, quando necessários.

As entradas poderão representar recebimentos de fornecedores, CAF, Estado ou outras instituições.

As saídas poderão representar:

- Dispensações a pacientes.
- Devoluções a fornecedores ou instituições de origem.
- Transferências destinadas a outras instituições.
- Perdas.
- Retiradas por defeito, quebra ou dano.
- Outras situações justificadas.

Os ajustes poderão representar divergências de inventário ou correções de saldo. Ajustes exigem justificativa e operador responsável. Não há exigência de aprovação por um segundo operador.

A quantidade disponível deverá refletir as movimentações registradas. Não será permitido concluir uma operação que resulte em saldo negativo.

Correções não deverão apagar ou sobrescrever silenciosamente movimentações anteriores.

#### 3.7.1. Segregação de unidades

A segregação representa a retirada de unidades do saldo disponível sem que elas necessariamente tenham deixado fisicamente o estoque local.

Poderá ocorrer, por exemplo, quando o responsável pela conferência identificar defeito de fabricação, avaria ou suspeita de não conformidade.

As unidades segregadas:

- Não poderão ser dispensadas.
- Deverão permanecer vinculadas ao modelo e lote de origem.
- Deverão ter quantidade, motivo, operador e data registrados.
- Permanecerão separadas do saldo disponível.
- Poderão posteriormente ser liberadas, devolvidas ou receber outra destinação registrada.

A liberação de unidades segregadas deverá ser registrada como movimentação própria, identificando o operador, a data e a justificativa. Após a liberação, as unidades retornarão ao saldo disponível.

A segregação não será tratada como saída definitiva do estoque.

#### 3.7.2. Saídas definitivas

A saída definitiva representa a retirada efetiva de unidades do estoque local.

Deverá possuir motivo identificado, como devolução, transferência, perda, defeito, quebra, dano ou outro motivo justificado.

Toda devolução deverá identificar obrigatoriamente o destinatário, que deverá ser uma instituição ou fornecedor previamente identificado no registro da operação.

Quando uma unidade segregada receber destinação definitiva, a saída deverá ser registrada a partir do saldo segregado, preservando a relação com a segregação de origem.

A saída definitiva reduzirá o saldo físico correspondente. Não deverá ser confundida com uma simples segregação.

### 3.8. Dispensação

Representa o recebimento de uma ou mais canetas por um paciente.

Uma dispensação poderá conter diferentes modelos e lotes.

O registro deverá identificar:

- Paciente.
- Instituição fornecedora.
- Data efetiva da dispensação ou recebimento, quando conhecida.
- Operador responsável pelo lançamento.
- Data e hora do lançamento.
- Itens, modelos, lotes quando conhecidos e quantidades.

As dispensações realizadas pela instituição responsável pelo estoque local:

- Deverão identificar o lote.
- Deverão movimentar o estoque local.
- Deverão utilizar somente unidades disponíveis.
- Deverão registrar apenas as quantidades efetivamente entregues.

As dispensações realizadas por instituições externas:

- Deverão ser registradas no histórico do paciente.
- Deverão identificar a instituição fornecedora quando conhecida.
- Poderão registrar lote quando conhecido.
- Deverão permitir informar a data de recebimento.
- Não movimentarão o estoque local.

As origens poderão incluir a própria instituição responsável pelo estoque, outras UBS, CAF, Estado, outro município ou outras instituições.

O sistema deverá permitir registros retroativos, preservando a diferença entre a data efetiva e a data do lançamento.

Quando a data efetiva for desconhecida, ela permanecerá nula. O sistema não deverá inventá-la.

### 3.9. Registros históricos incompletos

O sistema deverá permitir cadastrar quantidades recebidas anteriormente mesmo quando não houver informações completas.

Poderão ser registrados, no mínimo:

- Paciente.
- Modelo da caneta.
- Quantidade conhecida.
- Data, lote e instituição, quando conhecidos.

A ausência de informações deverá ser representada por valores nulos.

Quando houver apenas a informação de que o paciente possui determinada quantidade utilizável, essa quantidade deverá ser considerada no cálculo da posse.

Uma data desconhecida não poderá ser estimada pelo sistema. Consequentemente, o prazo administrativo daquela quantidade permanecerá indeterminado até que exista uma referência temporal confiável.

O registro histórico poderá ser complementado posteriormente, preservando a rastreabilidade da alteração.

### 3.10. Posse do paciente

A posse representa a quantidade de canetas atribuída ao paciente por dispensações internas, externas ou registros históricos.

A posse será calculada por modelo e, sempre que possível, por lote e dispensação de origem.

O sistema deverá distinguir:

- Quantidade historicamente recebida.
- Quantidade ainda utilizável.
- Quantidade afetada por ocorrências.
- Quantidade cujo prazo administrativo foi cumprido.
- Quantidade com elegibilidade temporal indeterminada.

Não haverá identificação individual das canetas.

O saldo utilizável será obtido a partir das quantidades recebidas, das ocorrências registradas e do prazo administrativo.

### 3.11. Ocorrência

Representa uma situação em que determinada quantidade de canetas deixa de ser utilizável pelo paciente.

O sistema não precisará distinguir operacionalmente canetas perdidas de canetas danificadas para o cálculo da posse. O que importa é se a quantidade continua utilizável.

O registro deverá conter:

- Paciente.
- Data da ocorrência, quando conhecida.
- Operador responsável.
- Data e hora do registro.
- Itens afetados e respectivas quantidades.
- Dispensação de origem de cada quantidade afetada.
- Observação ou referência documental, quando necessária.

Uma ocorrência poderá afetar quantidades de diferentes dispensações.

O operador deverá selecionar a dispensação de origem e informar a quantidade afetada. Não será necessário identificar cada caneta física.

A quantidade afetada não poderá superar o saldo utilizável daquela origem.

A ocorrência reduz a posse utilizável, mas não movimenta o estoque da instituição responsável pelo estoque local.

### 3.12. Reposição

Representa o recebimento de novas canetas após perda, dano ou cumprimento do prazo administrativo.

A ocorrência e a reposição serão registros independentes. Uma ocorrência não deverá gerar automaticamente uma dispensação.

A regra de fornecimento é:

| Situação | Responsável pelo fornecimento |
|---|---|
| Primeira dispensação | UBS |
| Substituição regular após três anos | UBS |
| Reposição antecipada por perda ou dano, com autorização exigida | Estado |

A reposição antecipada por perda ou dano deverá observar o procedimento de solicitação ao Estado e a documentação exigida, incluindo Boletim de Ocorrência conforme o procedimento operacional informado.

A autorização estadual deverá ser registrada e vinculada à ocorrência.

Quando o Estado fornecer a substituta:

- O recebimento será registrado como dispensação externa.
- A instituição fornecedora será identificada como Estado.
- A data de recebimento será registrada quando conhecida.
- Não haverá saída do estoque local da UBS.
- A nova quantidade terá seu próprio ciclo de elegibilidade.

A solicitação ou autorização não deverá ser confundida com o recebimento efetivo da reposição.

## 4. Regras de negócio

### 4.1. Necessidade e posse

A necessidade atual é calculada pelo tratamento vigente.

A posse utilizável é calculada a partir das dispensações e ocorrências, considerando o prazo administrativo.

A necessidade e a posse deverão ser comparadas separadamente por modelo de caneta.

A quantidade necessária para atendimento corresponde ao déficit entre a necessidade atual e a quantidade utilizável em posse.

A alteração do tratamento não apaga a posse anterior.

Canetas de modelos que deixaram de ser necessários permanecem no histórico e continuam sujeitas às regras de utilização e prazo.

Quando uma alteração de tratamento exigir um modelo diferente que o paciente não possua em quantidade suficiente, a necessidade desse novo modelo poderá ser atendida imediatamente, sem aguardar o ciclo de três anos do modelo anterior.

### 4.2. Prazo administrativo de três anos

O prazo administrativo de substituição é controlado por quantidade e por registro de dispensação, sem identificação individual das unidades físicas.

Cada quantidade dispensada terá sua própria referência temporal.

A data efetiva da dispensação ou do recebimento será utilizada como referência operacional para o cálculo do prazo.

Dispensações realizadas em datas diferentes terão ciclos independentes, mesmo quando referentes ao mesmo paciente e modelo.

Quando uma quantidade completar três anos:

- Deixará automaticamente de ser considerada utilizável.
- Deixará de compor a posse utilizável do paciente.
- Será considerada vencida para fins do controle administrativo.
- A necessidade de reposição será recalculada conforme o tratamento vigente.
- O registro histórico será preservado.

Essa regra representa o prazo administrativo de substituição, não uma afirmação sobre o estado físico da caneta.

Quando a data de recebimento for desconhecida, o sistema não poderá calcular o vencimento nem inventar uma referência temporal.

A elegibilidade não implica dispensação automática. A necessidade atual e a disponibilidade do estoque também deverão ser consideradas.

### 4.3. Ocorrências e reposições

Ocorrências reduzem a quantidade utilizável da dispensação de origem.

O prazo de três anos continuará associado à quantidade original e não será reiniciado por uma ocorrência.

Uma reposição efetivamente recebida será registrada como nova dispensação, com quantidade e referência temporal próprias.

A reposição antecipada por perda ou dano será fornecida pelo Estado mediante a autorização exigida. Não deverá ser registrada como saída do estoque local da UBS.

### 4.4. Dispensações parciais

O sistema deverá calcular automaticamente a quantidade necessária.

Quando o estoque local não for suficiente para atender integralmente uma necessidade elegível, será permitida a dispensação parcial.

Somente a quantidade efetivamente entregue será registrada como dispensada.

A quantidade restante continuará pendente.

O prazo administrativo começará somente para a quantidade efetivamente recebida pelo paciente.

### 4.5. Controle de estoque

O estoque será calculado a partir das movimentações registradas por modelo e lote, distinguindo saldo disponível e saldo segregado.

Uma movimentação deverá identificar operador responsável, data efetiva e data de registro.

Ajustes exigem justificativa obrigatória e preservação do histórico.

A devolução ou transferência destinada a outra instituição não gera automaticamente uma entrada em outro estoque.

Unidades segregadas não poderão ser dispensadas enquanto permanecerem nessa condição.

A liberação de unidades segregadas e sua destinação definitiva deverão ser registradas separadamente.

Unidades defeituosas, danificadas ou sem condições de utilização não serão descartadas pela instituição responsável pelo estoque. Sua destinação deverá ser registrada por meio de devolução ou outro procedimento aplicável, com identificação obrigatória do destinatário quando houver devolução.

### 4.6. Ativação, desativação e reativação de tipos e modelos

A situação ativa ou inativa deverá ser respeitada em todas as operações.

Para tipos de insulina:

- Tipos ativos poderão ser utilizados em novos tratamentos e associações compatíveis.
- Tipos inativos não poderão ser incluídos em novos tratamentos ou novas associações.
- Registros históricos que utilizem tipos inativos permanecerão disponíveis para consulta.

Para modelos de caneta:

- Modelos ativos poderão ser utilizados em novas operações de estoque e dispensação.
- Modelos inativos não poderão receber novos lotes, entradas, saídas, dispensações, segregações, liberações ou ajustes.
- O saldo existente permanecerá registrado, mas indisponível para movimentações enquanto o modelo estiver inativo.
- Registros históricos que utilizem modelos inativos permanecerão disponíveis para consulta.

A desativação não realizará baixa automática de estoque nem excluirá lotes ou movimentações.

A reativação restabelecerá a possibilidade de novas operações, sem alterar o histórico anterior.

A reativação de um tipo não reativará automaticamente os modelos associados. Da mesma forma, a reativação de um modelo não reativará automaticamente os tipos associados.

Toda alteração de situação deverá identificar o operador, a data e hora, a situação anterior, a nova situação e a justificativa.

A decisão de desativar ou reativar um cadastro será administrativa e ficará a critério do operador autorizado. O sistema deverá garantir a consistência das operações, sem tentar avaliar a conveniência administrativa da decisão.

### 4.7. Classificação do atendimento

O sistema deverá permitir identificar, entre os pacientes acompanhados pela UBS:

- Pacientes com necessidade integralmente atendida.
- Pacientes com necessidade pendente e sem atendimento.
- Pacientes parcialmente atendidos.
- Pacientes sem necessidade pendente.

A classificação deverá considerar o tratamento vigente, a posse utilizável e as quantidades efetivamente dispensadas.

Pacientes sem acompanhamento vigente não serão contabilizados como pendências locais, embora seu histórico permaneça disponível.

Os indicadores deverão apresentar quantidades necessárias, dispensadas e pendentes por modelo.

### 4.8. Inativação cadastral

A inativação cadastral é independente do encerramento do acompanhamento territorial.

A inativação deverá registrar motivo controlado, operador, data efetiva e data/hora do registro. Quando o motivo for `other`, será obrigatória uma descrição.

A inativação deverá encerrar automaticamente o acompanhamento territorial vigente.

O paciente inativo não poderá receber novas dispensações nem realizar operações normais no sistema.

A inativação não apagará histórico nem gerará devolução automática de canetas ao estoque.

### 4.9. Falecimento

O falecimento deverá possuir procedimento próprio.

O registro deverá preservar:

- Data do óbito, quando conhecida.
- Data e hora do registro.
- Operador responsável.
- Motivo de alteração cadastral correspondente a falecimento.

O paciente passará à situação inativa, terá o acompanhamento vigente encerrado e ficará impedido de novas operações.

O falecimento não gera devolução automática de canetas ao estoque.

Um registro equivocado de falecimento exigirá correção formal e rastreável. Não deverá ser tratado como reativação cadastral comum.

### 4.10. Reativação cadastral

Somente pacientes inativos poderão ser reativados pelo procedimento normal.

A reativação deverá:

- Exigir justificativa controlada.
- Exigir descrição quando o motivo for `other`.
- Identificar o operador e o momento do registro.
- Exigir a indicação da UBS de acompanhamento.
- Criar um novo período de acompanhamento.
- Preservar os períodos anteriores.
- Ser executada de maneira atômica.

Cadastros incorporados por unificação não poderão ser reativados.

Pacientes inativados por falecimento não poderão ser reativados pelo fluxo normal.

### 4.11. Unificação de cadastros

A unificação será permitida somente entre cadastros ativos que tenham sido confirmados como pertencentes à mesma pessoa.

O procedimento deverá:

- Exigir confirmação explícita da identidade.
- Permitir escolher o cadastro principal.
- Apresentar resumo dos dados e históricos envolvidos antes da confirmação.
- Preservar a origem dos registros históricos.
- Ser executado de maneira atômica.
- Marcar o cadastro incorporado como `merged`.
- Fazer o cadastro incorporado apontar para o cadastro principal.
- Impedir novas operações no cadastro incorporado, mantendo-o consultável.

Cadastros inativos deverão ser avaliados e regularizados antes de uma eventual unificação. Um cadastro com falecimento registrado não poderá ser reativado para viabilizar a unificação.

## 5. Histórico e rastreabilidade

As operações deverão preservar a diferença entre a data efetiva do evento e a data em que ele foi registrado.

Toda movimentação de estoque deverá identificar o operador responsável.

O sistema deverá permitir consultar:

- Entradas, saídas, segregações, liberações e ajustes de estoque.
- Motivos das saídas e destinações registradas.
- Origem ou destino das movimentações.
- Saldos disponíveis e segregados por modelo e lote.
- Dispensações por paciente, modelo, lote, instituição e período.
- Dispensações externas e registros históricos.
- Tratamentos e alterações.
- Médico prescritor e operador responsável pelo registro.
- Quantidades recebidas, utilizáveis, afetadas por ocorrências e vencidas.
- Ocorrências e autorizações de reposição.
- Reposições efetivamente recebidas.
- Acompanhamento territorial.
- Alterações de situação cadastral dos pacientes.
- Alterações de situação dos tipos de insulina e modelos de caneta.
- Unificações de cadastro.
- Elegibilidade para nova dispensação.

Correções deverão preservar o registro original e permitir identificar o que foi corrigido, por quem e quando.

As alterações de situação dos cadastros deverão preservar o histórico de ativações, desativações e reativações, incluindo operador, data e hora, situação anterior, nova situação e justificativa.

## 6. Limites do sistema

Não fazem parte do escopo:

- Controle de estoque de insulinas, refis ou agulhas.
- Identificação individual de cada caneta física.
- Controle do conteúdo ou utilização dos refis.
- Registro de aplicações de insulina.
- Prescrição ou decisão clínica sobre o tratamento.
- Avaliação da adequação clínica dos tratamentos.
- Substituição dos procedimentos e responsabilidades dos profissionais de saúde.

## 7. Pontos de implementação que exigem detalhamento técnico

Os seguintes pontos não reabrem decisões de negócio já tomadas. São detalhes técnicos a serem definidos durante a implementação:

1. **Alocação de ocorrências sem identificação do lote:** quando houver mais de uma origem possível e não for possível identificar a dispensação exata, definir uma regra determinística de alocação entre os saldos disponíveis. O registro deverá preservar que a origem exata era desconhecida.
2. **Compatibilidade futura:** definir como o cadastro e o cálculo tratarão um tipo de insulina compatível com mais de um modelo de caneta. A configuração inicial permanece a descrita na seção 2.
3. **Classificação e indicadores:** transformar as categorias já definidas em consultas e critérios técnicos, sem alterar as regras de necessidade e posse.
4. **Correções de operações:** detalhar os mecanismos de estorno ou retificação que preservem os registros originais.
5. **Documentos:** avaliar armazenamento de referências ou arquivos de prescrições, Boletins de Ocorrência e autorizações estaduais.
6. **Restrições do banco de dados:** implementar e testar integridade referencial, unicidade, transações e índices necessários.
7. **Segregação e destinação:** definir os estados e as transições técnicas das unidades segregadas, garantindo que não sejam contabilizadas como disponíveis e que sua liberação ou saída definitiva seja rastreável.
8. **Histórico de situação cadastral:** definir a estrutura técnica para registrar ativações, desativações e reativações de tipos de insulina e modelos de caneta.

---

**Documento de referência:** este modelo descreve os conceitos e as regras de negócio do CNT Gestor. A estrutura de tabelas, atributos, chaves, restrições e relacionamentos será detalhada em `data-model.md`.
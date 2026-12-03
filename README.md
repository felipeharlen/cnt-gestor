# CNT Gestor

Sistema de gestão de estoque, movimentações e dispensação de canetas aplicadoras reutilizáveis de insulina no contexto da assistência farmacêutica na atenção básica.

## Visão geral

O CNT Gestor é um projeto voltado à organização e ao controle administrativo de canetas aplicadoras reutilizáveis de insulina.

A aplicação busca integrar o gerenciamento de estoque à gestão das necessidades dos pacientes, permitindo acompanhar dispensações, quantidades de canetas em posse dos pacientes, tratamentos vigentes e ocorrências que afetem a disponibilidade desses dispositivos.

O objetivo é proporcionar rastreabilidade, consistência dos registros e maior confiabilidade nos processos de gestão desses materiais.

## Escopo do sistema

O sistema contempla:

- Cadastro e acompanhamento de pacientes.
- Registro de tratamentos e respectivos históricos.
- Cadastro de tipos de insulina e modelos de caneta.
- Associação entre modelos de caneta e tipos de insulina compatíveis.
- Controle da situação dos cadastros de tipos de insulina e modelos de caneta.
- Cadastro de instituições fornecedoras e responsáveis por dispensações.
- Controle de estoque por modelo, lote e quantidade.
- Registro de entradas, saídas, segregações, liberações e ajustes de estoque.
- Histórico de dispensações, inclusive aquelas realizadas por instituições externas.
- Controle das quantidades de canetas em posse dos pacientes.
- Registro de ocorrências que afetem a quantidade utilizável pelos pacientes.
- Apuração das necessidades de canetas conforme o tratamento vigente.
- Acompanhamento dos critérios administrativos para novas dispensações.
- Histórico e rastreabilidade das operações.

O escopo está restrito às canetas aplicadoras reutilizáveis. O controle de insulinas, refis, agulhas e outros insumos não faz parte dos objetivos do sistema.

## Regras gerais do domínio

### Tipos de insulina e modelos de caneta

Os tipos de insulina e os modelos de caneta são cadastros independentes, relacionados conforme a compatibilidade entre eles.

Na configuração inicial, são considerados dois modelos:

| Modelo de caneta | Insulinas compatíveis |
|---|---|
| NPH/Regular | NPH e Regular |
| Glargina/Lantus | Glargina |

A necessidade de canetas é calculada automaticamente conforme os tipos de insulina presentes no tratamento vigente.

| Tratamento prescrito | NPH/Regular | Glargina/Lantus |
|---|---:|---:|
| NPH | 1 | 0 |
| Regular | 1 | 0 |
| NPH + Regular | 2 | 0 |
| Glargina | 0 | 1 |
| Glargina + Regular | 1 | 1 |

A tabela representa a configuração inicial do sistema.

### Necessidade e posse do paciente

A necessidade atual é determinada pelo tratamento vigente. A posse considera as quantidades recebidas anteriormente que ainda sejam utilizáveis.

A alteração do tratamento não elimina o histórico nem a posse anterior do paciente. A necessidade e a posse são comparadas separadamente por modelo de caneta.

Quando o estoque disponível for insuficiente para atender integralmente uma necessidade, o sistema deverá permitir atendimento parcial e manter a quantidade restante como pendência.

### Estoque e movimentações

O estoque local é controlado por modelo e lote, distinguindo:

- **Saldo disponível:** unidades que podem ser utilizadas em novas dispensações.
- **Saldo segregado:** unidades mantidas sob controle, mas bloqueadas para dispensação enquanto aguardam avaliação ou destinação.
- **Saídas efetivas:** unidades que deixaram o estoque local por devolução, transferência, perda ou outro motivo registrado.

As movimentações contemplam entradas, dispensações, segregações, liberações, saídas definitivas e ajustes.

A segregação não representa uma saída definitiva do estoque. As unidades segregadas poderão posteriormente ser liberadas ou receber outra destinação registrada.

### Dispensações externas

O histórico do paciente poderá conter dispensações realizadas pela instituição responsável pelo estoque local ou por instituições externas, como outras UBS, CAF, Estado e outros municípios.

As dispensações externas são consideradas no controle da posse e da necessidade do paciente, mas não movimentam o estoque local.

### Prazo administrativo

O prazo administrativo de referência para substituição é de três anos por ciclo de dispensação.

A data efetiva da dispensação ou do recebimento é utilizada como referência operacional. Quando a data histórica for desconhecida, o sistema não deverá atribuir uma data presumida; a elegibilidade temporal permanecerá indeterminada.

As regras completas do domínio estão documentadas em [Modelo de Domínio](docs/domain-model.md).

## Tecnologias

| Área | Tecnologia |
|---|---|
| Linguagem | Python 3.14 |
| API | FastAPI |
| ORM | SQLAlchemy 2.x |
| Servidor ASGI | Uvicorn |
| Banco de dados | SQLite (fase inicial) |
| Gerenciamento de dependências e ambiente | uv |
| Testes automatizados | pytest |
| Controle de versão | Git e GitHub |
| Ambiente de desenvolvimento | WSL 2, Ubuntu e Visual Studio Code |

A interface web está prevista para uma etapa posterior do desenvolvimento.

## Requisitos

Para configurar e executar o projeto, são necessários:

- Python 3.14.
- [uv](https://docs.astral.sh/uv/).
- Git.

## Configuração do ambiente

Clone o repositório e acesse seu diretório:

```bash
git clone git@github.com:felipeharlen/cnt-gestor.git
cd cnt-gestor
```

Sincronize o ambiente:

```bash
uv sync --locked
```

O comando cria ou atualiza o ambiente virtual e instala as dependências declaradas no `pyproject.toml`, respeitando as versões registradas no `uv.lock`.

As dependências de desenvolvimento, incluindo o pytest, também são instaladas por padrão.

A versão preferencial do Python é definida no arquivo `.python-version`.

## Execução

Inicie o servidor de desenvolvimento:

```bash
uv run uvicorn src.main:app --reload
```

A API ficará disponível em:

```text
http://127.0.0.1:8000
```

O endpoint de verificação de funcionamento pode ser acessado em:

```text
http://127.0.0.1:8000/health
```

A documentação interativa da API, disponibilizada pelo FastAPI, estará acessível em:

```text
http://127.0.0.1:8000/docs
```

## Testes

O projeto utiliza pytest para executar testes automatizados.

Para executar toda a suíte de testes:

```bash
uv run pytest
```

Os testes utilizam um banco SQLite em memória, isolado do banco de dados utilizado pela aplicação.

A infraestrutura de testes é responsável por criar as tabelas necessárias antes da execução e removê-las ao final.

## Gerenciamento de dependências

O projeto utiliza o uv para gerenciar as dependências e o ambiente virtual.

Adicionar uma dependência de produção:

```bash
uv add nome-do-pacote
```

Adicionar uma dependência de desenvolvimento:

```bash
uv add --dev nome-do-pacote
```

Remover uma dependência:

```bash
uv remove nome-do-pacote
```

Sincronizar o ambiente com a configuração do projeto:

```bash
uv sync
```

As alterações nas dependências devem ser acompanhadas da atualização e do versionamento dos arquivos `pyproject.toml` e `uv.lock`.

## Estrutura do projeto

```text
cnt-gestor/
├── docs/
│   ├── domain-model.md
│   └── data-model.md
│
├── src/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   └── health.py
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   └── config.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   └── db.py
│   │
│   └── models/
│       ├── __init__.py
│       └── institution.py
│
├── tests/
│   ├── conftest.py
│   └── test_institution.py
│
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
└── uv.lock
```

## Documentação

- [Modelo de Domínio](docs/domain-model.md)
- [Modelo de Dados](docs/data-model.md)

## Estado do desenvolvimento

**Estágio atual:** implementação inicial da camada de persistência e dos modelos ORM, com infraestrutura de testes automatizados estabelecida.

### Implementado

- Estrutura inicial da aplicação.
- Configuração da API com FastAPI.
- Endpoint de verificação de funcionamento (`/health`).
- Configuração da conexão com SQLite.
- Criação automática do diretório de dados.
- Classe-base declarativa do SQLAlchemy.
- Primeiro modelo ORM (`Institution`).
- Restrições de integridade e índice parcial de unicidade no modelo `Institution`.
- Infraestrutura de testes automatizados com pytest.
- Testes automatizados de criação, valores padrão e restrições de integridade da entidade `Institution`.
- Gerenciamento do ambiente e das dependências com uv.

### Próximas etapas

- Implementação dos demais modelos ORM.
- Definição dos relacionamentos e restrições de integridade.
- Configuração do Alembic para gerenciamento de migrações do banco de dados.
- Ampliação da cobertura de testes automatizados.
- Implementação das regras de negócio.
- Desenvolvimento dos endpoints REST.
- Desenvolvimento da interface web.
- Preparação para implantação.
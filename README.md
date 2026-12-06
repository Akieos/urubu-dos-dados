# urubu-dos-dados

Pipeline em Python e SQL projetada para ingestão confiável de fontes legislativas públicas (API de Dados Abertos da Câmara dos Deputados), acompanhada de um artefato de instrução (`SKILL.md`) para orientar agentes de IA na coleta e verificação automatizada de dados.

## Arquitetura e Fluxo
1. **Skill Definition (`skills/coletor_dados_abertos.md`)**: Documentação estruturada com contrato de dados, regras de validação e tratamento de exceções que serve como guia operacional para agentes autônomos.
2. **Coleta (`src/collector.py`)**: Requisição HTTP REST com normalização de payload e timestamp UTC.
3. **Gate de Verificação (`src/validator.py`)**: Valida completude, schema, tipagem e duplicidade em memória antes de liberar dados para o banco.
4. **Persistência & Auditoria (`src/storage.py`)**: Armazenamento relacional em SQLite com controle de idempotência (`INSERT OR IGNORE`), log de execuções (`pipeline_runs`) e consultas SQL analíticas.

## Como Executar
```bash
git clone [https://github.com/Akieos/urubu-dos-dados](https://github.com/Akieos/urubu-dos-dados)
cd urubu-dos-dados
pip install -r requirements.txt
python main.py

# Pipeline de Machine Learning Clássico — Predição de Status Acadêmico

Repositório de estudo e acompanhamento de aula focado na construção de um pipeline de Machine Learning clássico para prever o status acadêmico de estudantes (`Desistente`, `Matriculado` e `Graduado`) a partir de dados de ingresso, perfil demográfico, fatores socioeconômicos e desempenho acadêmico no 1º e 2º semestres.

Este repositório reúne minhas execuções e anotações de estudo a partir do material disponibilizado em aula.

## Créditos e Licença

O notebook original (`Parte_1_pipeline_machine_learning_classica.ipynb`), o arquivo de dependências (`requirements.txt`) e a base de dados (`StudentsDatabase.xlsx`) foram disponibilizados pela professora **Ana Raquel** como material didático para a aula.

* **Autoria original do código e material didático:** Ana Raquel (2026)
* **Licença:** MIT License (`Copyright (c) 2026 Ana Raquel`) — consulte o arquivo `LICENSE` para os termos completos

## Base de Dados e Exploração Inicial

A base utilizada é `StudentsDatabase.xlsx`, composta inicialmente por **4.424 registros** e **28 colunas**.

Na exploração inicial do notebook, o foco recai sobre variáveis de admissão, desempenho semestral e situação financeira/cadastral em relação ao `Status` do estudante:

* **Nota de admissão (`NotaAdmissao`):** Distribuição de densidade (`kdeplot`) segmentada por `Status`
* **Taxa de aprovação no 1º semestre (`ProporcaoAprovada1Sem`):** Relação entre `UnidadesCurriculares1SemestreAprovado` e `UnidadesCurriculares1SemestreInscrito` (com tratamento de divisão por zero via `np.nan`) visualizada por `boxplot`
* **Mensalidades em dia (`MensalidadesEmDia`):** Contagem (`countplot`) por `Status` (`0` = Não, `1` = Sim)
* **Histórico de devedor (`Devedor`):** Contagem (`countplot`) por `Status` (`0` = Não, `1` = Sim)

## Estrutura do Repositório

* `Parte_1_pipeline_machine_learning_classica.ipynb`: Notebook com a análise exploratória e as etapas do pipeline de Machine Learning
* `requirements.txt`: Dependências Python necessárias para reproduzir o ambiente
* `StudentsDatabase.xlsx`: Base de dados utilizada nas análises *(remova ou ajuste conforme a organização local/repositório)*
* `LICENSE`: Texto da licença MIT com o aviso de copyright original

## Como Executar

1. Crie e ative um ambiente virtual:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Linux / macOS
   # ou no Windows (PowerShell):
   # .venv\Scripts\Activate.ps1
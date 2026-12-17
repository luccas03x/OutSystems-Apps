# Aula 02 — App de projetos

Começo do **AppProjeto**, um sistema de controle de projetos de software. A aula monta o modelo de dados com entidades estáticas, as telas de cadastro, um painel com gráficos e a exportação para Excel.

## O que foi feito

- Novo app **AppProjeto**, do tipo **Traditional Web App**, com o ícone que está em [`materiais/AppProjeto-icone.jpg`](../materiais/AppProjeto-icone.jpg).
- Entidade **Projeto** criada à mão, atributo por atributo (`Nome`, `Descricao`, `DataInicio`).
- Telas de lista e detalhe geradas a partir da entidade, com busca, botão **Limpar Filtros** e ordenação.
- Cadastro de três projetos de exemplo: *Sistema de Recrutamento e Selecao*, *Sistema de Academia* e *Sistema de Restaurante*.
- **Entidades estáticas** `Prioridade` e `Status`, que funcionam como listas fixas de opções. Ligadas ao Projeto por `PrioridadeId` e `StatusId`, elas viram campos de seleção no formulário.
- Diagrama do modelo de dados (**AppProjetoDataModel**) no próprio Service Studio.
- Tela **Painel de Graficos** com dois gráficos de pizza do **OutSystemsCharts** e um botão **Exportar para Excel**.

## Modelo de dados

```mermaid
erDiagram
    Projeto }o--|| Prioridade : PrioridadeId
    Projeto }o--|| Status : StatusId
    Projeto {
        LongInteger Id PK
        Text Nome
        Text Descricao
        Date DataInicio
        PrioridadeIdentifier PrioridadeId FK
        StatusIdentifier StatusId FK
    }
    Prioridade {
        Integer Id PK
        Text Label
        Integer Order
        Boolean Is_Active
    }
    Status {
        Integer Id PK
        Text Label
        Integer Order
        Boolean Is_Active
    }
```

| Entidade estática | Registros |
|---|---|
| `Prioridade` | Baixa, Média, Alta |
| `Status` | Novo, EmProgresso, Finalizado |

## Telas

| Tela | O que faz |
|---|---|
| `Projetos` | **Lista de Projetos**: busca, Limpar Filtros, colunas Nome, Descrição, Prioridade, Status e Data Início |
| `ProjetoDetail` | **New Projeto**: formulário com Nome, Descrição, Data Início, Prioridade e Status |
| `Painel` | **Painel de Graficos**: projetos por prioridade e por status, e botão de exportar |

## Aggregates do painel

Os gráficos usam **Aggregates**, as consultas visuais do OutSystems, na ação `Preparation` da tela `Painel`.

| Aggregate | Fontes | Join | Agrupado por | Valor |
|---|---|---|---|---|
| `GetProjetoes` | Projeto, Prioridade | `Projeto.PrioridadeId = Prioridade.Id` (*With or Without*) | `Prioridade.Label` | `Count` de `Projeto.Id` |
| `GetProjetosPorStatus` | Projeto, Status | `Projeto.StatusId = Status.Id` (*With or Without*) | `Status.Label` | `Count` de `Projeto.Id` |

Em cada gráfico de pizza, o *Source Record List* é a lista do aggregate. O `Label` vira a fatia e o `Count`, o valor.

## Lógica: `ExportarParaExcel`

Screen Action do botão **Exportar para Excel** no Painel:

```
Start
  └─ RecordListToExcel1   Record List = GetProjetoes.List
  └─ Download             File Content = RecordListToExcel1.ExcelFile
                          File Name    = "Excel Projetos por Prioridade.xlsx"
End

AllExceptions
  └─ ExceptionFeedbackMessage
End
```

O mesmo botão também foi colocado na Lista de Projetos.

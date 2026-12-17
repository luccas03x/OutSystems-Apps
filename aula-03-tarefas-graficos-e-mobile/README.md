# Aula 03 — Tarefas, gráficos e mobile

O **AppProjeto** ganha tarefas dentro de cada projeto, uma regra de negócio para tarefas que estouram o orçamento de horas e um painel com três gráficos. No fim, os mesmos dados viram um app de celular e um app web reativo.

## O que foi feito

- Nova entidade **Tarefa**, ligada a `Projeto`, `Prioridade` e à nova entidade estática **StatusTarefa**.
- Telas de lista (**Listagem de Tarefas**) e detalhe (**New Tarefa**) e cadastro das tarefas do *Sistema de Academia*.
- Tela **PainelProjeto**: abre um projeto e mostra as tarefas dele numa tabela com checkbox, com os links **New Tarefa** e **Delete Selected Tarefas**. A nova tarefa abre num **popup** (`Projeto_Tarefa_PopupEditor`).
- Os projetos da lista passam a abrir o PainelProjeto.
- Regra no `Save` da tarefa: se as horas executadas passarem das estimadas, o status vira **EstourouOrcamento**.
- Status colorido na tabela: **Novo** em verde e os outros status em vermelho.
- Três gráficos no topo do PainelProjeto: *Qtd Tarefas por Status* (pizza), *Qtd Tarefas por Prioridade* (barras) e *Soma Tarefas por Status* (pizza).
- No formulário da tarefa, o campo **Projeto** foi para o topo e virou obrigatório.
- Entidades do AppProjeto marcadas como **Public** para outros apps usarem.
- Novo app **AppProjetoMobile** (*Phone App*), que reaproveita as entidades pelo **Manage Dependencies** e mostra a lista de projetos, as tarefas e um gráfico. O teste foi no **Preview in Devices** (iPhone 12 Mini).
- Novo app **AppProjetoReact** (*Reactive Web App*) com a entidade **Aluno**, usando os tipos `Email` e campos obrigatórios. A validação aparece sozinha no formulário (*This field is required.*).

## Modelo de dados

```mermaid
erDiagram
    Projeto }o--|| Prioridade : PrioridadeId
    Projeto }o--|| Status : StatusId
    Tarefa }o--|| Projeto : ProjetoId
    Tarefa }o--|| Prioridade : PrioridadeId
    Tarefa }o--|| StatusTarefa : StatusTarefaId
    Projeto {
        LongInteger Id PK
        Text Nome
        Text Descricao
        Date DataInicio
        PrioridadeIdentifier PrioridadeId FK
        StatusIdentifier StatusId FK
    }
    Tarefa {
        LongInteger Id PK
        Text Nome
        Text Descricao
        PrioridadeIdentifier PrioridadeId FK
        StatusTarefaIdentifier StatusTarefaId FK
        ProjetoIdentifier ProjetoId FK
        Integer HorasEstimadas
        Integer HorasExecutadas
    }
    Prioridade {
        Integer Id PK
        Text Label
    }
    Status {
        Integer Id PK
        Text Label
    }
    StatusTarefa {
        Integer Id PK
        Text Label
    }
```

| Entidade estática | Registros |
|---|---|
| `StatusTarefa` | Novo, EmProgresso, Finalizado, EstourouOrcamento |

As entidades estáticas também têm `Order` e `Is_Active`, como na aula 2.

## Lógica: `Save` da `TarefaDetail`

Fluxo gerado pelo OutSystems com o `If` e o `Assign` que entraram na aula:

```
Start
  └─ If Valid
       ├─ False → TarefaForm (Refresh) → Input_FocusFirstInvalid → End
       └─ True
            └─ If TarefaForm.Record.Tarefa.HorasExecutadas > TarefaForm.Record.Tarefa.HorasEstimadas
                 ├─ True  → Assign TarefaForm.Record.Tarefa.StatusTarefaId = Entities.StatusTarefa.EstourouOrcamento
                 └─ False
            └─ CreateOrUpdateTarefa (Source = TarefaForm.Record.Tarefa)
            └─ Feedback_Message
            └─ Destination MainFlow\Tarefas

AllExceptions
  └─ ExceptionFeedbackMessage → End
```

Para testar, foi cadastrada a *Tarefa que Atrasou*, com mais horas executadas que estimadas.

## Status colorido na tabela

Na célula *Status Tarefa* do PainelProjeto, um widget **If** escolhe qual Expression aparece:

```
If  Projeto_TarefaTable.List.Current.StatusTarefa.Id = Entities.StatusTarefa.Novo
    True  → Expression com o Label, em verde
    False → Expression com o Label, em vermelho
```

## Aggregates do PainelProjeto

Todos filtram as tarefas do projeto aberto (`Tarefa.ProjetoId = ProjetoId`).

| Aggregate | Join | Agrupado por | Valor | Gráfico |
|---|---|---|---|---|
| `GetTarefaPorProjetoPorStatus` | Tarefa *With or Without* StatusTarefa | `StatusTarefa.Label` | `Count` | Pizza *Qtd Tarefas por Status* |
| `GetTarefaPorProjetoPorPrioridade` | Tarefa *With or Without* Prioridade | `Prioridade.Label` | `Count` | Barras *Qtd Tarefas por Prioridade* |
| `GetSomaTarefasPorStatusPorProjeto` | Tarefa *With or Without* StatusTarefa | `StatusTarefa.Label` | `Sum` de horas | Pizza *Soma Tarefas por Status* |

## Telas

| App | Tela | O que faz |
|---|---|---|
| AppProjeto | `Tarefas` / `TarefaDetail` | Lista e cadastro de tarefas |
| AppProjeto | `PainelProjeto` | Projeto com gráficos e tabela de tarefas, popup de nova tarefa e exclusão em lote |
| AppProjetoMobile | `Projetoes` / `ProjetoDetail` | Lista de projetos no celular e detalhe com gráfico |
| AppProjetoMobile | `TarefaDetail` | Edição de tarefa no celular |
| AppProjetoReact | `Alunoes` / `AlunoDetail` | Cadastro de alunos com validação de e-mail e campos obrigatórios |

> No `GetSomaTarefasPorStatusPorProjeto`, o atributo somado não aparece legível no vídeo. Pelo nome do gráfico e pelos valores, deve ser a soma das horas das tarefas.

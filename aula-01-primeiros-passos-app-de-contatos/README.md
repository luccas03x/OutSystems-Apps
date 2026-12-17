# Aula 01 — Primeiros passos: app de contatos

Primeiro contato com o OutSystems: criação da conta gratuita, instalação do **Service Studio** e um app de contatos montado a partir de uma planilha do Excel, sem escrever código.

## O que foi feito

- Criação do ambiente pessoal gratuito (Personal Environment) no site da OutSystems e instalação do **Service Studio 11**.
- Novo app do tipo **Reactive Web App**, chamado **SP7XContato**.
- Importação da planilha [`Aplicacao_Playground_Contatos.xlsx`](../materiais/Aplicacao_Playground_Contatos.xlsx) direto para o banco de dados. O OutSystems cria as entidades a partir das abas da planilha (`Contact`, `City` e `State`) e já preenche os registros.
- Criação das telas de lista e de detalhe arrastando a entidade para o **MainFlow** (*Drag and drop a screen or entity to create a screen*).
- Tradução dos títulos das telas, como **Lista de Contatos**.
- Nova entidade **Aluno**, criada do zero, também virando telas de lista e cadastro.
- Personalização da tela de **Login**: imagem de fundo e textos em português (*Usuario*, *Senha*, *Lembrar meu acesso*), além da troca de cores no tema.
- Publicação com o **1-Click Publish** e teste no navegador.

## Modelo de dados

```mermaid
erDiagram
    Contact {
        LongInteger Id PK
        Text first_name
        Text last_name
        Text company_name
        Text city
        Text state
    }
    City {
        LongInteger Id PK
        Text Name
        Text Code
    }
    State {
        LongInteger Id PK
        Text Name
        Text Code
    }
    Aluno {
        LongInteger Id PK
        Text NomeDoAluno
        Text EmailDoAluno
    }
```

| Entidade | Origem | Registros |
|---|---|---|
| `Contact` | Aba *Contact* da planilha | 500 contatos (nome, sobrenome, empresa, cidade, estado) |
| `City` | Aba *City* da planilha | 11 cidades |
| `State` | Aba *State* da planilha | 11 estados |
| `Aluno` | Criada à mão no Service Studio | Cadastrada pelas telas |

> Na planilha, cidade e estado do contato são texto. As entidades `City` e `State` são importadas à parte e não têm ligação com `Contact`.

## Telas

| Tela | Tipo | O que faz |
|---|---|---|
| `Contacts` | Lista | Lista de Contatos com busca, ordenação pelas colunas e paginação |
| `ContactDetail` | Formulário | Cria e edita um contato |
| `Cities` / `CityDetail` | Lista e formulário | Cidades importadas |
| `Alunoes` / `AlunoDetail` | Lista e formulário | Cadastro de alunos (nome e e-mail) |
| `Login` | Tela do template | Login com imagem de fundo e textos em português |

> O nome `Alunoes` é o plural automático que o OutSystems gera em inglês para "Aluno".

## Ações geradas automaticamente

Para cada entidade, o OutSystems cria as **Entity Actions** sem precisar de código: `CreateContact`, `CreateOrUpdateContact`, `UpdateContact`, `GetContact`, `DeleteContact` e as equivalentes de `Aluno`, `City` e `State`. As telas geradas usam essas ações para salvar e apagar registros.

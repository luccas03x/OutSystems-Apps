<h1 align="center">Semana do Programador 7X — OutSystems</h1>

<p align="center">
  Apps feitos com OutSystems acompanhando as aulas do RafaOutSystems: um app de contatos e um sistema de controle de projetos, com versão web e mobile.
</p>

## 📌 Sobre

Fiz esses apps acompanhando as aulas da **Semana do Programador 7X**, do **RafaOutSystems**. Em três aulas, o curso apresenta o **OutSystems**, uma plataforma **low-code**: em vez de escrever o código linha por linha, o app é montado no **Service Studio** arrastando entidades, telas e blocos de lógica, e a plataforma gera e publica o código sozinha.

Como no OutSystems o projeto fica salvo num arquivo da própria plataforma, este repositório documenta o que foi construído em cada aula: modelo de dados, telas, aggregates e fluxos de lógica.

| Aula | Tema | O que foi construído |
|---|---|---|
| 1 | [**Primeiros passos: app de contatos**](aula-01-primeiros-passos-app-de-contatos/) | Ambiente e Service Studio, app **SP7XContato** importado de uma planilha, cadastro de alunos e tela de login personalizada |
| 2 | [**App de projetos**](aula-02-app-de-projetos/) | **AppProjeto** com projetos, entidades estáticas, painel de gráficos e exportação para Excel |
| 3 | [**Tarefas, gráficos e mobile**](aula-03-tarefas-graficos-e-mobile/) | Tarefas por projeto, regra de orçamento estourado, três gráficos, app de celular e app reativo |

As aulas também falam do mercado de OutSystems, de salários e de como começar na área.

## ✨ Funcionalidades

- Importação de dados de uma planilha do Excel direto para o banco.
- Telas de lista e cadastro geradas a partir das entidades, com busca, ordenação e paginação.
- Listas fixas de opções com **entidades estáticas** (prioridade e status).
- Painéis com gráficos de pizza e de barras a partir de **aggregates** agrupados.
- Exportação de dados para **Excel**.
- Tarefas por projeto com popup de cadastro e exclusão em lote.
- Status automático **EstourouOrcamento** quando as horas executadas passam das estimadas.
- Os mesmos dados num **app de celular** e num **app web reativo**.

## 📂 Organização das pastas

```
aula-01-primeiros-passos-app-de-contatos/   SP7XContato
aula-02-app-de-projetos/                    AppProjeto (projetos, painel e Excel)
aula-03-tarefas-graficos-e-mobile/          AppProjeto (tarefas), AppProjetoMobile e AppProjetoReact
materiais/
  Aplicacao_Playground_Contatos.xlsx        planilha importada na aula 1
  AppProjeto-icone.jpg                      ícone do AppProjeto
```

## ▶️ Como refazer

1. Crie uma conta gratuita (Personal Environment) no site da [OutSystems](https://www.outsystems.com/).
2. Instale o **Service Studio**.
3. Siga o README de cada aula. Na aula 1, a planilha da pasta `materiais` é importada para criar as entidades com os dados.

## 🛠️ Tecnologias

- OutSystems 11
- Service Studio
- Traditional Web, Reactive Web e Phone App
- OutSystemsCharts
- Excel

## 🧠 O que eu aprendi

- Criar e publicar apps no OutSystems com o **1-Click Publish**
- Modelar dados com **entidades**, **entidades estáticas** e relacionamentos, e ver tudo num diagrama
- Importar dados de uma planilha do Excel
- Gerar telas de lista e cadastro arrastando entidades
- Montar consultas com **aggregates**: joins, filtros, agrupamento, `Count` e `Sum`
- Criar lógica visual com `If`, `Assign`, `Download` e `Record List To Excel`
- Escrever expressões no **Expression Editor**
- Mostrar dados em gráficos com o **OutSystemsCharts**
- Reaproveitar entidades entre apps com **Public** e **Manage Dependencies**
- Fazer um app mobile e testar no **Preview in Devices**

## 🙏 Créditos

Esse é um projeto de estudo feito acompanhando as aulas da **Semana do Programador 7X**, do [**RafaOutSystems**](https://www.youtube.com/@RafaOutSystems) (Rafael Pereira). Os apps, a planilha de contatos e o ícone do AppProjeto vieram das aulas. OutSystems é marca da [OutSystems](https://www.outsystems.com/).

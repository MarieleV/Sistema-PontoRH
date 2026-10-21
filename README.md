<div align="center">
  <img src="https://img.icons8.com/fluency/96/clock--v1.png" alt="Ícone de Relógio" width="80"/>

  <h1>Sistema de Registro de Ponto Eletrônico</h1>

  <h3>PAC — Projeto de Aprendizagem Colaborativa Extensionista</h3>
  <p>
    <b>Curso de Engenharia de Software — Católica de Santa Catarina</b><br/>
    Professores orientadores: Luiz Carlos Camargo e Claudinei Dias
  </p>

  <p>
    <img src="https://img.shields.io/badge/status-front--end%20%2B%20documenta%C3%A7%C3%A3o-yellow?style=for-the-badge" alt="Status: front-end e documentação" />
    <img src="https://img.shields.io/badge/arquitetura-monol%C3%ADtica%20em%20camadas-blue?style=for-the-badge" alt="Arquitetura monolítica em camadas" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  </p>
  <p>
    <sub><b>Planejado para o back-end:</b></sub><br/>
    <img src="https://img.shields.io/badge/Node.js-64748B?style=flat-square&logo=node.js&logoColor=white" alt="Node.js (planejado)" />
    <img src="https://img.shields.io/badge/Express.js-64748B?style=flat-square&logo=express&logoColor=white" alt="Express.js (planejado)" />
    <img src="https://img.shields.io/badge/MySQL-64748B?style=flat-square&logo=mysql&logoColor=white" alt="MySQL (planejado)" />
    <img src="https://img.shields.io/badge/JWT-64748B?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT (planejado)" />
  </p>
</div>

---

<div align="center">

### 📑 Sumário

[Descrição Geral](#-descrição-geral) • [Status do Projeto](#-status-do-projeto) • [Gestão do Projeto](#-gestão-do-projeto) • [Objetivo Geral](#-objetivo-geral) • [Público-alvo](#-público-alvo-e-principais-funcionalidades) • [Justificativa](#-justificativa) • [Telas Principais](#%EF%B8%8F-telas-principais) • [Como Executar](#%EF%B8%8F-como-executar-o-front-end) • [Requisitos (RF e RNF)](#-requisitos-funcionais-rf) • [Arquitetura](#%EF%B8%8F-arquitetura-do-sistema) • [Fluxos de Negócio](#-fluxos-de-negócio-resumidos)

</div>

---

## 📄 Descrição Geral

O projeto propõe um sistema corporativo de **registro de ponto eletrônico**, focado em simplificar e organizar a gestão da jornada dos colaboradores.

A plataforma foi especificada para que:
- Funcionários registrem batidas de entrada, pausa, retorno e saída.
- Consultem o histórico de batidas.
- Enviem justificativas (ausência ou esquecimento).
- O RH monitore registros, aprove/rejeite justificativas, faça ajustes e exporte relatórios em PDF.

O sistema busca garantir **transparência, confiabilidade e agilidade** na gestão de frequência, com **segurança** e **controle de acesso** por perfil de usuário.

> Este repositório contém a **documentação completa do projeto** (requisitos, arquitetura, fluxos) e a **implementação do front-end**. O back-end está especificado, mas ainda não foi implementado. Veja o [Status do Projeto](#-status-do-projeto).

---

## 📊 Status do Projeto

<!-- AJUSTE: confira e atualize os status conforme o estado real de cada item. -->

| Item | Status |
| :--- | :--- |
| Levantamento de requisitos (RF e RNF) | ✅ Concluído |
| Protótipo de telas (Figma) | ✅ Concluído |
| Documentação de arquitetura e fluxos | ✅ Concluído |
| Front-end (React + Tailwind) | 🚧 Em desenvolvimento |
| Back-end (API, autenticação, regras de negócio) | 📋 Planejado |
| Banco de dados (MySQL) | 📋 Planejado |

---

## 🔗 Gestão do Projeto

| Ferramenta | Descrição e Acesso |
| :---: | :--- |
| 📌 **Trello** | [Quadro de Tarefas Kanban](https://trello.com/invite/b/68bb0c0ee781a1a13dde298f/ATTI167e8d398c9f79057de7b6074c39a4c0BEED7813/sistema-de-batida-de-ponto-pac) |
| 🧩 **Jira** | [Gestão Ágil e Backlog](https://mariele-silva.atlassian.net/jira/software/projects/SPP/code) |
| 🎨 **Figma** | [Protótipo e Design UI/UX](https://www.figma.com/design/sXEnL56V3endmL5zdTqlTx/Consulth-Gerencimento-de-Ponto?node-id=0-1&m=dev&t=shpo0fjc9OVQwWEU-1) |

---

## 🎯 Objetivo Geral

Disponibilizar uma plataforma **centralizada e automatizada** para registro de ponto, com os seguintes objetivos:
- Registro rápido (entrada, pausa, retorno e saída)
- Histórico acessível
- Envio de justificativas
- Painel de monitoramento
- Aprovação/rejeição de justificativas
- Ajustes manuais pelo RH
- Relatórios em PDF
- Segurança e autenticação baseada em perfis

---

## 👥 Público-alvo e Principais Funcionalidades

<table>
<tr>
<td width="50%" valign="top">

### 🧑‍💼 Colaboradores

- Registrar batidas (entrada, pausa, retorno e saída)
- Consultar histórico
- Navegar em calendário
- Enviar justificativas (atestado/documento ou esquecimento)
- Acompanhar status (pendente/aprovada/rejeitada)

</td>
<td width="50%" valign="top">

### 🛡️ RH / Administrador

- Dashboard de batidas
- Notificações de pontos ausentes ou inconsistentes
- Aprovar/rejeitar justificativas
- Ajustar registros manualmente
- Exportar relatórios em PDF
- Cadastrar novos colaboradores

</td>
</tr>
</table>

---

## 💡 Justificativa

O PAC foi desenvolvido com o objetivo de atender a uma necessidade identificada no setor de RH da empresa **CONSULTH Soluções Empresariais**: a falta de um sistema simples e confiável para registrar batidas de ponto, organizar justificativas de ausência e acompanhar a frequência de trabalho dos funcionários. A solução proposta visa reduzir retrabalho, padronizar o processo e oferecer mais agilidade no controle de horas.

---

## 📱 Descrição do App

O sistema é uma aplicação web em que os funcionários realizam batidas de entrada e saída, visualizam seus registros e enviam justificativas, enquanto o setor de RH — com acesso administrativo — consulta frequências, edita batidas, avalia justificativas e gera relatórios.

Nesta etapa do projeto, as telas do fluxo principal estão implementadas no front-end, conforme mostrado a seguir.

---

## 🖼️ Telas Principais

<div align="center">

#### Tela de Login
<img width="700" alt="Tela de Login" src="https://github.com/user-attachments/assets/29cbd8d7-ccb2-4c20-aafc-2fc9342fd6b6" />
<br/><sub>Permite que os usuários acessem o sistema por meio de e-mail e senha.</sub>

<br/><br/>

#### Tela de Batida de Ponto
<img width="700" alt="Tela de Batida de Ponto" src="https://github.com/user-attachments/assets/63266ccf-feef-4fa4-ae70-b0aaa9a05f64" />
<br/><sub>Possibilita o registro das entradas, saídas e intervalos do colaborador.</sub>

<br/><br/>

#### Tela de Ajuste de Ponto
<img width="700" alt="Tela de Ajuste de Ponto" src="https://github.com/user-attachments/assets/edbadc55-7709-44b5-8a91-c01b7ab5d8ad" />
<br/><sub>Permite que o colaborador envie uma solicitação de ajuste de ponto ao administrador, descrevendo sua justificativa e anexando documentos.</sub>

<br/><br/>

#### Tela de Gestão de Justificativas
<img width="700" alt="Tela de Gestão de Justificativas" src="https://github.com/user-attachments/assets/89a3d979-345d-44f8-ad12-0a29422f3170" />
<br/><sub>Fornece a visualização das listagens das justificativas negadas e aceitas, além das recentes.</sub>

<br/><br/>

#### Tela de Justificativas Aceitas
<img width="700" alt="Tela de Justificativas Aceitas" src="https://github.com/user-attachments/assets/287f50bb-2dff-41f6-836b-d682ab0b6783" />
<br/><sub>Exibe as justificativas aprovadas pelo RH.</sub>

</div>

---

## 📂 Estrutura do Repositório

<!-- AJUSTE: confira o conteúdo de cada pasta e descreva-o com precisão. -->

```text
.
├── SISTEMA-PONTO-DOCUMENTOS/   # Documentação do projeto
├── sistema-ponto/              # Front-end (React + Tailwind)
├── LICENSE
└── README.md
```

---

## ⚙️ Como Executar o Front-end

<!-- AJUSTE: confira o nome do script (npm start ou npm run dev) e se as telas usam dados simulados. -->

**Ferramentas necessárias:** Node.js, NPM e Git.

```bash
git clone https://github.com/MarieleV/Sistema-PontoRH.git
cd Sistema-PontoRH/sistema-ponto
npm install
npm run dev
```

> O back-end ainda não foi implementado. Portanto, a aplicação roda apenas com o front-end, sem persistência real de dados nem autenticação por JWT.

---

## ✅ Requisitos Funcionais (RF)

| Código | Descrição |
| :---: | :--- |
| **RF01** | O sistema deve permitir que colaboradores registrem ponto (entrada, pausa e saída). |
| **RF02** | O sistema deve armazenar data e hora em cada batida de ponto realizada. |
| **RF03** | O sistema deve permitir que o colaborador visualize o histórico de seus últimos registros. |
| **RF04** | O sistema deve permitir que os colaboradores enviem justificativas de ausência ou esquecimento de batida. |
| **RF05** | O sistema deve permitir que o RH visualize todas as solicitações de justificativas. |
| **RF06** | O sistema deve permitir que o RH aprove ou rejeite justificativas enviadas pelos colaboradores. |
| **RF07** | O sistema deve permitir ao RH ajustar manualmente batidas de ponto após aprovação de justificativa. |
| **RF08** | O sistema deve disponibilizar um dashboard simples para o RH visualizar registros por colaborador. |
| **RF09** | O sistema deve possibilitar a exportação de relatórios básicos em formato PDF. |
| **RF10** | O sistema deve registrar se uma justificativa foi aprovada ou rejeitada e mostrar o status ao colaborador. |
| **RF11** | O sistema deve permitir que o RH cadastre novos colaboradores. |

---

## 🔒 Requisitos Não Funcionais (RNF)

| Código | Descrição |
| :---: | :--- |
| **RNF01** | O sistema deve exigir autenticação via JWT para acesso de usuários. |
| **RNF02** | Os dados sensíveis devem ser protegidos por criptografia. |
| **RNF03** | O sistema deve oferecer controle de acesso baseado em perfis de usuário (colaborador e RH/administrador). |
| **RNF04** | O sistema deve ser compatível com diferentes dispositivos. |
| **RNF05** | O tempo de resposta das páginas não deve ultrapassar 5 segundos em condições normais. |
| **RNF06** | O sistema deve utilizar banco de dados MySQL para armazenamento de dados. |
| **RNF07** | O sistema deve estar disponível durante todo o período de expediente. |
| **RNF08** | O sistema deve apresentar mensagens de erro claras e compreensíveis. |

---

## 🏗️ Arquitetura do Sistema

O sistema foi projetado com **arquitetura monolítica em camadas**, garantindo separação lógica entre:

| Camada | Responsabilidade |
| :---: | :--- |
| **Apresentação (Front-end)** | Interface gráfica, envia requisições ao back-end e exibe resultados. |
| **Negócio (Back-end/Lógica)** | Aplica regras de negócio, incluindo: **Autenticação** (gerenciamento de usuários e segurança com JWT), **Registro de ponto** (marcação e validação de horários), **Gestão de usuários** e **Relatórios**. |
| **Dados (Banco de Dados)** | Armazenamento de usuários (funcionários e administradores), registros de batidas de ponto e relatórios. |

### Planejamento de Infraestrutura

| Camada | Tecnologia | Status |
| :--- | :--- | :---: |
| **Frontend** | JavaScript (React.js) + Tailwind CSS | 🚧 |
| **Backend** | Node.js com Express | 📋 |
| **Banco de Dados** | MySQL | 📋 |
| **Autenticação** | JWT (JSON Web Token) | 📋 |
| **Controle de Versão** | Git / GitHub | ✅ |

---

## 🔄 Fluxos de Negócio (resumidos)

<details>
<summary><b>🕐 Registro de Ponto</b></summary>
<br>

1. Colaborador faz login.
2. Registro de batida (entrada, pausa, retorno ou saída).
3. *(Planejado)* Validação de rede/IP e geolocalização antes de aceitar ou recusar o registro.

</details>

<details>
<summary><b>📝 Justificativa por Esquecimento</b></summary>
<br>

1. Colaborador informa data/hora.
2. RH recebe solicitação.
3. RH aprova/rejeita solicitação.
4. Se aprovada, sistema insere ponto manualmente com status "Ajustado".

</details>

<details>
<summary><b>📄 Justificativa com Documento</b></summary>
<br>

1. Colaborador envia arquivo (atestado).
2. RH aprova/rejeita.
3. Status refletido no histórico do colaborador.

</details>

---

## 🚀 Funcionalidades Futuras

<!-- AJUSTE: "Upload de documentos" aparece nos fluxos e na tela de ajuste. Confirme se o que falta é o armazenamento no back-end. -->

- [ ] Implementação do back-end (API REST, autenticação JWT e regras de negócio).
- [ ] Persistência em MySQL.
- [ ] Validação de IP e geolocalização.
- [ ] Upload e armazenamento de documentos (atestados e justificativas).
- [ ] Notificações automáticas (alertas de ponto não registrado, inconsistências, etc.).
- [ ] Relatórios avançados (Excel, filtros por setor/período).
- [ ] Logs detalhados de auditoria para fins legais.

<br>

<div align="center">
  <sub>Projeto de Aprendizagem Colaborativa Extensionista — Engenharia de Software, Católica de Santa Catarina</sub>
</div>

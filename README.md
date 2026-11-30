# 🌊 Instituto Maré Viva — Site Institucional e Painel Administrativo

**Projeto desenvolvido no contexto do Trainee Geral de Projetos 2026 da SofTeam — Empresa Júnior de Computação da Universidade Federal de Sergipe (UFS).**

## 📌 Sobre o projeto

O **Instituto Maré Viva** é uma organização não governamental ambiental de Aracaju/SE, dedicada à educação ambiental em escolas públicas e à realização de mutirões de limpeza em praias e manguezais.

Atualmente, o Instituto utiliza o Instagram como principal canal de divulgação e comunicação. Essa dependência dificulta a captação de voluntários, a divulgação de eventos e mutirões e o acesso de possíveis patrocinadores a informações institucionais.

Diante desse cenário, o projeto propõe o desenvolvimento de uma plataforma web composta por um site institucional e um painel administrativo, centralizando as informações da organização e facilitando a interação com voluntários, apoiadores e patrocinadores.

## 🎯 Objetivos

- **Fortalecer a presença digital:** centralizar as informações institucionais, projetos e ações do Instituto.
- **Facilitar o voluntariado:** disponibilizar formulário de inscrição e organizar os registros dos interessados.
- **Incentivar doações:** apresentar chave PIX e QR Code para facilitar as contribuições.
- **Ampliar a divulgação:** integrar as publicações do Instagram e disponibilizar notícias e eventos.
- **Promover autonomia administrativa:** permitir que a equipe do Instituto gerencie voluntários, notícias e eventos sem depender de programadores.

## ✨ Funcionalidades

### 🌐 Site institucional

- Página inicial responsiva e adaptada ao design fornecido pelo Instituto.
- Apresentação institucional, missão e projetos ambientais.
- Exibição de números de impacto.
- Galeria de fotos com ampliação de imagens (Lightbox).
- Seção de patrocínio com informações para possíveis parceiros.
- Formulário de inscrição de voluntários, com consentimento e tratamento de dados conforme a LGPD.
- Campos específicos para identificação do responsável legal quando o voluntário for menor de 18 anos.
- Seção de doações com chave PIX, QR Code e funcionalidade de cópia.
- Botão flutuante de acesso ao WhatsApp.
- Exibição das seis publicações mais recentes do Instagram.
- Destaque para próximos mutirões e notícias.

### 📰 Notícias e eventos

- Listagem pública e paginada de publicações.
- Filtros por categoria: notícias e eventos.
- Página individual para cada publicação.
- Endereços amigáveis (URLs).
- Metadados Open Graph para compartilhamento em redes sociais.
- Organização de eventos passados como eventos realizados.

### 🔐 Painel administrativo

- Autenticação por e-mail e senha.
- Recuperação de senha por e-mail.
- Controle de sessão e proteção de rotas.
- Gestão de voluntários:
  - Listagem e pesquisa;
  - Filtros por status e área de interesse;
  - Atualização do status das inscrições;
  - Exportação de registros em CSV.
- Gestão de publicações:
  - Cadastro e edição de notícias e eventos;
  - Salvamento de rascunhos;
  - Publicação e exclusão lógica;
  - Upload e compressão de imagens;
  - Registro de autoria e data de publicação.

## 🚀 Organização das entregas

O projeto está dividido em duas fases independentes:

| Fase | Objetivo | Principais entregas |
|---|---|---|
| **Fase 1 — MVP** | Presença digital, captação de voluntários e doações | Landing page, formulário de voluntariado, PIX, WhatsApp, Instagram, notificações e política de privacidade. |
| **Fase 2 — Autonomia administrativa** | Gerenciamento autônomo de informações | Autenticação, painel administrativo, gestão de voluntários, notícias e eventos e páginas públicas de publicações. |

### Marcos previstos

| Marco | Data prevista |
|---|---|
| Assinatura do contrato | 04/12/2026 |
| Kick-off | 07/12/2026 |
| Primeira entrega funcional | 18/12/2026 |
| Go-live da Fase 1 | 15/01/2027 |
| Entrega final | 26/02/2027 |

*As datas são previsões do documento de planejamento e dependem da assinatura contratual, disponibilização dos materiais e validações do cliente.*

## 🛠️ Stack tecnológica

A arquitetura proposta utiliza tecnologias separadas para frontend e backend.

| Camada | Tecnologias |
|---|---|
| Frontend | React, Vite e TypeScript |
| Roteamento | React Router |
| Estilização | Tailwind CSS |
| Formulários e validação | React Hook Form e Zod |
| Editor de conteúdo | TipTap |
| Backend | .NET 10 e C# |
| API | FastEndpoints |
| ORM | Entity Framework Core |
| Autenticação | ASP.NET Core Identity |
| Banco de dados | PostgreSQL |
| Infraestrutura | VPS Linux e Docker Compose |
| HTTPS | Caddy |
| CI/CD | GitHub Actions |
| Backup | PostgreSQL pg_dump |
| Integrações | API do Instagram (Meta), SMTP e WhatsApp (wa.me) |

### Ferramentas de desenvolvimento e qualidade

- **GitHub:** versionamento, Issues, Projects e integração contínua.
- **Figma:** apoio ao design das interfaces.
- **xUnit:** testes do backend.
- **Vitest:** testes do frontend.
- **Playwright:** testes automatizados de interface.
- **ESLint e Prettier:** padronização do código.
- **Lighthouse CI:** avaliação de desempenho e acessibilidade.

## 🏗️ Arquitetura proposta

A aplicação será organizada em duas partes principais:

- **Frontend:** responsável pela interface pública e pelo painel administrativo, consumindo os serviços disponibilizados pela API.
- **Backend:** responsável pelas regras de negócio, autenticação, gerenciamento dos dados, integrações externas e comunicação com o banco PostgreSQL.

O backend centraliza as operações sensíveis, incluindo o armazenamento de credenciais da integração com o Instagram e o gerenciamento das inscrições de voluntários.

## 📋 Metodologia de desenvolvimento

O projeto adota a metodologia ágil **Scrum**, com Sprints de duas semanas, organizadas em seis ciclos de desenvolvimento, além de uma Sprint 0 de preparação.

O acompanhamento prevê:

- Sprint Planning;
- Daily Scrum;
- Refinamento do Product Backlog;
- Sprint Review;
- Sprint Retrospective.

O planejamento contempla **34 itens no Product Backlog**, totalizando 124 Story Points, distribuídos entre as duas fases.

A gestão das atividades será realizada pelo GitHub Projects, com as seguintes etapas:

1. Backlog;
2. Pronto para Sprint;
3. Em andamento;
4. Em revisão/QA;
5. Concluído.

As atividades serão registradas como Issues, com histórias de usuário, critérios de aceite, prioridades, Story Points, responsáveis, Sprints e prazos.

## 🔒 Segurança e proteção de dados

A solução prevê:

- Comunicação protegida por HTTPS/TLS.
- Armazenamento seguro de senhas por meio de hash.
- Proteção contra tentativas excessivas de autenticação.
- Controle de acesso às funcionalidades administrativas.
- Encerramento automático de sessões após 30 minutos de inatividade.
- Proteção de variáveis de ambiente e credenciais.
- Backup diário do banco de dados, com retenção de 14 dias.
- Política de Privacidade e registro de consentimento para o tratamento de dados pessoais.

O tratamento de dados pessoais deverá observar a Lei Geral de Proteção de Dados (Lei nº 13.709/2018).

## 📁 Organização da documentação

Os documentos de planejamento e especificação do projeto serão organizados em `docs/`.

```text
trainee-2026-mare-viva-site/
│
├── docs/
│   ├── 01_Analise_de_Requisitos_Mare_Viva.pdf
│   ├── 02_Orcamento_Mare_Viva.pdf
│   ├── 03_Documento_de_Planejamento_Mare_Viva.pdf
│   ├── 04_Precificacao_Mare_Viva.xlsx
│   │
│   └── diagramas/
│       ├── 01_eap.puml
│       ├── 02_casos_de_uso.puml
│       └── 03_entidade_relacionamento.puml
│
├── frontend/
│
├── backend/
│
├── .gitignore
└── README.md
```

*Estrutura proposta para organização do repositório, conforme os artefatos previstos no documento de planejamento.*

## 👥 Equipe

Projeto desenvolvido por três integrantes do Trainee Geral de Projetos 2026 da SofTeam.

| Integrante | Responsabilidades |
|---|---|
|Pedro Grilherme| Gerente de Projeto, Product Owner e responsável pelo planejamento, acompanhamento das Sprints e comunicação com o cliente. |
|Silas Santos| Scrum Master, Desenvolvedor Backend e DevOps, responsável pela API, banco de dados, autenticação e infraestrutura. |
|Rodrigo França | Desenvolvedor Fullstack, responsável pelo frontend, UI/UX, integração com a API e testes de qualidade (QA). |

A equipe trabalha de forma colaborativa, com responsabilidades compartilhadas e revisões entre os integrantes, seguindo a metodologia Scrum.
A distribuição nominal dos integrantes e das responsabilidades deverá ser atualizada conforme a composição definitiva da equipe.

## 📊 Indicadores de sucesso

O planejamento estabelece os seguintes indicadores:

- Lighthouse mobile: desempenho ≥ 85.
- Lighthouse mobile: acessibilidade ≥ 90.
- 100% das inscrições registradas no banco de dados.
- Atualização do feed do Instagram em intervalos de até uma hora.
- Publicação de notícias ou eventos pela equipe do Instituto em até cinco minutos.
- Satisfação do cliente (CSAT) ≥ 4,5/5.
- Entrega final prevista para 26/02/2027.

## ⚠️ Limites do escopo

Não estão contemplados nesta versão:

- Processamento de pagamentos e emissão de recibos de doação.
- Loja virtual.
- Gestão completa de voluntários, como escalas, horas e certificados.
- Edição dos conteúdos fixos da landing page pelo painel.
- Perfis administrativos com diferentes níveis de permissão.
- Newsletter e disparos em massa.
- Agendamento de publicações.
- Mapa de mutirões.
- Integração com outras redes sociais.
- Migração de dados de sistemas anteriores.

Custos recorrentes de domínio, VPS e serviços externos são de responsabilidade do cliente.

---

**SofTeam — Empresa Júnior de Computação da Universidade Federal de Sergipe (UFS)**

*Trainee Geral de Projetos 2026 — Instituto Maré Viva.*

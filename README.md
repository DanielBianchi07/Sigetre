# Sigetre

API REST para gestão de treinamentos: empresas, alunos, instrutores, cursos, turmas, listas de presença, provas e certificados.

Projeto desenvolvido em dupla por [Daniel Bianchi](https://github.com/DanielBianchi07) e [Gustavo Branco](https://github.com/Gustavobranco07).

## Funcionalidades

- Cadastro de empresas, alunos, instrutores, cursos e especializações
- Treinamentos iniciais e periódicos, com consulta por curso, data, instrutor e aluno
- Listas de presença
- Provas com questões e alternativas
- Autenticação por cookie e autorização com ASP.NET Core Identity

O certificado já faz parte do modelo de dados, mas ainda não tem endpoints.

## Tecnologias

- .NET 8 e ASP.NET Core Minimal APIs
- Entity Framework Core 8 e SQL Server
- ASP.NET Core Identity
- Swagger

## Estrutura

| Projeto | Responsabilidade |
|---|---|
| `Sigetre.Core` | Modelos, requests, responses, enums e contratos dos handlers |
| `Sigetre.Api` | Endpoints, handlers, acesso a dados, mapeamentos e segurança |

Cada operação tem o próprio endpoint, e a regra fica no handler correspondente, atrás de uma interface definida em `Sigetre.Core`.

## Como executar

Pré-requisitos: [.NET 8 SDK](https://dotnet.microsoft.com/download), SQL Server e a ferramenta `dotnet-ef`.

```bash
git clone https://github.com/DanielBianchi07/Sigetre.git
cd Sigetre/Sigetre.Api
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<sua connection string>"
dotnet ef database update
dotnet run
```

## Status

Sem desenvolvimento ativo no momento.

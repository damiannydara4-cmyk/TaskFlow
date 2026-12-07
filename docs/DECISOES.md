# Registro de decisões

Este arquivo registra as decisões técnicas do projeto e o motivo de cada uma.

| # | Decisão | Motivo |
|---|---|---|
| 1 | Arquitetura em camadas (Controller, Service, Repository) | Simples, padrão de mercado e fácil de testar |
| 2 | Monólito (um backend só) | Para este projeto, microsserviços trariam complexidade sem benefício |
| 3 | JWT stateless | Sem sessão no servidor; combina com frontend separado |
| 4 | DTOs separados das Entities | Segurança (senha nunca exposta) e desacoplamento |
| 5 | Flyway para migrations | Versionamento do banco, em vez de `ddl-auto=update` |
| 6 | Enums guardados como texto + `CHECK` | Legíveis no banco e seguros |
| 7 | Papel por projeto na tabela `projeto_membros` | Permite ADMIN em um projeto e MEMBRO em outro |
| 8 | Convites guardados no banco, com token | Funcional sem depender de servidor de e-mail |
| 9 | Dashboard por consultas agregadas | Sem tabela extra; dados sempre atuais |
| 10 | PostgreSQL instalado localmente, sem Docker | Requisito do projeto |
| 11 | Desenvolvimento exclusivamente no VS Code | Requisito do projeto |
| 12 | Maven Wrapper (`mvnw.cmd`) | Mesma versão do Maven em qualquer máquina |
| 13 | Credenciais fora do repositório (variáveis de ambiente e `.gitignore`) | Evitar vazamento de senhas no GitHub |
| 14 | Uma migration por módulo, nunca editando as já aplicadas | Histórico confiável do esquema; mudanças viram novas versões |
| 15 | E-mail único e sempre em minúsculas (`UNIQUE` + `CHECK` no banco, normalização no Service) | Evita contas duplicadas por diferença de maiúsculas |
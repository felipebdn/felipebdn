# Felipe Barbosa

Desenvolvedor full stack. Construo produtos SaaS multi-tenant: arquitetura de dados por tenant, billing, controle de acesso e integrações. Trabalho do back-end ao front-end e à infraestrutura.

## Por que este perfil parece quieto

Meu trabalho dos últimos anos está em repositórios privados de empresas e não aparece aqui. Os repositórios públicos são, em boa parte, estudos antigos. O resumo abaixo é do que construí nesse período.

## O que construí recentemente

- **Plataforma central de billing e administração de SaaS.** Uma API em NestJS e um painel em Next.js, ambos criados do zero, atendem vários produtos SaaS ao mesmo tempo. Cada produto tem schema e role próprios no PostgreSQL e conta própria na Stripe. A plataforma cuida de catálogo de planos, assinaturas, reconciliação com a Stripe, trilha de auditoria, LGPD e onboarding de tenants. Escrevi o ADR da arquitetura e conduzi o cutover em produção.
- **Gestão de clínicas de saúde.** Em Node.js/TypeScript e React, implementei o suporte a múltiplas filiais (com escopo de acesso por usuário e emissão de NFS-e por filial), o controle de acesso por papéis e permissões e módulos financeiros.
- **Gestão de academias.** Fui o maior contribuidor deste produto em Ruby on Rails 8. Desenvolvi o portal do aluno (login com MFA, pagamento via Pix, carteirinha digital), o atendimento pelo WhatsApp com a Meta Cloud API e a caixa de entrada em tempo real.
- **Infraestrutura.** Ambientes em Kubernetes (EKS) gerenciados via GitOps com Flux, e CI/CD no GitLab.

## Stack

- **Back-end:** TypeScript, Node.js, NestJS, Express, Fastify, Ruby on Rails
- **Front-end:** React, Next.js, Vite, Hotwire, TailwindCSS, shadcn/ui, TanStack Query, Zustand
- **Dados:** PostgreSQL, Prisma, MikroORM
- **Cloud e infra:** AWS (Cognito, S3, IAM, EKS), Kubernetes, Flux, Docker, GitLab CI
- **Integrações:** Stripe, WhatsApp Cloud API, NFS-e
- **Práticas:** Clean Architecture, DDD, TDD, ADRs

## Contato

[LinkedIn](https://linkedin.com/in/felipebdn) · dfelipebdn@gmail.com

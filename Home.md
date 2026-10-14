# Plan-Action — documentação do projeto

Gestão de planos de ação do SESI SENAI em Blumenau - SC/BR, organizada pelo método 5W2H. Atualização: 14/10/2026.

## Aplicação atual

A aplicação principal está em `sesisenaiaction-hub-main/`: React, TypeScript, Vite, Tailwind e componentes shadcn/ui. Supabase fornece autenticação, PostgreSQL, políticas de acesso e Edge Functions. `plan-action-showcase/` é a apresentação do projeto e `demo/` contém o componente Spring Boot; sua existência não comprova uso no site publicado.

A interface mantém azul e branco, modo escuro, navegação superior e identidade SESI SENAI. Planos usam departamento, participantes, prioridade, situação e prazo, com pesquisa e filtros.

## Acesso e responsabilidades

Administradores têm visão global sem departamento. Coordenadores e professores devem visualizar os dados permitidos de seu departamento. O Admin principal é protegido contra exclusão e alteração de privilégio; cadastro e exclusão devem respeitar as verificações do servidor e do banco, nunca apenas a interface. Não publique credenciais nesta Wiki.

## Método 5W2H

- What: o que será feito.
- Why: motivo da ação.
- Where: local.
- When: prazo e período.
- Who: responsáveis e participantes.
- How: forma de execução.
- How much: custo previsto.

Execução, avaliação de eficácia, histórico e relatórios são evoluções acompanhadas no Jira; não devem ser descritas como concluídas sem validação.

## Segurança e qualidade

[Guia de Segurança e Qualidade](https://github.com/L03sch/sesisenaiaction-hub/wiki/Seguranca-e-Qualidade)

## Desenvolvimento e acompanhamento

[Jira KAN](https://plan-action-sesi26.atlassian.net/jira/software/projects/KAN/boards/1) é a referência para tarefas e responsáveis. GitHub registra código, revisão, testes e entregas. Merge não equivale a implantação.

PRs de segurança integrados: [Bruno #10](https://github.com/L03sch/sesisenaiaction-hub/pull/10), [Vinicius #11](https://github.com/L03sch/sesisenaiaction-hub/pull/11), [hospedagem #12](https://github.com/L03sch/sesisenaiaction-hub/pull/12) e [Jean #13](https://github.com/L03sch/sesisenaiaction-hub/pull/13).

## Pendências operacionais em 14/10/2026

KAN-26 e KAN-28: código integrado, mas implantação e validação no Supabase pendentes. KAN-27: cabeçalhos preparados, porém validação na hospedagem pública pendente. O Supabase apresentou inicialização incompleta; preservar opções de recuperação antes de recriar dados. Não atribuir causa sem evidência.

## Manutenção

Atualizar esta Wiki quando houver mudanças de requisitos ou implantação. Registrar a data, o PR e a evidência de teste. Claims de conformidade LGPD ou WCAG exigem avaliação específica; esta documentação não é certificação.

## Quadro de entregas

[Plan-Action — Segurança, Qualidade e Entregas](https://github.com/users/FR4NC0-11/projects/1). Quadro na conta de Jean, com o repositório como destino padrão e acompanhamento de implantação vinculado ao Jira. Não há sincronização automática com o Jira.

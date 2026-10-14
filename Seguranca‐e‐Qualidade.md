# Segurança e Qualidade

Referência atualizada em 14/10/2026. [Página inicial](https://github.com/L03sch/sesisenaiaction-hub/wiki).

## Controles de acesso

A autorização deve ser aplicada por RLS, funções de banco e Edge Functions. Ocultar botões não protege dados. Validar sessão, papel, departamento e proteção do Admin principal em operações sensíveis. A chave privilegiada do Supabase permanece exclusivamente no servidor. Informações editáveis pelo usuário não podem conceder privilégios.

## Senhas, sessões e erros

A entrega de Jean implementa senha pessoal após cadastro inicial, bloqueio de acesso até a troca, política de complexidade e invalidação lógica das sessões anteriores. Essas proteções dependem da implantação descrita em [JEAN_SECURITY.md](https://github.com/L03sch/sesisenaiaction-hub/blob/main/sesisenaiaction-hub-main/supabase/JEAN_SECURITY.md). Erros públicos devem ser controlados, com identificador de ocorrência; logs não devem conter senhas, tokens ou corpos de cadastro.

## Hospedagem

A entrega de Bruno prepara CSP, proteção contra frames, HSTS, nosniff e política de referência, além da geração dos arquivos de hospedagem. Validar os cabeçalhos efetivamente retornados por /auth, /dashboard e /plans. Arquivo no repositório não comprova proteção do domínio publicado. Consultar [SECURITY-BRUNO.md](https://github.com/L03sch/sesisenaiaction-hub/blob/main/sesisenaiaction-hub-main/SECURITY-BRUNO.md).

## Dependências

Usar npm ci e o lockfile da aplicação principal. Correções integradas: Bruno (KAN-33/42/43/44/46), Vinicius (KAN-29/34/36/39/45/47), Jean (KAN-35/38/40/48). O audit completo ainda exige acompanhamento das demais tarefas; não declarar ausência geral de vulnerabilidades com base em auditorias parciais.

## Critérios para aceitar um PR

1. Descrever problema, comportamento esperado e tarefa Jira.
2. Build de produção e TypeScript aprovados.
3. Testes relevantes de usuários, permissões e segurança aprovados.
4. Revisão das alterações de Auth, RLS, funções e dependências.
5. Testar interface nos temas claro/escuro e navegação por teclado quando houver mudança visual.
6. Identificar migrações, ordem de publicação, limitações e evidências de homologação.

O workflow Permission regression checks executa build, TypeScript, testes e verificações de dependências/permissões. Um check aprovado não substitui teste autenticado no ambiente publicado. Erros de lint preexistentes devem ser registrados e corrigidos em tarefa própria, sem esconder regressões novas.

## Processo de entrega

Separar: em desenvolvimento → em revisão → integrado → aguardando implantação → validado em produção. Marcar conclusão operacional apenas com a evidência exigida pela tarefa. Jira mantém responsáveis e requisitos; GitHub Projects acompanha PRs e bloqueios de entrega sem substituir o Jira.

## Situação atual

| Tarefa | Situação |
|---|---|
| KAN-26 e KAN-28 | Código integrado; Supabase e testes publicados pendentes |
| KAN-27 | Código integrado; hospedagem pública pendente |
| Correções de dependências listadas acima | Integradas e concluídas no Jira |

## Relato de vulnerabilidades

Utilizar relato privado de vulnerabilidade do GitHub quando disponível. Não abrir issue pública com credenciais, dados pessoais ou detalhes de exploração de uma falha ainda ativa. Informar versão/commit, impacto, reprodução mínima com dados fictícios e sugestão de correção. A equipe confirma recebimento, faz triagem, prepara correção e valida antes de divulgar detalhes.

## Agente recomendado

Um revisor de segurança e qualidade pode ajudar a detectar falhas em permissões, regressões e divergências entre documentação e entrega. Deve apresentar evidências por arquivo/linha, executar apenas testes locais autorizados e manter revisão humana. Não deve fazer merge, publicar em produção, acessar credenciais ou alterar o Jira automaticamente.

## Recuperação e dados

Diante de falha de inicialização, preservar evidências e opções de recuperação. Não resetar o banco nem recriar contas antes de investigar. Backups precisam de rotina própria e teste de restauração. Nunca colocar senhas reais, dados de usuários ou segredos em Wiki, issues, PRs ou artefatos de CI.
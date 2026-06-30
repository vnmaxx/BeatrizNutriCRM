# CRM · Beatriz Batista Nutricionista

CRM standalone (React + Vite) para gerenciar **leads e agendamentos** da nutricionista Beatriz Batista. Lê e escreve diretamente no **Firestore** do projeto `beatriznutri-e17a3`, com login Google e controle por **allowlist**.

> Os leads são gravados pelo backend (instância `assistant/` do site principal: formulário, chat de IA e WhatsApp). Este CRM é a interface de gestão — funil Kanban, agendamento, notas e timeline.

## Recursos

- Login com Google (Firebase Auth) + allowlist (só UIDs autorizados entram).
- Funil Kanban: Novo, Em conversa, Consulta agendada, Consulta realizada, Paciente ativo, Não evoluiu.
- Drawer por lead: dados de contato, agendamento (data/hora + modalidade), observações, timeline de atividades, exclusão.
- Métricas: total, agendados, pacientes ativos, conversão, novos (7 dias).
- Filtros por origem (formulário, chat IA, WhatsApp) e canal.

## Rodar localmente

```bash
npm install
npm run dev      # http://localhost:5174
```

## Build / Deploy

```bash
npm run build    # gera dist/
```

Deploy no Vercel (SPA). A config do Firebase é pública por natureza; a segurança vem das **regras do Firestore** (allowlist) do projeto principal.

## Acesso

1. Abra o CRM e faça login com Google.
2. A tela mostra seu **UID**. Um administrador adiciona um documento com esse ID na coleção `allowlist` (Firestore).
3. Pronto — o funil de leads aparece.

## Pré-requisitos

- **Firestore ativado** no projeto `beatriznutri-e17a3`.
- **Login Google ativado** em Authentication.
- Regras do Firestore publicadas (ver `firestore.rules` no repositório do site principal).

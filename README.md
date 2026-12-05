# Callunit

A small live support desk. Customers raise a ticket by talking to a chat assistant; agents pick it up on a dashboard that updates in real time.

![React 19](https://img.shields.io/badge/React-19-149eca) ![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6) ![Vite](https://img.shields.io/badge/Vite-8-646cff) ![Supabase](https://img.shields.io/badge/Supabase-realtime-3ecf8e) ![Vercel](https://img.shields.io/badge/deploy-Vercel-000)

## How it works

```mermaid
flowchart LR
  C([Customer]) -->|"/"| Chat[Chat assistant<br/>name, phone, email, concern]
  Chat -->|insert| DB[(Supabase<br/>customers, tickets)]
  DB -->|realtime channel| Dash[Agent dashboard<br/>/dashboard]
  Dash -->|status, assignee, notes| DB
```

The chat asks four questions in turn and files the ticket. The dashboard subscribes to the `tickets` table, so a new ticket appears without a refresh.

## A ticket's life

```mermaid
stateDiagram-v2
  [*] --> open: customer submits
  open --> in_progress: agent picks it up
  in_progress --> escalated: assigned to an admin
  open --> escalated
  in_progress --> resolved
  escalated --> resolved
  open --> erased
  in_progress --> erased
  escalated --> erased
  resolved --> [*]
  erased --> [*]
```

Assigning a ticket to an admin moves it to **escalated** automatically. Agents can add notes at any stage.

## Data

| Table | Holds |
| --- | --- |
| `customers` | name, phone, email |
| `tickets` | concern, status, assignee, timestamps |
| `agents` | name, email, role (`user` or `admin`) |
| `ticket_notes` | agent notes against a ticket |

<details>
<summary><b>Project layout</b></summary>

| Path | What it is |
| --- | --- |
| `src/pages/ChatPage.tsx` | The customer chat |
| `src/pages/DashboardPage.tsx` | The agent dashboard |
| `src/components/chat/` | Chat window, bubbles, input |
| `src/components/dashboard/` | Ticket list, detail, notes, sidebar, status badge |
| `src/hooks/useTickets.ts` | Filtered tickets plus the realtime subscription |
| `src/hooks/useAgents.ts` | Agents for assignment |
| `src/lib/supabase.ts` | Client, configured from environment variables |

</details>

## Run it

```bash
npm install
# .env.local
# VITE_SUPABASE_URL=...
# VITE_SUPABASE_ANON_KEY=...
npm run dev
```

`npm run build` type-checks and builds; `npm run lint` runs ESLint. `vercel.json` rewrites every path to the app so `/dashboard` works on refresh.

# M.I.N.A System

**Materials Inventory Navigation Assistant.** A multi-company app that replaces paper, spreadsheets and chat messages for tool custody and inventory in warehouses and workshops.

![M.I.N.A System on mobile, tablet and desktop](https://kingnarmar.com/assets/mina-system-product-artwork.png)

## The problem

In a busy warehouse, tools are issued and returned all day. Records live in notebooks, Excel files and WhatsApp messages. When a tool goes missing or comes back damaged, nobody can say who had it, when, or in what condition.

## The solution

M.I.N.A keeps one record for every worker, tool and movement:

- Workers, departments and tools in one place
- Issue and return transactions with open custody balances
- Approvals, photos, documents and signatures tied to each transaction
- Search of the full history and management reports
- Multi-company workspaces with roles and permissions
- Works on Android, Windows and desktop, tablet and mobile layouts

## Where it came from

M.I.N.A started as an offline app to count tools for my own team ([Tools Tracking](https://github.com/KingNarmar/tools_tracking)) and grew into a multi-company platform.

## Engineering

- **Feature-based structure** with Cubit state management.
- **Database security.** Supabase auth with row level security policies, plus a written security and RLS verification matrix covering tables, functions, storage and roles.
- **Secrets handling.** No keys in the repository. Configuration is passed at build time, and a repository secret-check script is included.
- **Tests** for validators, repositories and transaction logic.

## Tech

Flutter, Dart, Supabase (PostgreSQL, row level security, auth, storage).

## Get it

- Google Play and Microsoft Store: see the [product page](https://kingnarmar.com/mina-system)
- iOS: coming soon

The source code is private. This repository is a showcase only.

Built by [Mina Bushra (KingNarmar)](https://github.com/KingNarmar), warehouse manager who builds software across industries. | [kingnarmar.com](https://kingnarmar.com)

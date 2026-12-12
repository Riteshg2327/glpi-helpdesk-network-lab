# 03 - Helpdesk workflow

## Roles

| Role | GLPI profile | Can do |
|---|---|---|
| Lab user | Self-Service | Open tickets, see own tickets, approve or refuse solutions |
| Technician | Super-Admin (or a limited technician profile) | Manage tickets, assets, users |

Give every person their own login. Do not share accounts.

## Categories

`Network`, `Hardware`, `Software`, `User Account`, `Printer`

## Ticket lifecycle

```
New -> Processing -> Solved (technician adds a Solution) -> Closed (user approves)
                          \-> user refuses -> back to Processing
```

1. The user opens **Report an issue** and writes: which PC, what the problem is, since when.
2. The technician sets the category and priority and works on it.
3. The technician adds a **Solution** that states the cause and the fix.
4. The user checks and presses **Approve** (ticket closes) or **Refuse** (ticket reopens).

Important: only the technician writes the solution and only the user approves it. Do not automate the approval, or the reports stop being trustworthy.

## Writing a good ticket

```
PC: LAB-PC-03
Problem: no internet, browser says "no network"
Since: this morning
```

## Priority guide

| Priority | Example | Target |
|---|---|---|
| High | Server or whole lab down | Same day |
| Medium | One PC cannot use the network | 1 day |
| Low | Cosmetic or how-to question | 3 days |

## Assets

Record each lab PC: name (`LAB-PC-01`), location, status, user, serial number, and comments with OS and IP. Linking a ticket to the PC builds a history per machine.

## Reporting

Use **Assistance > Statistics** at the end of each month: tickets opened, solved, and average resolution time.

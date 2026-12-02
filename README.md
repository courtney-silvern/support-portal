# Support portal

**Sample only. Silvern is a fictional company, and everything in this repo is invented.**

Employees use the support portal to ask for help with access, hardware and software. This page explains how it works today.

## How a request moves

1. The employee fills in a title, a description and a category: Access, Hardware, Software or Other.
2. The category decides which team gets the request first.

   | Category | First team |
   |---|---|
   | Access | Identity |
   | Hardware | Devices |
   | Software | Applications |
   | Other | Service Desk |

3. If it's the wrong team, that team moves the request to another one. **The status goes back to New, and the portal doesn't send a message.**
4. The team resolves the request, and the portal emails the employee.

## What people can see

| | Employee | Support team |
|---|---|---|
| Status: New, In progress or Resolved | Yes | Yes |
| Current team | No | Yes |
| Move history | No | Yes |
| Internal team notes | No | Yes |

## Messages the portal sends today

- Request received
- Request resolved

## Good to know

- The portal already saves the date, the old team and the new team each time a request moves.
- The category list has no descriptions or examples.
- Routing rules are in a settings file. A developer has to change them.

## Adding work to the backlog

Check the open issues first. Use one issue per story, with acceptance criteria and the requirement number. Add the `story` label.

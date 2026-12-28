# Step 00: Readiness Check Notes

## Tool versions

| Tool | Version |
| --- | --- |
| `node` | `v26.5.1` (meets 24.22.1+) |
| `npm` | `11.17.0` |
| `git` | `2.55.0.windows.3` |
| `npx cf` | `1.2.0` |

## Readiness checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Pending | Fork cloned (`AbdullahMalik17/learn-mcp`); commit, tag `step-00-done`, and push in GitHub Desktop next |
| 2. The terminal | Not yet | Tool versions verified; to read: 14.7 "Where does the key go?", Field guide F0 (env var lifetime across terminal sessions) |
| 3. Reading TypeScript | Not yet | To read: 13.1 "Why predict before I run?", 14.4 "What is a schema?", 14.8 "What does `await` do?" |
| 4. HTTP, JSON and APIs | Not yet | `curl.exe` returned `403` (GitHub hourly rate limit) with `application/json; charset=utf-8`; to read: 14.7 "What should the client do for each status code?" (`200` OK vs `404` Not Found) |
| 5. SQL basics | Not yet | To read: 19.2 "What are tables, rows and keys?", 19.3 Blocks 2 & 3 (`JOIN`, `GROUP BY`, `SUM`) |
| 6. Keeping secrets safe | Not yet | Checked `.gitignore` (`.dev.vars` ignored); to read: 14.7, Field guide F0, 17.8 "Where do the secrets live?", Field guide F6 (rotate key first, `cf workers secrets update NEON_URL`) |
| 7. Working with Claude in a Claude project | Passed (setup) | Checked repo skills (`build-mcp-server`, `build-mcp-app`, `build-mcpb`, `work-checker`, `practice-questions`) and confirmed no commits/pushes by the agent |

## Reflection

- **What I learned:** I learned about HTTP status codes like when a server returns 200, 400, 404, and 500.
- **What was hard and how I got past it:** I found nothing hard in it.
- **What I will learn next on my own:** I will next learn according to the next step of this part (and review the book sections for checks 2–6).

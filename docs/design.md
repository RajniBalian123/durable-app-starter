# Design: an app starter where background work survives crashes

Status: demo of the durability pattern, with synthetic data. It does not
claim a web framework, SSO, Postgres, a worker cluster, or a model.

## 1. One origin

One origin serves the pages and the API, so cookies need no CORS and no
proxy. The API can also run on its own for other clients, with routing at
the ingress. In development the pages run on one port and forward `/api/*`
to the API on another.

## 2. Durable workflows

A workflow is a row: type, payload, state, steps completed, a lease, and
an idempotency key. The queue lives in the database, so a crash or restart
loses nothing.

States: `pending` → `claimed` → `done` (or `failed`). A worker claims a
workflow with a lease (bounded time). It records each step as it completes.
If the worker dies, the lease expires and another worker reclaims the
workflow and resumes it from the last completed step.

## 3. Transactional enqueue

Creating a todo and enqueueing its workflow happen in one transaction.
Either both commit or neither does. There is no window where the todo
exists but its work is lost, and no window where the work exists but the
todo does not.

The same rule applies to agent turns: storing the user's message, claiming
the conversation for the new turn, and enqueueing the turn's workflow
commit together.

## 4. Idempotency keys

Every workflow carries an idempotency key (e.g. `todo-created:<todo id>`).
Enqueueing the same key twice returns the existing workflow instead of
creating a second one. A double-submit, a retry, or a crash between the
write and the response can never duplicate the work.

## 5. Agent turns as workflows

An agent turn is a workflow with steps: read the conversation, plan, act,
reply. Each step is recorded as it completes, and each step's side effects
are idempotent (keyed by turn + step). A crash resumes at the last
completed step. The turn never repeats an action, and never loses the
conversation.

Until a model is configured, agent turns fail with a message that says so
— and everything else runs.

## 6. Advisory-lock migrations

Migrations run with an advisory lock: only one migrator runs at a time, so
overlapping deploys wait instead of colliding. The migrator applies schema
changes and creates the workflow tables. The apps only read and write rows.

## 7. Crash-recovery walkthrough

The design above is abstract until you watch a crash happen. This is
what the demo (`python -m src.run_demo`, steps 2–3) actually does, and
what the test `test_crash_resume_after_lease_expiry` checks.

**Setup.** A todo ("Buy milk") is added; its `todo-created` workflow is
enqueued in the same transaction. The workflow row starts as
`state = pending`, `steps_done = []`, no lease.

**Step 1 — claim.** `worker-1` calls `claim("worker-1")`. The queue
picks the oldest claimable row and updates it in one write:

```
state = claimed, claimed_by = worker-1, lease_until = now + 30s
```

The lease is 30 seconds (`LEASE_SECONDS` in `src/queue.py`). While the
lease is live, no other worker can claim this row.

**Step 2 — work and record.** `worker-1` runs the first step (send the
notification) and calls `record_step(workflow_id, "notify")`. The row
now holds `steps_done = ["notify"]`. Each step is committed to the
database the moment it finishes — that is the whole trick. Progress is
not kept in memory.

**Step 3 — the crash.** `worker-1` dies before completing the workflow.
Nothing marks it dead: there is no heartbeat, no supervisor, no
cleanup job. The row simply sits there, `state = claimed`, with a lease
that is now counting down. (The demo forces `lease_until = 0` so you
don't have to wait the 30 seconds; in production the clock does it.)

**Step 4 — reclaim.** After the lease expires, `worker-2` calls
`claim("worker-2")`. The claim query matches rows that are `pending`
**or** `claimed` with `lease_until` in the past, so it picks up exactly
this workflow — and nothing else, because `ORDER BY id LIMIT 1` takes
the oldest one. The returned row already carries `steps_done =
["notify"]`, so `worker-2` knows the notification went out and does
not send it again.

**Step 5 — finish.** `worker-2` runs the remaining steps (none left
here), calls `complete(workflow_id)`, and the row becomes `state =
done`. A `done` row is never claimed again, so the work runs exactly
once to completion.

Actual demo output:

```
2. worker-1 claimed workflow 1 (todo-created) and crashed
3. worker-2 reclaimed workflow 1; steps already done: ['notify']
   Workflow 1 is now done
```

**What is lost in the crash?** Nothing durable: the todo row, the
workflow row, and the recorded step all live in the database. The only
thing lost is whatever `worker-1` held in memory — the in-flight step
it had not yet recorded.

**The three crash points, and what each costs:**

| Worker dies… | What happens | Cost |
|---|---|---|
| Before recording any step | Another worker reclaims it and runs every step from scratch | Re-runs the work, no duplication (steps are idempotent) |
| After recording some steps | The next worker resumes from the last recorded step | Only the unrecorded steps re-run |
| After `complete()` | Nothing — the row is `done` and is never claimed again | None |

**Why a lease instead of a heartbeat.** A heartbeat needs the worker
to keep proving it is alive, which fails in exactly the ambiguous
cases (network partition, paused process). A lease is a deadline: the
work is reclaimable the moment the deadline passes, whether the worker
died, hung, or was partitioned away. The trade-off is a slow worker
can lose its claim mid-run if it takes longer than 30 seconds — so a
step must either finish inside the lease or renew it. The demo's
steps are short, so the fixed 30-second lease is enough; production
would renew the lease from a background thread for long steps.

**Try it yourself.** Run `python -m src.run_demo` and watch steps 2–3,
or read `tests/test_durable.py::test_crash_resume_after_lease_expiry`,
which does the same thing with assertions: claim, record `"notify"`,
force the lease to expire, reclaim as another worker, confirm
`steps_done == ["notify"]`, complete, confirm `state == "done"`.

## 8. What production adds

- **Web + API:** a real framework, typed API with OpenAPI docs, forms
  with schema validation on submit.
- **Auth:** SSO sign-in (no passwords), with an auth service behind the
  API.
- **Postgres:** one connection pool per process; the queue, the entities,
  and the app data all live there.
- **Workers:** a cluster of workers with a scheduler for cron workflows.
- **Telemetry:** traces, metrics, and logs exported via OTLP, off until an
  endpoint is set.

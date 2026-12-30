# Saga: Making Distributed Workflows Reliable

The Saga design pattern is one of those concepts that can be challenging to
grasp initially. I struggled with it myself. After working at Avito, where a
large part of the FinTech system behaved like a three-layered saga, I developed
a much deeper understanding of the pattern.

This article explains the failure mode first, then builds a practical
orchestration-based solution from it.

## The problem: two systems, one business operation

Imagine a workflow that needs both a remote API call and a database transaction:

```txt
- call (A) - some call to other microservice. Let's say, it is a JSON RPC call
to EVM Full Node API issuing transaction broadcast.

- call (B) - some database RDBMS (PostgreSQL for simplicity) statement.

like:
UPDATE, INSERT, DELETE ...
At least in PostgreSQL, any single statement runs inside a transaction.

Usually, it may be something more difficult. Let's say:
BEGIN;
SELECT FOR UPDATE ... some row
if the value > 0:
update
else
ROLLBACK;
COMMIT;
```

## Can we make this atomic?

No. Not across an unreliable network and a local database. Do not pretend that
one transaction can cover both systems.

## Why the naive solution fails

### The naive solution: call the network inside the transaction

**TL;DR:** this is a fatal mistake 🙂 Let me show you why.

```txt

(A) BEGIN;
    (B) network call
(A) COMMIT / ROLLBACK;

^^ At first glance, everything may seem fine here. But the devil is in the details.
```

1. How long will the network call take? Do we have any guarantees (SLAs)?
If it takes too long and there are enough such requests, PostgreSQL will hang,
because there are not enough connections available to the database.

2. Why are we sure the application will not shut down after B? Best case: we
   have an uncommitted transaction but a successful RPC call. At worst, the
   database hangs because many transactions are stuck at commit or rollback.

3. Even if everything works fine, what if the network is partitioned? The network
   is unreliable by assumption. What if we face a slowloris-style attack?

4. The database and network call are tightly coupled, so a failure in one can
   create a cascade failure in the other.

5. We have at least three round trips. Do we actually want them? We want to
   update the database and make the RPC call, in either order. Holding a
   database transaction across the network call is a well-known performance
   hazard.

Also, no fancy stuff will fix this schema. To name a few:

- `SET LOCAL statement_timeout = '10s'` — generally, to me this is a good
practice, also this is a decent starting point. However, still, it
doesn't really solve anything. And for high load apps, in my opinion, such
timeouts are a bad idea.

- If you are writing Go, `defer func() { ... tx }()` will not help either.
  `defer` is not magic and cannot resolve a network call that was received but
  not acknowledged.

```mermaid
sequenceDiagram
    participant A as Service A
    participant DB as PostgreSQL
    participant B as Service B
    A->>DB: BEGIN
    A->>B: RPC request
    B-->>A: Response may be lost
    A->>DB: COMMIT or ROLLBACK
```

### Network failure is normal

- This is actually quite simple concept. In my opinion, from the developer PoV
it should be assumed that any network call is unreliable and may fail.

- **Demo 1: the network call fails.**

```txt

[Server A] ---- RPC REQUEST ---> [Server B]

... B has successfully received the request
...  it handles the request. everything went nice.
... B builds response

[Server A] <--✂️-----RPC RESPONSE ---[Server B]
^^ but something happens with the network and response is never
received. This illustrates a simple network partition.

Response could also be delivered partially.
Or, let's say, server A is shut down.

As you see, many things could go wrong with any network call.

In professional data centers these troubles are not so common, but the
traffic is so high, that:

if that chance of a network partition is 1e-6 (0.0001%)
and we handle 1e+6 (1.000.000) transactions, 1 transaction will be
lost/corrupted.

```

- **Demo 2: the network call succeeds, but we
  cannot accept the response.**

```txt

[Server A] --- RPC REQUEST -> [Server B]
timeout = 1–9 ms
^^ 🚩 in real life, all requests have some sort of timeouts or deadlines.

This is common sense both for the:

- in-cluster trusted APIs (in this case, the timeout may be set according to the
  known service NFRs)
- external  APIs (usually set under some SLA or just by common sense, as external network = PvP enabled 💀)

📘 SRE Hint: also, jitters are quite a good idea.

Alright, we made an RPC request. Everything is perfectly fine, but
Server B is just slow. It received our request, executed logic perfectly
fine, but time has already run out, A closed the socket (context deadline
exceeded) and B can never deliver response to A.

This is also extremely common in production e.g. when we are rolling out a new release
with a canary. A very small but noticeable percentage of requests is usually
lost,
because the pod that had received them is dead and is replaced by the new one.
```

## A safer approach

Yes. The solution is simple and elegant, but it introduces some complexity.

Before reading the solution, please, consider the following:

1. Do you really need such strong atomicity? Maybe you are working in a domain
   where a small number of failed transactions can be recovered from logs or
   automation.

2. Can the system be designed so that network calls are safe to retry?

```txt
rpc call. __idempotent__. We can retry it as many times as we want, until
we are sure everything is fine.

db transaction.
```

In my opinion, the second solution is preferable, although it is not always
possible.

## The Saga pattern

> The term “saga” refers to Long Lived Transactions (LLT). The name “SAGA” comes from the concept of a long story with many parts, just like a distributed transaction. In a SAGA, each part of the story is a local transaction, and together, they form the complete story.

Let's define it step by step.

### What is a transaction?

- First, let's figure out what a _transaction_ is.

<!-- a separate list: "the 3rd definition" below counts only these three -->

- RDBMS transaction (like begin/commit/rollback). Yes, but this is too
narrow. Transactions are possible even without RDBMS.

- an arbitrary financial action (in old-school fintech) or a public blockchain
  action (for example, a native transfer or contract call in DeFi)? No,
also too narrow, limits scope to the very specific domains.

- ⭐ a workflow in one program or across several programs (for example,
  services). It may represent end-to-end business logic or a logically bound
  sequence of actions. It is intended to be _atomic_, have a _lifecycle_, and
  ensure that no important action is silently lost.

I suggest the 3rd definition. Let me illustrate it with my experience from
Avito.

User enters website URL and logs in to the website. Fills in cart with some
items and clicks 'checkout'. On the checkout page user is redirected to the
secure form (payment gateway), user enters credit card details, clicks
'ok', redirected to wait page, waits a little and voilà - the user sees the
happy green message that everything went well. - this is a _simplified_
example from my Avito job.

Here there is clearly a single transaction - payment for goods. But where does
it start? On the click of 'checkout' button? Alright, let's assume so. But when
does it end? When we show the green screen?

The truth is that this whole example is a complex transaction that must be
carried out carefully without losing any step. On the checkout page, there is
already some cart - we can't lose an item. Also after the payment there are
delivery, return of item A within a week, return of item B within 2 weeks - all
under same transaction.

In this tx, at least ~10 services are directly involved each of them having very
different DBs - some of them do not even support transactions :) There is
also a complex async flow and messages - yet, we still call this business tx, and
it works without major errors.

> To conclude.
>
> When we are talking about `sagas` and generally in system design,
> by _transaction_ we mean much more than just a single db.
>
> We mean being able to provide atomicity beyond single database entity.
> We may _not even care about transactions in a single DB_, the goal is to just
> provide good UX and solve business problem.

### How do we make something with 10 network calls _transactional_?

Here, let's take a simpler example and turn it into a saga.

```txt

Logic:
1. create item in database of A
2. check item price in B. if price is too low/high -> item is not
available for purchase.
3. check items measurements. are they ok?  if not, item is not
available.

4. send a message to another service

5. wait for async notification. If everything is OK, the item is created.
Commit? Rollback?
```

- Suppose we need to design an item-creation flow. The logic is quite complex;
  the handler
`HTTP POST /v1/item/create` must be fast (p99 <100ms). Here saga seems like
a reasonable solution.

- My checklist of calling anything saga
  - we have complex transaction
  - some steps are async
  - steps are spread in many microservices. No single HTTP handler can do this
    operation transactionally and fast.
  - there is some lifecycle to entity or we have **state machine**

#### Orchestration based Saga

- I think, this one is easiest to understand and most intuitive.

- The idea is that if we have this complex multi-step logic and are clearly
  building a state machine, let's create a service that will be responsible for this
workflow.

- Any network call may fail. But failures are recoverable; maybe we can even ask
  the user to _compensate_ for them (e.g. by entering the correct price so the
  item can be created).

```mermaid
flowchart TD
    START[Create item] --> ORCH[Saga orchestrator]
    ORCH --> PRICE[Check price]
    PRICE -->|retryable failure| RETRY[Retry later]
    RETRY --> ORCH
    PRICE -->|invalid price| COMP[Compensating action]
    PRICE -->|success| MEASURE[Check measurements]
    MEASURE -->|success| DONE[Item created]
```

```txt
saga_name: Item Creation

[Saga Orchestrator] <-- Database (state_machine)
[ Item_id, state, error, retries, created_at, updated_at ]
1     created  null    0       2021-01-01  2021-01-02
2     created  null    0       2021-01-01  2021-01-02
3     checking_price  network err    3       2021-01-01  2021-01-02
4     created  null    0       2021-01-01  2021-01-02
5     created  null    0       2021-01-01  2021-01-02
```

Step 1. Define a saga orchestration service. This service has a (usually) RDBMS
that allows transactional updates. This service stores the state of the
transaction (in this case, the state of the item being created).

```txt
saga_name: Item Creation

[Saga Orchestrator] <-- Database (state_machine)
[ Item_id, state, error, retries, created_at, updated_at ]
3     checking_price  network err    3       2021-01-01  2021-01-02
^^^ 🚩

either service itself, some timers or other service checks this item.
and pushes it through the state-machine pipeline.

here, it is safe:

1. rpc call
2. only if full success, update item
```

Step 2. The idea is to push items through a state machine. Each network call
may fail, but we should (where appropriate) retry those failures. The failure may
be terminal.

```txt
saga_name: Item Creation

[Saga Orchestrator] <-- Database (state_machine)
[ Item_id, state, error, retries, created_at, updated_at ]
3     checking_price   invalid_price       2021-01-01  2021-01-02
^^^ 🚩
```

Step 3. Sometimes, either as part of the logic or by accident, there may be some
invalid (undesired) state for an item. This way, we may issue a
_compensating_\* call.

Also, because this is a stable standalone service, we may subscribe to async
events and update these items transactionally via transactional outbox/inbox
patterns.

\* - compensating calls are sometimes used in the other meanings. I will
leave them out of the scope of the article.

### Choreography-based Saga

Choreography-based sagas derive from the same ideas, but as in microservices
architecture it is assumed each service has its own database, in theory,
services could just communicate without needing a central orchestration service.

In this approach, services communicate directly using events (e.g., via Kafka).
Each service updates its state independently and triggers subsequent steps by publishing events.

There is a lot said about the pros and cons of each, but team dynamics also
play a major role, in my opinion. This type of saga also seems much harder to
reason about and implement.

While this eliminates the need for a central orchestrator, it is harder to reason about and debug.
Thus, I will omit this saga from this quick tutorial.

## So what is a saga?

- (?) just a state machine in PostgreSQL 🙂 that helps us solve very hard
problems with network being unreliable?

- this state machine also tracks `retries`, `state`, `reason`, etc. significant
things that allow us to do our best to finish each tx gracefully.

- states and clear logic also allow us to introduce _compensating actions_

## Why is saga important?

- Generally, I would describe Avito fintech as a large three-layered saga :)
Despite the fact that [public Avito book has specifically recommended to avoid
this pattern (as far as it is stated, due to high complexity)](https://github.com/avito-tech/playbook/blob/master/development-principles.md) or at least seriously
warns about it.

  However, I would say for fintech this architecture with orchestration based
  saga is quite appropriate and significantly simplifies lots of things.

- I have used PostgreSQL 'queues' quite a lot in the past, and lots of them would
qualify as sagas, because they included another service acting in its own
database transaction and recording the event in the queue.

  On LinkedIn I mention 'Product Cards Transfer' products that I've contributed
  to at Ozon. And this project essentially was a classical, textbook orchestration
  based saga. CMS (system that actually created items there) = pure saga too!

  We just called them 'state machines'. At the same time, I find value in using
  the specific notions other engineers understand. Also, 'state machine' has a
  different connotation; it does not describe the
  architectural level.

  Below is the project description from LinkedIn:

  ```text
    Ozon | Product Cards Transfer
    One of our team's public flagship products — items cards transfer — solves major pain point of many sellers. Before that, in case of any M&A or even legal status change sellers would have to manually transfer each card from 1st account to the 2nd. This was especially painful for the top sellers with 10M+ cards.

    Now our service makes this a one-click UX. The game-changer is that we also properly transfer positive reviews & ratings - that was not possible in past & required lots of eng. effort 🔥
  ```

  > `properly transfer positive reviews & ratings - that was not possible in past & required lots of eng. effort`
  This communication was async messages that our service received somewhere.
  Also the transactions (like in Avito) were nested.

  The seller made a `request` - this transaction had its own saga.
  But also each `request` had >=1 items - each of them was also controlled in
  the same way in the same service.

- This way, I have worked with sagas almost since day one of my professional life. 🙂
But understood them really well only after 3 years into it.

## Credits

- [microservices.io - Saga](https://microservices.io/patterns/data/saga.html)

---

[Profile](https://github.com/posidoni) · Also: [Reverse engineering a Discord antifraud rule](./Discord_Antifraud_UX_Reverse.md)

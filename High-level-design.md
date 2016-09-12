# Definitions

## Dex context

- system configuration, environment settings and status info for running particular Dex queries.
- should be associated with at most one session at any time.
- different context types should be created for different target systems, e.g., SparkContext. 

## Dex context manager

- creates and reclaims Dex contexts.

## Dex agent

- receives and executes Dex requests.
- includes a local session manager which monitors the liveness of the sessions through heartbeats.
- (how to handle zombie tasks when agents are dead)

## Dex session

- session creation must be supplied with a free context.
- requests submitted within the same session share the same Dex context.
- a session is alive if it's not terminated and all the constituent agents are alive.
- a session is uniquely identified by a session id.
- session creation and maintenance require authentication.
- sessions don't share a context at any given time.
- every Dex request should supply a session id.
- defines a namespace of temporary data that's visible within the same session.

## Dex

- topmost container that implements Dex APIs, including context and session creation, invocation of Dex query planner and executor

## Dex query planner

- different planners are provided for different context types.
- translates the original Dex query into a query plan to be executed by the target Dex agents.




# Copy-Ready Handoff

## Notation: i names the observer, n names the update count

- i: observer.
- n: that observer's local update count, n = 0, 1, 2, ...
- tau_i(n): accumulated change for observer i up to update n.
- d_i(n): change measure for observer i at update n. Its definition remains open.

Guardrail: n counts updates. It smuggles no change into the count. tau_i(n) registers how much changed at each step, so it can stall or jump while n steps by one.

## Working Cut: n and tau_i(n)

- n (index only): Labels the observer's local update order. It increments by 1 per update and says nothing about what changed.
- tau_i(n) (accumulated change): A dynamic quantity built from changes across updates, written without equating it to n:

  tau_i(n) = tau_i(n-1) + d_i(n)

  where d_i(n) is the change measure for observer i at update n. The specific definition of d_i(n) remains open. While n always steps by 1, tau_i(n) can stall, jump, or step by varying amounts depending on what each update does.
- Special case vs. definition: Under Cut D, exact equality tau_i(n) = n can arise if tau_i(0) = 0 and d_i(n) = 1 at every update; with another starting value, tau_i(n) tracks n with an offset. Cut S differs because it stipulates tau_i(n) := n as the update coordinate by definition.

## Two Valid Cuts (Do Not Mix)

- Cut D (working cut): n is the update index for observer i; tau_i(n) is accumulated change as a function of updates up to n.
- Cut S (simpler cut): tau serves as the update coordinate itself (tau_i(n) := n). If Cut S is taken, a separate symbol must be introduced for accumulated change. Tau is not used for both roles.

## Collapse as Metaphor

Working metaphor for now: each message collapses the other's F.

- Narrowing next responses: A message changes what the other observer can respond to next because the message has now occurred.
- Trace: A message leaves a trace. It is recorded, remembered, or responded to.
- Trace vs live space: Trace is not the same as the response space after it. A trace may persist while some possibilities are no longer live as next moves. That does not mean they have been erased from reality.
- Forgetting: What is recorded and what remains available can part company. That parting is one place to examine forgetting. Left open whether forgetting is loss of trace, loss of availability, or loss of the link between them.
- Metaphor boundary: Narrowing the next response space is not the same as deleting all other branches or erasing possibilities. Collapse is held as a metaphor here, not as erasure or proof.

## d_i(n): Three Open Cuts

d_i(n) is left open. Three readings would make tau_i(n) accumulate different things:

- Cut W, within: d_i(n) measures change within an observer.
- Cut R, relation: d_i(n) measures change in the relation between observers.
- Cut O, options: d_i(n) measures change in next-response options.

No cut is chosen here. The choice changes what tau accumulates, so it stays open until the handoff names one.

## Open Questions for Future Formalization

If collapse or decoherence is later formulated mathematically, these three points remain open (not ruled out):

- Possibilities: What set does F range over before a message arrives?
- Operation: What operation does receiving a message perform on that set?
- Observable difference: What difference could be observed if collapse occurred versus if the message only narrowed response options?

## Pruning checklist

- [ ] i names the observer, n names that observer's update count, never mixed
- [ ] No tau_{i-1} meaning previous observer; previous step is tau_i(n-1)
- [ ] n used only as index, never as amount of change
- [ ] tau_i(n) defined by its change measure, with that measure marked open
- [ ] No sentence equates tau_i(n) with n except when explicitly naming Cut S, or when stating the Cut D special case with tau_i(0) = 0 and d_i(n) = 1, marked as derived rather than definitional
- [ ] Collapse kept as metaphor, not as erasure or proof
- [ ] Trace and live response space kept distinct
- [ ] Forgetting examined via parting of recorded and available, mechanism left open, not as erasure from reality
- [ ] d_i(n) cut left open: within, relation, or options, not chosen
- [ ] Three open questions listed: possibilities, operation, observable difference
- [ ] No symbol doing two jobs

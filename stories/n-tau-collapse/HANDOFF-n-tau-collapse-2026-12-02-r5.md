<!-- r5 candidate: r4 plus order-effects checklist fix. r1, r2, r3, r4 preserved separately. Body unchanged from r4. -->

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
- Engine instantiation, claimed correspondence, unverified: Trace versus live space is Pile versus active registry in the engine. shift_to_background drops availability but keeps the trace and the link back, because reground recovers from the Pile record. That instantiates forgetting as loss of availability only, reversible. This is a claimed correspondence, not evidence of engine behavior; do not cite it as such. General handoff keeps all three readings open. Source for the engine functions still to be supplied.
- Metaphor boundary: Narrowing the next response space is not the same as deleting all other branches or erasing possibilities. Collapse is held as a metaphor here, not as erasure or proof.

## d_i(n): Three Open Cuts

d_i(n) is left open. Three readings would make tau_i(n) accumulate different things:

- Cut W, within: d_i(n) measures change within an observer.
- Cut R, relation: d_i(n) measures change in the relation between observers.
- Cut O, options: d_i(n) measures change in next-response options.

No cut is chosen here. The choice changes what tau accumulates, so it stays open until the handoff names one.

## Sign convention for d_i(n)

Sign stays open, but it must be named before tau_i(n) can be read as a clock. It decides whether tau can be a clock.

- If d_i(n) >= 0, tau_i(n) is path length. It is monotone, it keeps ticking even when the state returns to where it started, and it has an arrow.
- If d_i(n) is signed, tau_i(n) is net displacement. It can go backwards, it can return to zero after real change, and it has no arrow by itself.
- Stall is d_i(n) = 0. Jump is large d_i(n). Neither tells you the sign.

## Cut O toy example, not chosen

Example only: d = change in count or entropy of live options. This makes Cut O testable, but it still leaves open what counts as a live option, who counts it, sign (absolute change versus signed change), and the entropy definition. Kept as an example, not as a chosen definition.

## Open Questions for Future Formalization

If collapse or decoherence is later formulated mathematically, these three points remain open (not ruled out):

- Possibilities: What set does F range over before a message arrives?
- Operation: What operation does receiving a message perform on that set?
- Observable difference: What difference could be observed if collapse occurred versus if the message only narrowed response options? Test for order effects. Pure narrowing as set intersection commutes: message A then B leaves the same options as B then A. Order dependence is necessary for collapse beyond metaphor, not sufficient, because classical state-dependent interpretation can also produce order effects: a later message is interpreted in light of the earlier one, or a message changes observer state, not just the set. The handoff must specify what would count as interference versus what would still be explained by classical state-dependent interpretation. If messages commute in a given case, collapse adds nothing observable there.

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
- [ ] Sign convention for d_i(n) stated, even while definition stays open: nonnegative path length or signed displacement
- [ ] Order-effects test named, with an explicit requirement to specify interference vs classical state-dependent interpretation before use; that specification is not yet supplied
- [ ] Engine instantiation marked as claimed correspondence, unverified, not definition, do not cite as evidence, with source still to be supplied
- [ ] Three open questions listed: possibilities, operation, observable difference
- [ ] No symbol doing two jobs

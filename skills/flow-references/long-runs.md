# Long, costly and pre-approved runs

Read when a plan holds a run that is long or heavy on resources (GPU, much memory, hours of compute, a paid sweep), a step the owner approves in advance on a condition, or a commit whose Verify must wait (During the build).

## In the plan

A long or resource-heavy run (GPU, much memory, hours of compute) names its expected duration and cost, and a ceiling in the same unit, 1.5× the estimate unless the plan says why another figure fits, and any hold the host's idle cleanup needs for it (`host.md`); the plan approval is its go up to the ceiling. The estimate comes from a timed sample on the real input mix, with the planned rest pauses; when that input is built by the slice itself, estimate from the closest measured mix and make a timed sample on the real input the first step of the run's task, which stops before the full run if the projection passes the ceiling (build step 2.6: `flow-pause`, the owner's raise is the go). A projection from a small sample on a mix where a few long items dominate also states the ratio of realised to sampled mean on the parts already finished, beside the raw figure; the stop still goes by the raw figure. A ceiling on the number of full check runs leaves out the full checks review and fix require. A run on local hardware is checked for whether the machine can sustain it for its whole length (power supply under that load, thermals), and its task logs power and throttling so a run that drew on battery or throttled fails its Verify. Its task starts the run through the host's resource gate when the host has one (`host.md` names it); otherwise it checks what else loads the GPU and memory (`host.md` beside this file names the commands) and waits while another job holds them.

A step the owner pre-approves on a condition (a second round if a count reaches N) names the numbers its sizing rests on (the rate, the count, the duration it assumed); when the run shows one of them wrong, the pre-approval lapses and the step goes back to plan step 5 with the new numbers.

Each numeric pass condition is shown to be reachable under the planned measurement before any costly run: work out what an ideal result would score (every upstream stage perfect, every case right) under the thresholds, budgets and combining rule the plan uses, and change the measurement or go back to `brief` when even that cannot pass.

## Pre-registered runs

A run pre-registered before the slice (a committed protocol fixing its inputs, measure and pass rule) is the route for that run and its pass rule is the Verify: the plan cites the commit, checks the inputs are unchanged since, and a quick slice can cover it. An approval given for the run under an earlier process does not carry over; the plan approval is its go.

## During the build

A task whose Verify can pass only after something that has not run yet (a merge of another task, a long run) commits with `Verified: not yet -- runs after <merge of task N | the named run>`. STATE.md `Next:` names what it waits for. The real `Verified:` line goes on a follow-up commit once it has passed. An open `not yet` reaches verify as a criterion without evidence.

When the plan gave a ceiling for a long or costly run, compare what it has used so far (run time, GPU hours, spend: the unit the plan estimated in) with the ceiling, at each task boundary and at each checkpoint the run reports. Time spent waiting for the host's resource gate does not count; time holding a shared environment counts whole, idle included, so between bookings it is handed back, never held idle. Past the ceiling, run `flow-pause` and tell the owner the estimate, the measured figure, the projected rest (with the realised-to-sampled ratio the plan states, where it has one) and the reason; their raise is the go to continue. When the owner's raise sets a total for the slice's runs, a run past its own ceiling but within that total continues without `flow-pause` unless the owner said otherwise, and the overrun is reported at the next task boundary.

# VerdictHub — Multi-Category Adjudication on GenLayer

**Live demo (free): https://deelea.github.io/verdict-hub-genlayer/**

VerdictHub is a free, English-language dApp that puts every common adjudication category behind one GenLayer Intelligent Contract. A user submits a question plus context or evidence; GenLayer validators run an LLM under the Equivalence Principle (`prompt_non_comparative`), reach consensus, and store the verdict on-chain with confidence and reasoning.

## Categories

| Category | Verdict labels | Example use |
| --- | --- | --- |
| `fact-check` | SUPPORTED / REFUTED / INCONCLUSIVE | Verify a public claim against evidence |
| `quote` | AUTHENTIC / MISATTRIBUTED / INCONCLUSIVE | Check who really said a quote |
| `dispute` | SIDE_A / SIDE_B / INCONCLUSIVE | Resolve a freelance or marketplace dispute from stated rules |
| `prediction` | YES / NO / INCONCLUSIVE | Settle whether an event happened |
| `content-review` | APPROVED / REJECTED / INCONCLUSIVE | Moderate content against a stated policy |
| `agent-task` | COMPLETED / FAILED / INCONCLUSIVE | Judge whether an AI agent completed its task |

## How to use the live demo

1. Open https://deelea.github.io/verdict-hub-genlayer/
2. Click **Create / load free account** — the page creates a GenLayer studionet account in your browser and requests free test GEN from the simulator faucet. No wallet extension and no real funds are needed.
3. Click **Deploy VerdictHub contract** — the page fetches `contracts/verdict_hub.py` from this repository and deploys it to studionet with genlayer-js. The deployed address is filled in automatically.
4. Pick a category (or click **Fill an example**), review the question and evidence, then click **Submit for verdict**.
5. Wait for validator consensus. The page reads the stored verdict back from the contract (`get_verdict`) and shows the label, confidence, and reasoning. **Read latest verdict** re-reads `get_last_verdict` at any time.

> Studionet is a temporary simulator network (chain ID 61999, RPC `https://studio.genlayer.com/api`), so deployments and verdicts can be reset by the network. The browser account key is kept only in local storage and must never be used with real funds.

## Intelligent Contract

`contracts/verdict_hub.py` — class `VerdictHub`:

- `adjudicate(category, question, context) -> str` (write): validates the category and input lengths, builds a category-specific adjudication prompt that treats the supplied evidence as untrusted data, runs it with `gl.nondet.exec_prompt(..., response_format="json")` inside `gl.eq_principle.prompt_non_comparative`, then stores the JSON verdict in a `TreeMap` by category, appends it to a `DynArray` history, and updates `last_verdict`.
- `get_verdict(category) -> str` (view): latest stored verdict for one category.
- `get_last_verdict() -> str` (view): most recent verdict across all categories.
- `get_history_count() -> str` (view): number of verdicts stored.
- `get_categories() -> str` (view): the six supported categories.

The contract pins the current GenVM runner with the `Depends` header for `py-genlayer` and follows the non-comparative equivalence pattern from the GenLayer documentation.

## Frontend

`index.html` is a single static page (hosted free on GitHub Pages) using genlayer-js from a CDN:

- `createAccount` / `createClient({ chain: studionet })` for the free browser account,
- `sim_fundAccount` RPC for test GEN,
- `deployContract` with the contract source fetched from GitHub,
- `writeContract` for `adjudicate`, `waitForTransactionReceipt` for the consensus lifecycle,
- `readContract` for `get_verdict`, `get_last_verdict`, and `get_history_count`.

## Why GenLayer

These six categories are subjective judgments that a deterministic contract cannot settle alone. VerdictHub shows how one Intelligent Contract can serve as a reusable adjudication layer for oracles, governance, prediction markets, content platforms, and agent economies — with the verdict, confidence, and reasoning recorded on-chain instead of in a private database.

## License

MIT — free to fork, redeploy, and extend with new categories.
## Deployed on studionet

- Contract: `0xB40eaA52dfE8f516e765bBc50254BdC7b544a5a4` (GenLayer studionet, chain 61999)
- The live demo points at this contract by default, so **Read latest verdict** works immediately.
- Verified end to end on 18 Dec 2026: the fact-check example "Did the Eiffel Tower open to the public in 1889?" was submitted from the live site, reached validator consensus, and the stored verdict read back from the contract was `SUPPORTED` with confidence `100`.

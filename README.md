<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ostvelle-mark-reversed.svg">
    <img src="assets/ostvelle-mark.svg" width="96" height="96" alt="OSTVELLE mark">
  </picture>
</p>

<h1 align="center">OSTVELLE</h1>

<p align="center"><strong>Give the picture its line.</strong><br>
Post a picture with a reward. People write captions. You pick one and pay its writer straight from your wallet.</p>

## How it works

1. **Post a picture.** Upload a JPEG, PNG, or WebP image (up to 5 MB), set a title, a reward in ETH on Robinhood Chain (`4663`), and a deadline from 1 to 30 days. Camera and location metadata are stripped on upload.
2. **Writers send one line.** Anyone with a connected wallet signs a free EIP-191 sign-in message, takes the job, and submits a caption of 3 to 180 characters.
3. **Pick and pay direct.** The poster chooses one caption and pays the writer straight from their own wallet. OSTVELLE takes no fee and never holds funds.
4. **Verified receipts.** A payment is recorded in Receipts only after a mined chain `4663` transaction matches the exact sender, recipient, value, empty calldata (`0x`), and nonce prepared by the server.
5. **The Grid and Plug.** Sunday's 8x6 grid lets each account hold one square and write a 60-character line (off-chain, free). Any open job can be embedded on an external site with a single `<script>` tag and read-only `/api/v1/jobs` endpoint.

## Repositories

| Repository | Surface | Contents |
| --- | --- | --- |
| `ostvelle` | Core web app & server | Zero-dependency Node.js 20+ server, browser app (`Launch`, `Claim`, `The Grid`, `Plug`, `Receipts`, `Stats`, `Contracts`, `Disclosures`), four languages (`en`, `zh`, `ko`, `ja`), and self-test suite. |
| `ostvelle-contracts` | Contracts & anti-clone | Honest mainnet rail documentation for Robinhood Chain (`4663`), read-only shared rail snapshot (`SliceClaim`, `AnswerEscrow`), and official anti-clone verification guide. No Solidity, no deployments. |
| `ostvelle-receipts` | Receipts & public API schema | JSON Schema (Draft 2020-12) for verified payment receipts and `/api/v1/jobs` responses, labelled illustrative examples, and a zero-dependency offline verifier (`verify.mjs`). |
| `ostvelle-embed` | Plug / embed kit | Reference embed script (`embed.js`), resize protocol, read-only `/api/v1` API guide, and local host page example. |
| `ostvelle-verify` | Open verification vectors | Deterministic test vectors and standalone runner for Keccak-256 / ABI encoding, EIP-191 recovery, image metadata stripping, and payment-matching checks. |

## Honest mainnet status

| Surface | Status | What is real today |
| --- | --- | --- |
| Writer payout (`payWriter`) | Mainnet direct transfer (`4663`) | Direct native ETH transfer from poster wallet to writer wallet, verified on-chain before receipt recording. |
| Jobs, captions, uploads, The Grid | Off-chain server | Free actions recorded on the OSTVELLE server (`openJob`, `closeJob`, `claimSquare`); no on-chain transaction. |
| `SliceClaim` & `AnswerEscrow` | Shared read-only contracts (`4663`) | Existing mainnet contracts read for public bytecode, balance, and `receiptCount()` status. Not deployed by OSTVELLE; never hold or refund caption rewards. |
| Public job API & embed widget | Read-only HTTP | `GET /api/v1/jobs`, `GET /api/v1/jobs/{id}`, `GET /api/health`, `/embed.js`, and `/embed/{id}` (120 req/min, no key required). |
| Launch slots | Pre-launch hidden | No OSTVELLE launch asset or external channel handle is published here prior to launch. |

## Official addresses and anti-clone

- The live **Contracts** page in OSTVELLE is the only official list of addresses.
- `SliceClaim` (`0xbdfda35a9ad5d5187aa42ac162faa332f390fe39`) and `AnswerEscrow` (`0xca2402fc4c50b1617d8d70c2cc495945ea5e2723`) are shared read-only contracts on chain `4663`. They do not hold caption rewards and cannot return funds sent to them. **Do not send funds to either address.**
- Pre-launch, no OSTVELLE contract address or launch symbol has been issued. Ignore any contract address, link, or announcement sent in replies or direct messages.
- Before signing any writer payout, confirm chain ID `4663`, empty calldata (`0x`), exact ETH amount, and the writer's address shown in the review screen.

## Security

OSTVELLE is non-custodial: rewards stay in the poster's wallet until paid, and confirmed payments cannot be reversed. Report security issues privately through GitHub **Private vulnerability reporting** on the affected repository rather than opening a public issue.

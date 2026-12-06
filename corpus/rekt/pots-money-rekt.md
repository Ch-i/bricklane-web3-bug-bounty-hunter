---
affected_contracts: []
derives_from: []
id: rekt-pots-money-rekt
ingested_at: '2026-12-06T13:47:52Z'
protocol_category: []
published_at: '2026-12-04T00:00:00Z'
related_swc: []
severity: Critical
source: rekt
source_url: https://rekt.news/pots-money-rekt/
tags:
- rekt
- exploit
- post-mortem
- protocol:pots-money
- protocol:rekt
- loss-bucket:1M-plus
title: POTS Money -  Rekt
vuln_class: []
---

# POTS Money -  Rekt

_Loss: $5,720,000_  
_Incident date: 11/29/2026_  
_Pre-exploit audit: N/A_  

> IBS was advertised with a $1 floor, and its auditor warned that a minter role could mint without limit. On November 29, one key listed in POTS Money's own directory redirected the payout, minted 101 billion IBS and drained $5.72 million from the pool in 62 seconds.


_Source: [https://rekt.news/pots-money-rekt/](https://rekt.news/pots-money-rekt/)_


---

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2023/01/pots-money-rekt-header.png)


_[IBS had a $1 floor](https://potsdefi.com/money/ibs-token/). Its mint had no ceiling._

**On November 29, 2026, starting at 04:47:23 UTC, [the account POTS Money's documentation identified as its price-stability executor minted 1 billion IBS through the stabilizer contract and sold them into the PancakeSwap pool](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/), then minted 100 billion more 62 seconds later.**

[Two swaps took $5.72 million USDT](https://www.tokenpost.com/news/technology/65473) and left roughly $76 behind.

[A March 2026 ScaleBit audit flagged unlimited minting rights granted to the token's RBS module](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), and recorded that a multisig and timelock would arrive "once the protocol reaches stability."

Stability came at [about $0.00000008, by 05:48 UTC](https://www.newsbtc.com/crypto-news/bnb-chain-exploit-pots-money-ibs-token/).

[By TokenPost's November 30 report](https://www.tokenpost.com/news/technology/65473), POTS Money had announced neither the attack nor a compensation plan.  
  
**They have yet to since, [neither on their site](https://potsdefi.com/) or their [seldomly used Twitter account](https://x.com/pots_market).**

_[If the first mint alone printed 1,148 times the circulating supply](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/) through the [module built to defend the floor](https://potsdefi.com/money/ibs-token/), what was POTS Money actually stabilizing?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/09/rekt-investigates-linebreak.png)
_Credit: [POTS](https://potsdefi.com/money/ibs-token/), [Blockchain Observatory](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/), [ScaleBit](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), [NewsBTC](https://www.newsbtc.com/crypto-news/bnb-chain-exploit-pots-money-ibs-token/), [TokenPost](https://www.tokenpost.com/news/technology/65473), [Blockaid](https://x.com/blockaid_/status/2126903947679904206), [BitOK](https://x.com/BitOK_org/status/2127413225121890792), [CertiK](https://skynet.certik.com/projects/pots-money), [Sigintzero](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), [XDRIP Central](https://xdripcentral.com/blog/pots-money-ibs-single-key-mint-drain-bnb-chain), [mooncake](https://x.com/mooncake3997/status/2126960194949464543), [Grok](https://x.com/grok/status/2126960369398682086)_

**[Blockaid's alert said the attack was still ongoing](https://x.com/blockaid_/status/2126903947679904206). By then, [the last mint had landed more than ten minutes earlier](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/), and the pool held about $76.**

At 04:59 UTC on November 29, [Blockaid posted that a privileged governance account had minted 1 billion IBS into the IBS/USDT pool and swapped it for roughly $5.71M in USDT](https://x.com/blockaid_/status/2126903947679904206), across about two mint-and-dump sequences. "Attack still ongoing."

The chain had already finished the story.

**[Block 136,361,025](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/) landed at 04:47:23 UTC. [One mint, 1 billion IBS, one swap](https://bscscan.com/tx/0xb4afba99752a799184c642046d9a9ef950c27f5204790f477901b83550136cd6):** 5,710,306.09 USDT out of the pool.

_Eleven seconds later, [the same address moved the proceeds to another wallet](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/)._

**At 04:48:25 UTC, [the account minted another 100 billion IBS and sold it into what remained](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/). The sale returned about 14,213 USDT, leaving $76 in the pool.**

A hundred billion tokens for fourteen thousand dollars. The second mint swept the floor of a pool that was already bare.

[Together, the two mints came to 101 billion IBS](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/). Do the math, that is roughly 116,000 times the [871,020 tokens in circulation that morning](https://www.tokenpost.com/news/technology/65473).

[Blockaid's roughly $5.71 million](https://x.com/blockaid_/status/2126903947679904206) matched the size of the first swap. The second pushed the total to [5,724,519 USDT](https://www.tokenpost.com/news/technology/65473) ($5.72 million), a figure some early reports never picked up.

_One minute after its alert, at about 05:00 UTC, [Blockaid listed three exploiter addresses](https://x.com/blockaid_/status/2126904029452312685), plus an example transaction, the pool, the token and a victim contract._  
  
**At 05:00 UTC, BscScan showed the signer with [95,964 transactions and $199.41](https://bscscan.com/address/0xED8b85788E15305c59De904fCAAC0F2c9c4Bd41b) to its name.**

That reads like a working bot, not a burner wallet. [BitOK counted 49 consecutive transactions from the key](https://x.com/BitOK_org/status/2127413225121890792), all on the bot's usual gas settings.

At 07:14 UTC, [PeckShield put the loss at $5.7M](https://x.com/PeckShieldAlert/status/2126937785773039745), reported IBS down 100%, and named the wallet holding the stolen funds.

**Proceeds Wallet:**  
[0x25d21cf1d1036379a9e1ac6fcc0b9464c5ccced2](https://bscscan.com/address/0x25d21cf1d1036379a9e1ac6fcc0b9464c5ccced2)

_**[CertiK's monitoring page for POTS Money logged the day as a volume event](https://skynet.certik.com/projects/pots-money):** "Volume 24h Spiked 3,217.29%."_  
  
Technically accurate.

The next morning, [BitOK reported something the early alerts hadn't mentioned](https://x.com/BitOK_org/status/2127413225121890792). About half an hour before the first mint, [the governance key used by POTS Money's trading bot redirected USDT proceeds to a new wallet](https://x.com/BitOK_org/status/2127413225121890792).  
  
**[Sigintzero's reading of the stabilizer's event logs confirmed the call](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain):** A setTreasury at 04:14:42 UTC moved the payout address away from the Safety Treasury multisig.

And POTS Money? Zero coverage, no incident notice, no post-mortem, [no compensation plan](https://www.tokenpost.com/news/technology/65473).

The security firms filled in the timeline. The protocol left it blank.

**Whether the key was stolen or misused is [still unconfirmed](https://observatorioblockchain.com/defi/pots-money-clave-emision-vacio-pool-bnb-chain/).**

_If the account that emptied the pool was the one POTS Money's docs put in charge of keeping it stable, who exactly needed to break in?_

### Stability, Pending  
  
_POTS Money sold IBS as money with a floor._

**The project's IBS page calls it an algorithmic, collateral-backed token with "[a $1 minimum floor, not a $1 peg](https://potsdefi.com/money/ibs-token/)." Every IBS issued, it says, is backed by at least $1 in LP assets.**

Layers of reserves were meant to hold that line.  
  
First, protocol-owned liquidity in the IBS/USDT pool, [described as immutable and unable to be moved](https://potsdefi.com/money/).  
  
**[Second, Range Bounded Stability](https://potsdefi.com/money/ibs-token/):** Buy back and burn IBS below 0.95 times backing, mint fresh IBS and absorb USDT above 1.10 times.  
  
_"[Fully automated](https://potsdefi.com/money/ibs-token/)," the docs say, with no governance approval required for routine operations._

**The security pages stacked the promises higher. [Strategic decisions needed a 25-of-50 multisig](https://potsdefi.com/money/).**  
  
**The project's pages describe a timelock before passed proposals execute, but disagree on its length:** [24 hours](https://potsdefi.com/ecosystem/governance/) on the governance page, [48 hours](https://potsdefi.com/security/treasury-multisig/) on the treasury multisig page.  
  
[No single person, the founding team included](https://potsdefi.com/security/treasury-multisig/), could unilaterally touch treasury funds.

"[POTS has no controlling team](https://potsdefi.com/ecosystem/governance/)," the governance page says.  
  
_The contracts page adds that "[the logic is immutable](https://potsdefi.com/resources/contracts/)."_

**Every one of those promises can be true at once. Each guarded something else: the liquidity, the treasury, the vote. None of them guarded the mint.**

The treasury multisig page draws the boundary itself. [The 25-of-50 multisig signs off on Safety Treasury deployment and treasury allocation](https://potsdefi.com/security/treasury-multisig/).  
  
The multisig page's scope table lists RBS bands under protocol parameters, marked ["Smart contract"](https://potsdefi.com/security/treasury-multisig/) rather than 25-of-50, and says parameter changes and automated contract logic "execute separately."  
  
Neither page says who holds the key.

_[POTS Money's docs site tells it differently](https://docs.pots.money/how-ibs-works/smart-treasury). It puts parameter updates behind the 25-of-50 and lists the RBS bands as "DAO-adjustable."_  
  
**Two official pages, two answers.**

Either way, the multisig never had to approve a mint.

An automated mint still needs someone to call it.

**POTS Money's contract directory names that someone:** The [RBS Executor](https://potsdefi.com/resources/contracts/), an [externally owned account, a single key](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).  
  
_No contract code behind it. One private key, one signature_.

**In practice, "automated" meant a key that signs. [BitOK called it "the governance key used by POTS Money's trading bot," and said "a single key could mint tokens without limits and redirect proceeds without multisig approval or a timelock."](https://x.com/BitOK_org/status/2127413225121890792)**  
  
POTS has not confirmed that account, and other reports say who controlled the key is not established.

On November 29, [that key signed for 101 billion IBS](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).

[ScaleBit had described that power](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf) eight months earlier.

_[Between March 16 and March 23, 2026, auditors jolyon and s3cunda reviewed four IBS contract files](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf) for ScaleBit._  
  
**[Finding TSY-7, filed under Centralization](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), laid it out. One governance address held every admin power in Token.sol and TokenSystem.sol, including the right to grant and revoke the minter role.**  
  
That role, granted to the "minter" and "rbs" addresses, [allowed unlimited minting](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf). "No timelock on parameter changes," the finding adds.

ScaleBit [recommended a multisig and a timelock](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf).

[The report records the response](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf). Minting and burning ran automatically through oracle prices and the RBS system, and governance-managed parameters were standard practice in algorithmic stablecoin protocols, "[similar to mature projects like Olympus DAO](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf)."  
  
_The multisig and timelock would be introduced "[once the protocol reaches stability](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf)."_

**In the meantime, the team [burned a large share of its IBS/USDT LP tokens](https://bscscan.com/tx/0x11476de0d9dede594ccb01331c040243201d2a091821849ec248fca68cfee84c) and [renounced ownership of the IBS token contract](https://bscscan.com/tx/0xca7e688a2f966d39cb8274a100d7a5035e8bc99204daaa43d8de300cd668f75f).**

ScaleBit accepted both as partial mitigation and marked TSY-7 "[Partially Fixed](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf)."  
  
**[Its reasoning](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf):** The permissions mainly supported automated economic mechanisms rather than arbitrary manipulation.

[ScaleBit's audit found that a single governance address held the administrative privileges on the IBS contracts](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), including the power to grant or revoke the minter role.  
  
_[The IBS token contract then executed renounceOwnership()](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), which ScaleBit said "materially" mitigated the risk._  
  
**The account that minted, [per XDRIP Central's review of the transactions](https://xdripcentral.com/blog/pots-money-ibs-single-key-mint-drain-bnb-chain), was 0xED8b…Bd41b, which POTS's docs list as the "RBS Executor." It called the RBS Stabilizer.**  
  
**Ownership renounced on the IBS token contract (May 1st 2026):**  
[0xca7e688a2f966d39cb8274a100d7a5035e8bc99204daaa43d8de300cd668f75f](https://bscscan.com/tx/0xca7e688a2f966d39cb8274a100d7a5035e8bc99204daaa43d8de300cd668f75f)

[POTS Money's risk page told users to "verify that POTS contract ownership is renounced to the zero address on BSCScan" by calling owner()](https://potsdefi.com/security/risk-disclosures/) and expecting a dead address.  
  
[The security page says a renounced owner means "no modifications, no backdoors, no admin keys."](https://potsdefi.com/security/) A separate panel on the same page lists "no minting capability" beside "ownership renounced to zero address."

_The audit's scope left a gap. [ScaleBit's report lists four reviewed files, constant.sol, TokenSystem.sol, Token.sol and Distributor.sol, and none is an RBS Stabilizer contract](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf). It does note that MINTER_ROLE was granted to "minter" and "rbs," and it repeats the team's description of RBS, but it doesn't say it reviewed that code._

**[The executor called the Stabilizer to mint the first 1 billion IBS](https://xdripcentral.com/blog/pots-money-ibs-single-key-mint-drain-bnb-chain), then made a second call that minted 100 billion.**  
  
[TSY-7 names the minter-role holder only as "rbs," with no address](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), so the report doesn't confirm it is the Stabilizer the executor called on Nov. 29.

In its reply to ScaleBit's audit, the POTS Money team described the minter and burner roles as ["primarily granted to the RBS contract and bond contracts,"](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf) which it said operate "according to predefined economic parameters."  
  
[According to Sigintzero](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), on November 29 one executor key was calling that contract and supplied the amount to mint, a "caller-chosen amount."

  
_No cap stopped either mint. [The first call created roughly 1,148 times the circulating supply](https://www.tokenpost.com/news/technology/65473). The [second came 62 seconds later and created a hundred times as much](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain)._

  
**The project's [IBS page describes RBS minting when IBS trades above 110% of backing](https://potsdefi.com/money/ibs-token/).**

[Sigintzero says the chain shows, in its decoding, "a caller-chosen amount,"](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain) though it can't rule out a band check on an input it cannot see.

  
ScaleBit's March audit found the minter role controlled ["solely by governance,"](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf) with no timelock on parameter changes.  
  
As of Nov. 30, [Sigintzero reported the Stabilizer still held the minter role](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).  
  
**Whether that key was stolen or used by someone who already held it, the design priced both outcomes the same at one signature.**  
  

_If the trail is the only thing still talking, what does it say about who held that key?_

  

### Change of Address

  
_The money had a forwarding address half an hour before it existed._

**At 04:14:42 UTC, [the RBS Executor called setTreasury on the RBS Stabilizer](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).**  
  
The contract's USDT payout destination had been the Safety Treasury, [the 25-of-50 multisig reserve POTS Money advertised](https://potsdefi.com/security/treasury-multisig/). One call later, it pointed somewhere else.

**Signer, listed as RBS Executor in POTS Money's contract directory, and among the exploiter addresses Blockaid listed:**  
[0xED8b85788E15305c59De904fCAAC0F2c9c4Bd41b](https://bscscan.com/address/0xED8b85788E15305c59De904fCAAC0F2c9c4Bd41b)

**Contract called, the RBS Stabilizer:**  
[0xCBA922f6aff0EC8CB0703D44249456Ef779A394C](https://bscscan.com/address/0xCBA922f6aff0EC8CB0703D44249456Ef779A394C)

**Safety Treasury, the original payout destination:**  
[0x5BB0d5Cb2276a054d933B14D023A2063CF8F28Ce](https://bscscan.com/address/0x5BB0d5Cb2276a054d933B14D023A2063CF8F28Ce)

**New payout destination, one of the [three exploiter addresses Blockaid listed](https://x.com/blockaid_/status/2126904029452312685):**  
[0x93f207f935a33df675a020846d6feaa50e56472c](https://bscscan.com/address/0x93f207f935a33df675a020846d6feaa50e56472c)

**setTreasury call, payout redirected at 04:14:42 UTC. The State tab shows the Stabilizer's storage slot 2 changing from the Safety Treasury (0x5BB0…28Ce) to 0x93f2…472c:**  
[0x2616307a0c5cdb8f57306bf462817fc31ab7ccf1d1d392ab0f36a34887a17eeb](https://bscscan.com/tx/0x2616307a0c5cdb8f57306bf462817fc31ab7ccf1d1d392ab0f36a34887a17eeb#statechange)

Ten seconds later, [the executor sent one raw unit of USDT down the new route](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).

**transferToTreasury at 04:14:52 UTC, which [Sigintzero reads as a test of the new route](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain):**  
[0xd24175ae718e14f3f47668e46e5a0821725c935e21eb98c76258731e9858c3fa](https://bscscan.com/tx/0xd24175ae718e14f3f47668e46e5a0821725c935e21eb98c76258731e9858c3fa)

_No timelock. No second signer. No check that the destination was the multisig the docs described. All three come from [Sigintzero's reading of the call's on-chain behavior](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), since the Stabilizer's source code is unverified._  
  
**POTS Money's own page says treasury movements require [25-of-50 approval and a 48-hour timelock](https://potsdefi.com/security/treasury-multisig/). It does not say whether repointing the Stabilizer's payout counts as one.**

Nobody had to crack the multisig. The money simply stopped going there.

For the next half hour, the executor kept making routine trades. [Eight routine RBS sweeps sent about 2,011 USDT of ordinary proceeds to the new address](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).  
  
Ordinary income, unfamiliar mailbox.

**Routine sweep 1, 1,292.19 USDT:**  
[0x8f776f14bdb9988b74ad437cc4e76e0ada6b2a7c81f19ed03c457bfdd9ba39e2](https://bscscan.com/tx/0x8f776f14bdb9988b74ad437cc4e76e0ada6b2a7c81f19ed03c457bfdd9ba39e2)

**Routine sweep 2, 120.92 USDT:** 
[0x33b114b92620dfb766c2ecb68e671aa628de568d8d92782ebfe7b0f7587cf6e3](https://bscscan.com/tx/0x33b114b92620dfb766c2ecb68e671aa628de568d8d92782ebfe7b0f7587cf6e3)

**Routine sweep 3, 90.69 USDT:**  
[0xb3c13ecf49fbdbe8ff557ee7b5159dfc860c105951b4927debc78f329f678317](https://bscscan.com/tx/0xb3c13ecf49fbdbe8ff557ee7b5159dfc860c105951b4927debc78f329f678317)

**Routine sweep 4, 103.63 USDT:**  
[0x1751ad2f5f34ce7ed66a94068da10265420d7627ee50cbf078f4afbd02f1e4f8](https://bscscan.com/tx/0x1751ad2f5f34ce7ed66a94068da10265420d7627ee50cbf078f4afbd02f1e4f8)

**Routine sweep 5, 125.21 USDT:**  
[0x3d5435aa779b2c3ab692eca7757bc948675355af97009f38d22931e379711265](https://bscscan.com/tx/0x3d5435aa779b2c3ab692eca7757bc948675355af97009f38d22931e379711265)

**Routine sweep 6, 104.95 USDT:**  
[0x58987b991d733d84bf61e1eed7c669dbeecb6ff43a3d653dc0d86c8919de6cce](https://bscscan.com/tx/0x58987b991d733d84bf61e1eed7c669dbeecb6ff43a3d653dc0d86c8919de6cce)

**Routine sweep 7, 77.68 USDT:**  
[0x4130fad9bed629422892c72ad71a184d61cbf17f59cafe74364837e387f45a7d](https://bscscan.com/tx/0x4130fad9bed629422892c72ad71a184d61cbf17f59cafe74364837e387f45a7d)

**Routine sweep 8, 95.01 USDT:**  
[0x1ad9b630449f1780e9723bab6e4727d265d5d607014e92f0377de0c46b9199cd](https://bscscan.com/tx/0x1ad9b630449f1780e9723bab6e4727d265d5d607014e92f0377de0c46b9199cd)

_None of the eight was theft. Each was the same small trade the bot had made all night, now paid to the new address, and together they show the redirect was live for 32 minutes and 41 seconds before the first mint._

**Whether the bot ran unaware or the keyholder left it running, [Sigintzero says, the chain can't tell.](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain)**

Then the printer was turned on.  
  
**IBS token contract:**  
[0x255e746aBb8D9Acac00d6d023e5E63E3b8DFA7cd](https://bscscan.com/token/0x255e746aBb8D9Acac00d6d023e5E63E3b8DFA7cd)

**IBS/USDT pool ([PancakeSwap V2](https://www.dextools.io/app/en/bnb/pair-explorer/0x2a4b99a9c4544d35e8d266111c50b67fea01d53d)):**  
[0x2a4B99A9c4544D35e8D266111c50B67fEA01d53d](https://bscscan.com/address/0x2a4B99A9c4544D35e8D266111c50B67fEA01d53d)

**First mint and sale, 1,000,000,000 IBS for [5,710,306.09 USDT](https://news.bitcoin.com/security/ibs-token-crashes-to-zero-after-5-72m-pots-money-exploit/) at 04:47:23 UTC:**  
[0xb4afba99752a799184c642046d9a9ef950c27f5204790f477901b83550136cd6](https://bscscan.com/tx/0xb4afba99752a799184c642046d9a9ef950c27f5204790f477901b83550136cd6)

**[Sweep of about 5,710,431 USDT to the new destination](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain) at 04:47:34 UTC:**  
[0xfa14e80bbdd33a41faea301b9d523bf28073cc9233294095849a94a512214795](https://bscscan.com/tx/0xfa14e80bbdd33a41faea301b9d523bf28073cc9233294095849a94a512214795)

_The pool kept trading in the gap between mints. [56 buy swaps landed in those 62 seconds](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain)._  
  
**Even after 13 small sells, [the pool's USDT rose from about 7,561 to 14,289](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain). Someone, or something, saw IBS at a fraction of a cent and bought the dip.**

**[Second mint and sale](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), 100,000,000,000 IBS for [14,212.91 USDT](https://news.bitcoin.com/security/ibs-token-crashes-to-zero-after-5-72m-pots-money-exploit/) at 04:48:25 UTC:**  
[0x3eadea3c208be69b2b9d5b7fe99354ed09f85e6d0f9de3203054868ab02d5caa](https://bscscan.com/tx/0x3eadea3c208be69b2b9d5b7fe99354ed09f85e6d0f9de3203054868ab02d5caa)

The second sale took out 14,212.91 USDT, [about half of it the dip-buyers' money](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).

The printer wasn't done.

_A final sweep at 04:48:27 UTC brought the new destination's total to [5,726,655 USDT](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), routine proceeds included._

**Final sweep at 04:48:27 UTC:**  
[0xdc08e881470d50c737f7f57598a52e00ca8624bc871f7a257923ddee4da9d328](https://bscscan.com/tx/0xdc08e881470d50c737f7f57598a52e00ca8624bc871f7a257923ddee4da9d328)

The USDT did not stay put. The new payout address [forwarded its full balance to a single wallet in 12 transfers](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).


**Proceeds Wallet:**  
[0x25d21cf1d1036379a9e1ac6fcc0b9464c5ccced2](https://bscscan.com/address/0x25d21cf1d1036379a9e1ac6fcc0b9464c5ccced2)

_Between 12:28 and 20:26 UTC, [that wallet split the funds across five addresses](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain)._

**Five split addresses are as follows (funds were sent over several transactions)...**  
  
**Split address 1 - 600,000 USDT:**  
[0x718952ba516e58113eebfdc4cb53db7b135a8f2f](https://bscscan.com/address/0x718952ba516e58113eebfdc4cb53db7b135a8f2f)

**Split address 2 - 800,000 USDT:**  
[0x9e17df3496018a6ff0dfb10e2a0585c0b2a82487](https://bscscan.com/address/0x9e17df3496018a6ff0dfb10e2a0585c0b2a82487)

**Split address 3, Pots Money: Deployer - 1,610,001 USDT:**  
[0x5e1913f150ac343a6fe04aa87c1e487a29a91e94](https://bscscan.com/address/0x5e1913f150ac343a6fe04aa87c1e487a29a91e94)

**Split address 4 - 1,100,000 USDT:**  
[0x0b970c75ce87a01e427e0d70a91a504327a3b165](https://bscscan.com/address/0x0b970c75ce87a01e427e0d70a91a504327a3b165)

**Split address 5 - 1,616,280.39 USDT:**  
[0x9d7bf4ffcbd51b19854db80f71330ee65d9f1e50](https://bscscan.com/address/0x9d7bf4ffcbd51b19854db80f71330ee65d9f1e50)

[One of BitOK's three destinations is the "IBS creator's address,"](https://x.com/BitOK_org/status/2127413225121890792) and BitOK publishes no address for it. The $1.61M matches split address 3, the one BscScan labels Pots Money: Deployer.

Earlier that day, BitOK says, [the creator's address demanded that 90% be returned to the treasury](https://x.com/BitOK_org/status/2127413225121890792).

**[The demand is on-chain](https://bscscan.com/tx/0xb214fc9660dfabb2f1dbea483a25c660c1e2b97619b957a4e578a8cc249bef17):** The address BscScan labels Pots Money: Deployer sent a message to the new payout address, claiming to be the team. It asked for 90% (5,153,989.50 USDT) to go back to the Safety Treasury within 48 hours and offered the other 10% (572,665.50 USDT) as a bounty.

**Safety Treasury:**  
[0x5BB0d5Cb2276a054d933B14D023A2063CF8F28Ce](https://bscscan.com/address/0x5BB0d5Cb2276a054d933B14D023A2063CF8F28Ce)

**Bounty Message:**  
[0xb214fc9660dfabb2f1dbea483a25c660c1e2b97619b957a4e578a8cc249bef17](https://bscscan.com/tx/0xb214fc9660dfabb2f1dbea483a25c660c1e2b97619b957a4e578a8cc249bef17)

Only [$1,100 was returned.](https://x.com/BitOK_org/status/2127413225121890792)

**Returned to the Safety Treasury - 1,100 USDT, in two transfers from the proceeds wallet:**  
[0xcc8b8b9524e441bed9ed717ebd91dab4668c902bf6b6fef4837d8d40b873de09](https://bscscan.com/tx/0xcc8b8b9524e441bed9ed717ebd91dab4668c902bf6b6fef4837d8d40b873de09) (100 USDT)  
[0xb926b77337550d14a3f2dfefb1cfdbe0612ff5bd93d72ceef004c194c3b28bc2](https://bscscan.com/tx/0xb926b77337550d14a3f2dfefb1cfdbe0612ff5bd93d72ceef004c194c3b28bc2) (1,000 USDT)

_Why would an address demanding 90% back end up receiving $1.61M, and who is left to explain it?_

### Still Listed

  
_Days after the drain, POTS Money has not explained itself._  
  

**As of the latest coverage, there is no post-mortem, not even a mention of the hack from POTS, at least publicly.**

The only message found claiming to speak for the team was the on-chain bounty message.

  
The chain may have answered instead.  
  
On November 30, [Sigintzero found the stabilizer still held the IBS minter role](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), its governance address was still the executor key, its payout still pointed at [0x93f207f935a33df675a020846d6feaa50e56472c](https://bscscan.com/address/0x93f207f935a33df675a020846d6feaa50e56472c), and paused() returned false.  
  
_[BitOK likewise found the redirected treasury address unchanged as of Nov 30](https://x.com/BitOK_org/status/2127413225121890792), with the key gone quiet._  
  
**As of those reads, the stabilizer still held the minter role, the executor key was still its governance, the payout still pointed at the new address, and the pause flag read false.**  
  

The stabilizer is also hard to read. [Sigintzero found it behind an upgradeable proxy with unverified implementation code, whose upgrade admin is owned by a separate externally owned account.](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain)  
  
[The contracts page says of every contract it lists that "the code is open-source](https://potsdefi.com/resources/contracts/), the logic is immutable."

[Sigintzero found the stabilizer behind an upgradeable proxy whose upgrade admin is owned by a separate externally owned account](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), with unverified implementation code.  
  
_A promise of fixed, open logic is hard to square with logic that an admin can swap and outsiders can't read._

  

**As far as who holds that upgrade key. [CertiK's Skynet page lists a Bronze team-verification badge for four core members](https://skynet.certik.com/projects/pots-money), granted May 28, 2026, with re-evaluation "Due."**  
  
[POTS's security pages promise](https://potsdefi.com/security/) more than CertiK's own pages show. [POTS's security page says its contracts are "audited by CertiK" and Bitlabs, that "all audit reports are publicly available,"](https://potsdefi.com/security/) and that CertiK Skynet provides "continuous real-time monitoring of POTS contracts post-audit."  
  
[It also advertises a "$1,000,000 USD bug bounty via CertiK Skynet - active and open,"](https://potsdefi.com/security/) covering "all critical vulnerabilities in POTS smart contracts and infrastructure."

  
CertiK's Skynet profile [lists two audit entries under Code Security](https://skynet.certik.com/projects/pots-money#code-security).

_[The first is marked "Completed."](https://skynet.certik.com/projects/pots-money#code-security) Its report is marked "Non Disclosed."_

**[The second reads "Pots Money audit is in progress](https://skynet.certik.com/projects/pots-money#code-security). Remediating Findings 99%." Its description says CertiK's experts are reviewing updates "based on recommendations provided in the preliminary report."**  
  
[Under the "IBS" tab, the audit is marked "Completed,"](https://skynet.certik.com/projects/pots-money#code-security) and its report is marked "Non Disclosed."

  

[Under the "Pots - audit" tab, the entry reads "Pots Money audit is in progress](https://skynet.certik.com/projects/pots-money#code-security). Remediating Findings 99%." Its description says CertiK's experts are reviewing updates "based on recommendations provided in the preliminary report."  
  

No report is linked from either tab.

_[POTS's security page lists two CertiK links](https://potsdefi.com/security/), "[POTSMoney Security Monitor](https://skynet.certik.com/projects/pots-money)" and "[IBS Smart Contracts Audit.](https://skynet.certik.com/projects/pots-money)" Both open the same Skynet profile, which links to no audit report._

**The same profile says "Monitoring is not enabled for this profile." Under [Operational Resilience](https://skynet.certik.com/projects/pots-money#operational-resilience), it lists "No CertiK Bug Bounty," with CertiK and third-party bounties both marked "No."**

The CertiK page where a Pots Money bounty program would sit [returns "Page not found."](https://hunt.certik.com/explore/pots-money)

[The one audit POTS's page links to a report for is not CertiK's](https://potsdefi.com/security/). Under a heading that reads "Bitlabs," the ["IBS-POTS Contract Audit Report" link](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf) opens a PDF hosted by ScaleBit.  
  
[Its auditors reviewed four files between March 16 and 23, 2026](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), and none of them was an RBS Stabilizer file.  
  
_The stabilizer contract that performed the mint, [was not in that audit's listed scope](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain)._

**[The report's one centralization finding, TSY-7, said a single governance address controlled the minter role, that the role allowed unlimited minting](https://potsdefi.com/security/), and that parameter changes had no timelock.**

ScaleBit recommended a multisig and a timelock, and marked the finding ["Partially Fixed"](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf).

Think of an inspector who tests the doors in the lobby, notes that one master key opens every room, and records the owner's promise to change the locks later.  
  
The room where the key was eventually used was never on the inspection list.

_POTS could answer most of the questions above in a single post. [Its Twitter account shows two posts](https://x.com/pots_money/status/2125962210338058518), both from November 26, three days before the exploit._  
  
**The link on their Twitter page is a red flag. It points to potsmoney.vercel.app, not the defi.pots.money site [CertiK lists](https://skynet.certik.com/projects/pots-money) as the project's website.**  
  
[The later of POTS's two remaining Twitter posts, published November 26](https://x.com/pots_money/status/2126009359960359061), says "$IBS claims are open" and links to a claim page. [That page](https://potsmoney.vercel.app) is titled "POTS—ClaimRewards,"showsa" 0" rewards pool beside "CLAIM OPEN," and asks users to connect a wallet. Nothing shows it drains wallets, but an empty-pool claim page on a shared hosting domain is a warning sign.  
  
[POTS's other remaining post, from November 26, is generic advice to revoke old token approvals and size positions](https://x.com/pots_money/status/2125962210338058518) "so you can sleep."  
  
[One person asked Grok why only two posts](https://x.com/mooncake3997/status/2126960194949464543) remained.

_[Grok replied that the account's earlier history had disappeared](https://x.com/grok/status/2126960369398682086). It called the combination of a new account, a Vercel claim site with an empty pool and deleted history "classic high-risk red flags," and told readers not to connect their wallets._  
  
**It is consistent with CertiK's profile, [which lists an eight-month-old account with 9,201 followers](https://skynet.certik.com/projects/pots-money), while the live profile says it joined in November 2026 with 135.**  
  
POTS's Twitter account hasn't mentioned the exploit.  
  
The only message tied to the project is on-chain. [An alleged county offer was sent from the address BscScan labels "Pots Money"](https://bscscan.com/tx/0xb214fc9660dfabb2f1dbea483a25c660c1e2b97619b957a4e578a8cc249bef17) to the [wallet that received the stolen USDT](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain).  
  
[It claims to come from the team and offers to return 90% (5,153,989.50 USDT) to the Safety Treasury within 48 hours](https://bscscan.com/tx/0xb214fc9660dfabb2f1dbea483a25c660c1e2b97619b957a4e578a8cc249bef17), keeping 10% (572,665.50 USDT) as a bounty.  
  
Anyone holding that address's key could have written it, and no verified channel has confirmed it.

  

**With the team's official channels silent, what's left is the security page it published before the exploit.**  
  

_If the only audit report POTS published never listed the contract that did the minting, what was the audit page really verifying?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/03/rekt-linebreak.png)



_The multisig was on the website. The printer never answered it._

  
**[A March audit named that power](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf), and the team replied that a multisig and timelock would come "[once the protocol reaches stability](https://scalebit.xyz/reports/IBS-POTS-CONTRACT-Audit-Report-5-1-2026.pdf)."**
  
On November 29, [a single externally owned key](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain) minted 101 billion IBS and pulled [5,724,519 USDT out of the pool in 62 seconds](https://www.tokenpost.com/news/technology/65473).

  
Thirty-two minutes earlier, [the same key had redirected the payout](https://x.com/BitOK_org/status/2127413225121890792) away from the multisig POTS advertised as [25-of-50](https://potsdefi.com/security/treasury-multisig/), so the money never had to get past it.

  
**A day later, [Sigintzero found the minter role, the governance key and the redirect all still in place](https://sigintzero.com/blog/pots-money-5-72m-rbs-executor-mint-drain), and [the project that had promised no single actor could access treasury funds](https://potsdefi.com/money/) had published nothing at all.**  
  
**The warning signs have piled up since:** CertiK audit entries that link to no report, no CertiK bounty listing, a Twitter feed cut to two posts and a claim page with an empty pool. None of it shows who held the key.  
  
POTS has gone quiet on the one question that matters. Whether that is a team that lost its keys or one that used them, the chain doesn't say.

  
**Stolen or simply used, the key cost holders the same.**

  
_How many multisigs in DeFi are still guarding a vault the money stopped flowing into?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/08/rekt-outline-conc.png)

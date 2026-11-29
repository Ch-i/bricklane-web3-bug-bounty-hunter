---
affected_contracts: []
derives_from: []
id: rekt-k3-capital-rekt
ingested_at: '2026-11-29T13:39:04Z'
protocol_category: []
published_at: '2026-11-25T00:00:00Z'
related_swc: []
severity: Critical
source: rekt
source_url: https://rekt.news/k3-capital-rekt/
tags:
- rekt
- exploit
- post-mortem
- protocol:k3-capital
- protocol:rekt
- loss-bucket:1M-plus
title: K3 Capital -  Rekt
vuln_class: []
---

# K3 Capital -  Rekt

_Loss: $3,430,000_  
_Incident date: 11/18/2026_  
_Pre-exploit audit: N/A_  

> The sBOLD vault at K3 Capital lost $3.43 million on November 18. K3 says swap() checked that enough BOLD arrived, not that the router took the collateral or its approval was cleared. Attackers inflated the share price, redeemed and used the stale approval to reclaim it.


_Source: [https://rekt.news/k3-capital-rekt/](https://rekt.news/k3-capital-rekt/)_


---

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2023/01/k3-capital-rekt-header.png)


_Four WETH went into K3 Capital's sBOLD vault. [Four WETH came back out.](https://x.com/k3_capital/status/2123395654214967426)_  
  
**Repeated across the attack, [that round trip helped drain roughly 3.43 million BOLD](https://x.com/k3_capital/status/2123395654214967426), worth [about $3.43 million](https://unchainedcrypto.com/k3-capital-pauses-sbold-contracts-blockaid-says-attackers-have-drained-3-43m/).**  
  
On November 18, [attackers emptied 99.9% of the vault in about seven and a half minutes](https://x.com/k3_capital/status/2123395654214967426), part of 99 drain transactions in all.

[The trick lived inside a public swap() function](https://x.com/k3_capital/status/2123395654214967426). It counted the BOLD arriving, never checked whether the approved collateral had left, [and left the router's unused approval in place](https://x.com/k3_capital/status/2123395654214967426).  
  
[Attackers inflated the share price](https://x.com/k3_capital/status/2123395654214967426), cashed out, then took their donation back.  
  
_The wallet that deployed the exploit code was not the first to use it. [A copycat MEV bot, by Bitquery’s reading, got there 24 seconds earlier](https://bitquery.io/investigations/k3-capital-sbold-hack)._

**A separate MEV bot later extracted 56% of the drained funds, [according to Bitquery’s analysis](https://bitquery.io/investigations/k3-capital-sbold-hack).**  
  
As attackers competed for inclusion, [they paid about 986 ETH to Ethereum’s block builders, more than half the value of the vault’s loss](https://x.com/k3_capital/status/2123395654214967426).  
  
Builders [passed nearly all of that value on to validators through MEV-Boost](https://x.com/k3_capital/status/2123395654214967426).

Bitquery [found no sign that builders knew what the bot was doing](https://bitquery.io/investigations/k3-capital-sbold-hack).  
  
[K3 lists builders and validators as recipients of exploit proceeds, not as participants in the attack](https://x.com/k3_capital/status/2123395654214967426). Lido’s execution-layer rewards vault was the largest single validator fee recipient.

  
**[The vault was paused about 32 minutes after 99.9% of its assets](https://x.com/k3_capital/status/2123395654214967426) had been drained.**

_When more than half the loss ends up paying for the race, who exactly was this vault working for?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/09/rekt-investigates-linebreak.png)
_Credit: [K3 Capital](https://x.com/k3_capital/status/2123395654214967426), [Unchained](https://unchainedcrypto.com/k3-capital-pauses-sbold-contracts-blockaid-says-attackers-have-drained-3-43m/), [Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack), [Blockaid](https://x.com/blockaid_/status/2123036162847613184), [ExVul](https://x.com/exvulsec/status/2123050344897011804), [ChainSecurity](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), [Liquity](https://x.com/LiquityProtocol/status/2123053380893573433), [AMLBot](https://x.com/AMLBotHQ/status/2123110652663501043), [Sprunky](https://x.com/sprunky_eth/status/2123117708505911799), [GoPlus Security](https://x.com/GoPlusSecurity/status/2123390940874264719), [Dedaub](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/)_

**The vault was almost empty by the time the first public alarm appeared.**

  
[At 12:14:11 UTC](https://bitquery.io/investigations/k3-capital-sbold-hack), a wallet deployed the exploit code on-chain. Call it the deployer. [Its first attack contract was never used](https://x.com/k3_capital/status/2123395654214967426); [Bitquery’s timeline shows it later redeployed the code and began draining the vault](https://bitquery.io/investigations/k3-capital-sbold-hack).

The first drain came from somewhere else. [At 12:25:23 UTC](https://x.com/k3_capital/status/2123395654214967426), a second wallet began draining the vault, four transactions in that block and four more in the next, [by Bitquery’s count](https://bitquery.io/investigations/k3-capital-sbold-hack). Bitquery identifies this wallet as the first copier.

[The deployer's first drain followed 24 seconds later, at 12:25:47](https://x.com/k3_capital/status/2123395654214967426), using the redeployed attack contract. [Bitquery reads](https://bitquery.io/investigations/k3-capital-sbold-hack) the earlier wallet's code as a copy of the deployer's, though it cannot show how the copier got it.  
  
_[A generalized MEV bot joined at 12:26:47](https://x.com/k3_capital/status/2123395654214967426), a minute after the deployer's first drain, and by 12:32:47 the vault had lost 99.9% of its assets._

**[K3's postmortem credits Hypernative with flagging](https://x.com/k3_capital/status/2123395654214967426) the suspicious transactions first.**

By 12:33:35 UTC, about 2,000 BOLD remained in the vault, [according to Bitquery’s balance trace](https://bitquery.io/investigations/k3-capital-sbold-hack).  
  

[Blockaid’s early account described a different mechanism](https://x.com/blockaid_/status/2123036162847613184): Flash-loaned wstETH, a Liquity V2 trove self-liquidated into the Stability Pools, cheap sBOLD minted, and other depositors’ BOLD redeemed.

[ExVul went further and named a root cause](https://x.com/exvulsec/status/2123050344897011804), totalAssets() ignoring Stability Pool collateral below a 7,500 BOLD threshold, a drain path it said matched ChainSecurity's earlier audit. [That finding, CS-SBOLD-008, was marked corrected](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf).

_[ExVul’s list of loot wallets](https://x.com/exvulsec/status/2123050344897011804) included a builder-payment address that [Bitquery later identified as the first copier’s route for paying block builders](https://bitquery.io/investigations/k3-capital-sbold-hack)._  
  
**[At 13:05:11, the vault's owner flipped the pause](https://x.com/k3_capital/status/2123395654214967426).**  
  
**[Three minutes later, K3 posted its first public statement](https://x.com/k3_capital/status/2123040539578970305):** "We are investigating malicious activity involving sBOLD. Contracts have been paused."

No loss figure, no explanation, [no guidance for depositors in that post](https://x.com/k3_capital/status/2123040539578970305).

A [war room with SEAL 911 opened at 13:24](https://x.com/k3_capital/status/2123395654214967426).

_**[At 13:59, Liquity drew a line around itself](https://x.com/LiquityProtocol/status/2123053380893573433):** sBOLD was built and run by K3, users should not deposit until further notice, and Liquity V2 was not affected._

**The afternoon belonged to the tracers.**

[AMLBot said its tracing found about 291 ETH, roughly $520,000](https://x.com/AMLBotHQ/status/2123110652663501043), converted to about 8.07 BTC via THORChain and Maya across eight addresses. [Bitquery later attributed about 291 ETH to the deployer and a wallet it funded](https://bitquery.io/investigations/k3-capital-sbold-hack).

[Bitquery’s investigation counted 97 drain transactions across 37 blocks](https://bitquery.io/investigations/k3-capital-sbold-hack). It found no trove liquidations in any of Liquity’s three markets during the drain, contradicting [Blockaid’s early account that the attackers had self-liquidated a trove](https://x.com/blockaid_/status/2123036162847613184).

But Bitquery’s mechanism explanation still described the donated WETH as initially uncounted in share pricing, then sold for BOLD.

**[K3’s later postmortem described a different mechanism](https://x.com/k3_capital/status/2123395654214967426):** The donation already counted toward share value, the fake swap delivered BOLD without spending the WETH, and a second swap recovered the WETH using the leftover approval. K3 counted 99 transactions by ten attacker operators.

_**[Sprunky described three missing safeguards in SwapLogic._execute()](https://x.com/sprunky_eth/status/2123117708505911799):** The collateral approval was not cleared after the swap, the supplied calldata was not checked for the intended token or amount, and only the BOLD balance change was measured, not whether the source collateral had been spent._

**[GoPlus Security's thread the next day walked one of the deployer's transactions from flash loan to payout](https://x.com/GoPlusSecurity/status/2123390940874264719), fake ERC-20 included, [then listed the transfers into THORChain and Maya](https://x.com/GoPlusSecurity/status/2123390969299251243).**

[K3’s postmortem](https://x.com/k3_capital/status/2123395654214967426), published November 19 with technical analysis carried out by ChainSecurity on K3’s behalf, corrected the early liquidation account.  
  
[No liquidation event was emitted on any of Liquity’s three branches during the attack](https://x.com/k3_capital/status/2123395654214967426), and neither Liquity V2 nor 1inch was exploited; the exploit was confined to the sBOLD vault.  
  
[The postmortem explicitly acknowledged that early public communication had described the incident](https://x.com/k3_capital/status/2123395654214967426) as involving Liquity liquidations.

**The liquidation theory was wrong; [the exploitable flaw was in the vault’s own swap path](https://x.com/k3_capital/status/2123395654214967426).**

_How could swap() accept the BOLD, and still let attackers take the collateral back?_

### A Receipt Without a Sale  
  
_sBOLD is an [ERC-4626 vault built by K3 on top of Liquity V2](https://x.com/k3_capital/status/2123395654214967426)._  
  
**Depositors hand over BOLD, receive shares, and [the vault spreads that BOLD across Liquity's WETH, wstETH and rETH Stability Pools at 30%, 60% and 10%](https://x.com/k3_capital/status/2123395654214967426), respectively, at the time of the attack.**  
  
[Share price is total assets divided by shares outstanding](https://x.com/k3_capital/status/2123395654214967426). Total assets include BOLD in the three Stability Pools, BOLD in the vault, the value of unclaimed collateral in the pools, and the value of collateral held directly by the vault.

[A plain transfer of collateral to the vault counts toward total assets and lifts the share price](https://x.com/k3_capital/status/2123395654214967426). No vault function has to be called.

Liquidations leave the vault holding collateral that earns no yield, so K3 made converting it a public job. [Anyone could call swap() with a 1inch order](https://x.com/k3_capital/status/2123395654214967426), and the vault would approve the 1inch router, pass it the caller-supplied order, and check that enough BOLD came back.

_Enough meant the [oracle value of the collateral, minus 0.5%](https://x.com/k3_capital/status/2123395654214967426)._

**The function was built for liquidation leftovers. [The attackers brought their own](https://x.com/k3_capital/status/2123395654214967426).**

[A built-in guardrail blocked deposits and withdrawals](https://x.com/k3_capital/status/2123395654214967426), including redemptions, whenever the vault held more than 7,500 BOLD worth of collateral.

**[K3's postmortem reproduces the internal function](https://x.com/k3_capital/status/2123395654214967426) at the heart of the exploit:** 
uint256 balance0 = dst.balanceOf(address(this));
IERC20(_src).approve(_adapter, _inAmount);
(bool success, bytes memory data) = _adapter.call(_swapData);
if (!success) revert ISBold.ExecutionFailed(data);
uint256 balance1 = dst.balanceOf(address(this));
uint256 amountOut = balance1 - balance0;
if (amountOut < _minOut) revert ISBold.InsufficientAmount(amountOut);
return amountOut;

**[The function checks the BOLD received](https://x.com/k3_capital/status/2123395654214967426), not whether the approved collateral left the vault. It also leaves the router’s unused allowance in place.**

_[Per K3's postmortem](https://x.com/k3_capital/status/2123395654214967426), the swap adapter was the 1inch Aggregation Router v6, and the swap data passed to it came straight from whoever called swap()._  
  
**[GoPlus found the adapter configured on-chain at](https://x.com/GoPlusSecurity/status/2123390940874264719):** [0x111111125421cA6dc452d289314280a0f8842A65](https://etherscan.io/address/0x111111125421cA6dc452d289314280a0f8842A65)

[The attackers used the router's generic swap(executor, desc, data)](https://x.com/k3_capital/status/2123395654214967426), where every parameter is chosen by the caller. The order's description named the token to sell. For the executor, the attackers plugged in their own contract and ran their own logic in the middle of the vault's swap(). Nothing in the vault checked that token against the collateral it had just approved.

Each attack transaction began by borrowing what it needed. [The attacker flash-borrowed wstETH from Morpho and a few WETH from Balancer](https://x.com/k3_capital/status/2123395654214967426), then opened a Liquity trove and borrowed BOLD worth several times the vault’s total assets.

_[The first attack transaction in K3's postmortem flash-borrowed 10,000 wstETH and 5 WETH, then borrowed 9,010,000 BOLD from its trove](https://x.com/k3_capital/status/2123395654214967426) for a 4,262.50 BOLD upfront fee._

**Then came the round.**

Deposit 9,000,000 BOLD and [own 72.4% of all sBOLD shares](https://x.com/k3_capital/status/2123395654214967426).

[Send 4 WETH to the vault as a plain transfer](https://x.com/k3_capital/status/2123395654214967426). No liquidation required, the collateral is simply there.

[Call swap() for those 4 WETH with a crafted order](https://x.com/k3_capital/status/2123395654214967426) that names a fake token as input instead.

_[GoPlus identified a fake ERC-20 used as the swap’s source token](https://x.com/GoPlusSecurity/status/2123390957336883532), whose transferFrom always returned true._

**Token Contract:**  
[0x745940908a0209db70fe8bea47d9ca2786302b26](https://etherscan.io/address/0x745940908a0209Db70fE8bea47d9Ca2786302B26)

[The attacker’s executor delivers 7,159.16 BOLD to the vault](https://x.com/k3_capital/status/2123395654214967426), enough to satisfy the minimum. The WETH stays put, the approval remains unused after this call, and the BOLD lands as a second donation.  
  

Redeem all the attacker’s shares. [The vault pays out 9,010,367.62 BOLD](https://x.com/k3_capital/status/2123395654214967426).  
  

Now send a dust amount of wstETH and call swap() again. This order has the router [pull the vault’s 4 WETH under the leftover approval](https://x.com/k3_capital/status/2123395654214967426) and deliver it to the attacker. The attacker supplies slightly more than the negligible BOLD minimum, so the vault accepts the swap.

_[Because the router pulls tokens from its caller - here, the vault - the stale allowance could only be spent through another call from the vault itself](https://x.com/k3_capital/status/2123395654214967426). That is why the attackers needed a second vault swap() call._

**Profit for the round, [per K3's postmortem](https://x.com/k3_capital/status/2123395654214967426):** 3,208.46 BOLD.  
  
That first transaction ran eight rounds and cleared [25,742.80 BOLD in total, or 21,480.30 BOLD after the trove fee](https://x.com/k3_capital/status/2123395654214967426).

**[K3’s postmortem reduces the economics to one line](https://x.com/k3_capital/status/2123395654214967426):** Profit per round is roughly (two times the attacker’s share of the vault, minus one) times the value of the donated WETH.  
  

With the two donations roughly equal in value, the round loses money below 50% ownership and pays above it, before transaction-level costs. The donated WETH is recovered in full.

_The two failures worked together. [The unchecked swap let the attacker add BOLD without surrendering the WETH](https://x.com/k3_capital/status/2123395654214967426). The leftover approval let the attacker recover that WETH after redeeming the inflated shares._

**Two limits explain why [the drain took 99 transactions instead of one](https://x.com/k3_capital/status/2123395654214967426).**

The donated WETH stayed in the vault through redemption, [and the vault refused redemptions while it held more than 7,500 BOLD worth of collateral](https://x.com/k3_capital/status/2123395654214967426). That capped extraction at about 7,460 BOLD per round. The attackers initially extracted about 3,200 BOLD a round and passed 7,000 once they held most of the shares.

[Gas capped how many rounds fit into each transaction](https://x.com/k3_capital/status/2123395654214967426). A round cost about 1.3 million gas. The attackers ran eight rounds per transaction, using roughly 10.5 million gas against a per-transaction limit of about 16.8 million.  
  
**The collateral limit constrained the drain, but it did not prevent the underlying trick. In the vault’s swap execution, [the contract approved the adapter to spend collateral and checked that enough BOLD arrived](https://x.com/k3_capital/status/2123395654214967426). It did not verify that the adapter actually took the collateral, and it did not clear the allowance afterward.**

_[The swap data supplied by the caller passed unchanged to the 1inch router](https://x.com/k3_capital/status/2123395654214967426). Nothing tied the token being sold in that order to the collateral the vault had just approved. In the fake swap, the token sold was an attacker-owned dummy token, while the attacker’s executor delivered the vault’s minimum of BOLD. In the second swap, the router used the leftover WETH approval to send the donated collateral back to the attacker._

During the main drain, [each attacker’s Liquity trove was opened and closed within the same transaction and served only as a source of BOLD](https://x.com/k3_capital/status/2123395654214967426). The 1inch router executed the orders it was given. Neither Liquity V2 nor 1inch was exploited.

The vault checked what came in. [It did not check that the approved collateral went out](https://x.com/k3_capital/status/2123395654214967426).

Once the first attack transaction was on-chain, [anyone could copy it](https://x.com/k3_capital/status/2123395654214967426).  
  
**Attackers competed for the remaining assets by paying to be included first. The drain became a race.**

_So who else picked it up?_

### Paid to Cut the Line

  
_[K3 counted ten operators and 99 drain transactions](https://x.com/k3_capital/status/2123395654214967426), including four additional attackers active from block 26442018._

**[Bitquery’s published trace covers 97 transactions from what it calls six wallets](https://bitquery.io/investigations/k3-capital-sbold-hack), counting the generalized MEV bot’s 13 sender addresses as one.**

The two sources report different counts and coverage.

[Bitquery priced ETH at $1,801 and charts the value pulled out of the vault, by group](https://bitquery.io/investigations/k3-capital-sbold-hack), with builder payments still inside each group's figure.  
  
**[Its breakdown is](https://bitquery.io/investigations/k3-capital-sbold-hack):** The generalized MEV bot's 13 sender addresses ran 57 drain transactions and pulled about $1.91 million from the vault, 56% of Bitquery's measured total.

_The deployer ran [13 drain transactions attributed about $308,000 by Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack)._  
  
**Wallet Address:**  
[0xdc0e2fdeb89d2f363f2ea1b50e923d464c414daa](https://etherscan.io/address/0xdc0e2fdeb89d2f363f2ea1b50e923d464c414daa)

  
A second wallet, which the deployer funded with 1 ETH, ran [five more drain transactions attributed about $216,000 by Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack).[bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack)

**Wallet Address:**  
[0x8fb89e5ff6d2f8d204e236f552ac40df8a79caf7](https://etherscan.io/address/0x8fb89E5fF6d2f8d204e236F552ac40DF8A79cAF7)

A separate unlabelled operator ran [eight drain transactions also attributed about $216,000 by Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack), using [eight single-use contracts listed by K3](https://x.com/k3_capital/status/2123395654214967426).  
  
**Wallet Address:**  
[0xbabec2fc9a4993ab534d9d8d8fbb79f68e854ddb](https://etherscan.io/address/0xbabec2fc9a4993aB534D9D8d8fbb79F68E854dDb)

The first copier ran [eight drain transactions attributed about $176,000 by Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack).  
  
**First wallet to drain the vault (12:25:23 UTC; Bitquery calls it the first copier):**  
[0x23245f620d1e910ad76e6b6de4f8284a53c9ad2d](https://etherscan.io/address/0x23245F620d1e910ad76e6B6De4f8284A53C9Ad2d)

Another unlabelled operator ran [six drain transactions attributed about $174,000 by Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack).  
  
**Wallet Address:**  
[0xf601d7646c2db4940f0b1909b4835ed7279c5aed](https://etherscan.io/address/0xf601D7646C2DB4940F0B1909b4835eD7279C5AEd)

_[ExVul’s early alert also listed the deployer, first copier and both unlabelled operators as “loot wallets](https://x.com/exvulsec/status/2123050344897011804),” alongside an address [Bitquery identifies as the first copier’s builder-payment address](https://bitquery.io/investigations/k3-capital-sbold-hack), rather than a separate drain operator._

**First copier’s builder-payment address ([listed by ExVul as a “loot wallet”](https://x.com/exvulsec/status/2123050344897011804)):**  
[0x0fad97109a349e2c1b9ed82b25597eb6831d236f](https://etherscan.io/address/0x0fad97109a349e2c1b9ed82b25597eb6831d236f)

About [$428,000 sits in a bucket Bitquery's chart labels "Not traced: fees and costs,"](https://bitquery.io/investigations/k3-capital-sbold-hack) which it says include Liquity's borrowing and redemption fees, swap costs and gas.

Gross is not what anyone kept.

**Once the first transaction landed, attackers competed for inclusion by paying block builders. [K3's postmortem puts the bill at about 986 ETH, roughly 1.77 million BOLD](https://x.com/k3_capital/status/2123395654214967426).**

_**[Bitquery splits that intake](https://bitquery.io/investigations/k3-capital-sbold-hack):** About 930 ETH from the bot, about 56 ETH from the first copier, which paid through a separate address. The bot's single largest bribe was 44 ETH in one block._

The bot that took the most paid most of it to block builders. Bitquery’s allocation chart credits its payout wallet with [about $231,000, or 7% of the loss](https://bitquery.io/investigations/k3-capital-sbold-hack), consistent with the 128 ETH its flow diagram attributes to that wallet.

Separately, the deployer and the wallet it funded took [about $520,000 between them](https://bitquery.io/investigations/k3-capital-sbold-hack).

[Builders had received about $1.78 million, 52% of the loss](https://bitquery.io/investigations/k3-capital-sbold-hack). Add the payout wallet's share and you reach Bitquery's 59%.

_[K3 separately traced 986.55 ETH received by 21 validator fee recipients across 32 blocks](https://x.com/k3_capital/status/2123395654214967426). Its table associates the blocks with several builder labels, including Titan, BuilderNet, ultrasound and Quasar._  
  
**K3’s fee-recipient table in the postmortem’s “Where the funds went” section is based on [call traces from blocks 26441929 to 26441969 and block 26442010](https://x.com/k3_capital/status/2123395654214967426). In other blocks with vault activity through block 26442271, builders received less than 3.6 ETH in total, including ordinary fees.**

**[The largest single recipient was Lido's execution-layer rewards vault](https://x.com/k3_capital/status/2123395654214967426):** 256.31 ETH across nine blocks.

**[The money moved through Ethereum's standard block auction, MEV-Boost](https://x.com/k3_capital/status/2123395654214967426):** Attackers paid builders, and builders passed it on to validators.  
  
Bitquery says it has [no sign the builders knew what the bot was doing](https://bitquery.io/investigations/k3-capital-sbold-hack).  
  
_K3 lists builders and validators [because exploit funds reached them, not because they took part](https://x.com/k3_capital/status/2123395654214967426)._

**The deployer's own cut took a different road.**

[GoPlus counted 13 calls to run()](https://x.com/GoPlusSecurity/status/2123390966346445003) from the deployer. It says [each transaction flash-borrowed funds, opened a trove, repeated the extraction, repaid the debt and converted the proceeds](https://x.com/GoPlusSecurity/status/2123390948038287537).  
  
[In GoPlus's run(8) example](https://x.com/GoPlusSecurity/status/2123390966346445003), the leftover BOLD was redeemed through Liquity for WETH, wstETH and rETH, [and the transaction paid out about 12.26 ETH and 0.43 rETH before gas](https://x.com/GoPlusSecurity/status/2123390966346445003).

[Bitquery traced 162 ETH](https://bitquery.io/investigations/k3-capital-sbold-hack) from the deployer's side into three THORChain vaults with no memo, which leaves it unable to say where those deposits were meant to land, and a net 129 ETH through Maya with memos requesting Bitcoin.

_[AMLBot separately reported about 8.07 BTC](https://x.com/AMLBotHQ/status/2123110652663501043) across eight addresses._

**[By Bitquery's cutoff at 16:14 UTC](https://bitquery.io/investigations/k3-capital-sbold-hack), the deployer and its funded wallet held about 0.01 ETH between them.**

[Several other operators and related wallets still held ETH](https://bitquery.io/investigations/k3-capital-sbold-hack) at that cutoff.

[The copycat bot's payout wallet held 149.9 ETH at the 16:14 UTC cutoff on November 18](https://bitquery.io/investigations/k3-capital-sbold-hack). Bitquery's flow diagram separately attributes 128 ETH from the drain to that wallet and does not reconcile the two figures

**[One early operator emptied its drain contracts within two hours and sent 100 ETH to a previously unused wallet, which still held it at the cutoff](https://bitquery.io/investigations/k3-capital-sbold-hack). That operator's own wallet held 19.8 ETH.**  
  
Another [early operator and its bot contract together held 94.7 ETH and 3.61 rETH](https://bitquery.io/investigations/k3-capital-sbold-hack).

[The first copier sent most of what it kept, 36.8 ETH, to a single wallet that had not moved it.](https://bitquery.io/investigations/k3-capital-sbold-hack) That wallet held 39.4 ETH at the cutoff. The copier's own wallet held 2.78 ETH and 3.22 rETH.

**The addresses, contracts and transactions, as published by [K3](https://x.com/k3_capital/status/2123395654214967426), [Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack), [GoPlus Security](https://x.com/GoPlusSecurity/status/2123390940874264719), [AMLBot](https://x.com/AMLBotHQ/status/2123110652663501043), [ExVul](https://x.com/exvulsec/status/2123050344897011804) and [sprunky_eth](https://x.com/sprunky_eth/status/2123118082336157955).**

_Victim and infrastructure are as follows…_

**K3 Capital sBOLD vault (exploited):**  
[0x50Bd66D59911F5e086Ec87aE43C811e0D059DD11](https://etherscan.io/address/0x50Bd66D59911F5e086Ec87aE43C811e0D059DD11)

**Swap adapter, 1inch Aggregation Router v6:**  
[0x111111125421cA6dc452d289314280a0f8842A65](https://etherscan.io/address/0x111111125421cA6dc452d289314280a0f8842A65)

**Liquity V2 wstETH Stability Pool:**  
[0x9502b7c397e9aa22fe9db7ef7daf21cd2aebe56b](https://etherscan.io/address/0x9502b7c397E9aa22FE9dB7EF7DAF21cD2AEBe56B)

**Liquity V2 rETH Stability Pool:**  
[0xd442e41019b7f5c4dd78f50dc03726c446148695](https://etherscan.io/address/0xd442E41019B7F5C4dD78F50dc03726C446148695)

**Liquity V2 WETH Stability Pool:**  
[0x5721cbbd64fc7ae3ef44a0a3f9a790a9264cf9bf](https://etherscan.io/address/0x5721cbbd64fc7Ae3Ef44A0A3F9a790A9264Cf9BF)

_Deployer cluster is as follows…_

**Deployer wallet (First to deploy the exploit code):**  
[0xdc0e2fdeb89d2f363f2ea1b50e923d464c414daa](https://etherscan.io/address/0xDC0e2FDEb89D2F363F2EA1B50E923d464C414dAA)

**Deployer’s first exploit contract (deployed but never used):**  
[0xAEaFfD6431B4461b4e17cBc700713C61EDf520f6](https://etherscan.io/address/0xAEaFfD6431B4461b4e17cBc700713C61EDf520f6)

**Deployer’s drain contract (run() target):**  
[0x19ad153b83f9a1cbcac2182dcef14d0e825a9634](https://etherscan.io/address/0x19ad153b83f9a1cbcac2182dcef14d0e825a9634)

**Helper contract / fake ERC-20 ([identified by GoPlus Security](https://x.com/GoPlusSecurity/status/2123390957336883532)):**  
[0x745940908a0209db70fe8bea47d9ca2786302b26](https://etherscan.io/address/0x745940908a0209db70fe8bea47d9ca2786302b26)

**Deployer-funded wallet (carried out five drain transactions):**  
[0x8fb89e5ff6d2f8d204e236f552ac40df8a79caf7](https://etherscan.io/address/0x8fb89e5ff6d2f8d204e236f552ac40df8a79caf7)

**Deployer-funded wallet’s drain contract:**  
[0x2582c03e74454e24334bb728c2af1148a3d005eb](https://etherscan.io/address/0x2582c03e74454e24334bb728c2af1148a3d005eb)

_Copiers and other operators are as follows…_

**First copier wallet (first drain, 12:25:23 UTC):**  
[0x23245f620d1e910ad76e6b6de4f8284a53c9ad2d](https://etherscan.io/address/0x23245f620d1e910ad76e6b6de4f8284a53c9ad2d)

**First copier contract 1:**  
[0x2e3a51a05d66ec581fb47187a1abc8e3b1e2cfb4](https://etherscan.io/address/0x2e3a51a05d66ec581fb47187a1abc8e3b1e2cfb4)

**First copier contract 2:**  
[0x12e485777d118339ff2b402daf43d9d7e0bc8c0e](https://etherscan.io/address/0x12e485777d118339ff2b402daf43d9d7e0bc8c0e)

**First copier's builder-payment address [(listed by ExVul as a "loot wallet"](https://x.com/exvulsec/status/2123050216060563613)):**  
[0x0fad97109a349e2c1b9ed82b25597eb6831d236f](https://etherscan.io/address/0x0fad97109a349e2c1b9ed82b25597eb6831d236f)

**Operator using eight single-use contracts:**  
[0xbabec2fc9a4993ab534d9d8d8fbb79f68e854ddb](https://etherscan.io/address/0xbabec2fc9a4993ab534d9d8d8fbb79f68e854ddb)

**Operator 0xf601 wallet:**  
[0xf601d7646c2db4940f0b1909b4835ed7279c5aed](https://etherscan.io/address/0xf601d7646c2db4940f0b1909b4835ed7279c5aed)

**Operator 0xf601 contract 1 (bot contract):**  
[0x9cb7a294cd1b0df5a1d335e713aa0c7f8f8dd5f1](https://etherscan.io/address/0x9cb7a294cd1b0df5a1d335e713aa0c7f8f8dd5f1)

**Operator 0xf601 contract 2:**  
[0x45a757fcE6Dfd1fF91461eD09CBAb3f468e9C058](https://etherscan.io/address/0x45a757fcE6Dfd1fF91461eD09CBAb3f468e9C058)

**Operator 0xf601 contract 3 (deployed and used for one drain in block 26441952; proceeds later swept to the wallet):**  
[0x5BC4fb7D4Aee482B5CF6a85c4EFa63eccf90F603](https://etherscan.io/address/0x5BC4fb7D4Aee482B5CF6a85c4EFa63eccf90F603)

**Generalized MEV bot contract (13 sender addresses):**  
[0x0000000000be226afde21672a5e4adc45692e69d](https://etherscan.io/address/0x0000000000be226afde21672a5e4adc45692e69d)

**MEV bot payout wallet:**  
[0x000000000076403c099f98973a39018fe4ff2343](https://etherscan.io/address/0x000000000076403c099f98973a39018fe4ff2343)

**Fresh wallet [funded by 0xbabe](https://etherscan.io/address/0xbabec2fc9a4993aB534D9D8d8fbb79F68E854dDb):** 
[0x97ae7219924a0ff72b7a55f559f4e6dc687498b8](https://etherscan.io/address/0x97ae7219924a0ff72b7a55f559f4e6dc687498b8)

**Wallet that received 36.8 ETH from the first copier:**  
[0x426e43276586f14881b88552e5a33bd4dc3f7482](https://etherscan.io/address/0x426e43276586f14881b88552e5a33bd4dc3f7482)

_Attack transactions are as follows…_

**[Example run(8) transaction on the deployer's drain contract (per GoPlus)](https://x.com/GoPlusSecurity/status/2123390948038287537):** [0xa61572b54e50694bd72ae0f9bef5746dc4c74e66569c173a1a29a85176c92c5c](https://etherscan.io/tx/0xa61572b54e50694bd72ae0f9bef5746dc4c74e66569c173a1a29a85176c92c5c)

**[Reference drain transaction traced by sprunky_eth](https://x.com/sprunky_eth/status/2123118082336157955) (block 26441931, 2,569 trace frames, 12.089339 ETH realized):**  
[0x915c73684bd3f15e94570fcbe20347947b7a38d994dbffd4c275d6609fee02cb](https://etherscan.io/tx/0x915c73684bd3f15e94570fcbe20347947b7a38d994dbffd4c275d6609fee02cb)

**Example attack transaction [listed by GoPlus Security](https://x.com/GoPlusSecurity/status/2123390969299251243):**  
[0xf1eb51b3dbe8fe6447874d6c4b5ea7f9a9aa1ce490313999847d15e9a87d69da](https://etherscan.io/tx/0xf1eb51b3dbe8fe6447874d6c4b5ea7f9a9aa1ce490313999847d15e9a87d69da)

**[Attack transaction listed by ExVul](https://x.com/exvulsec/status/2123050344897011804), alongside the first copier's wallet and contract:**  
[0xaa3c7f00c5e449abb4d871b3fdad91e44d6a61c7d83c36eff23faf783d4e84cf](https://etherscan.io/tx/0xaa3c7f00c5e449abb4d871b3fdad91e44d6a61c7d83c36eff23faf783d4e84cf)

_Cross-chain transfers and reported Bitcoin destinations are as follows…_

**THORChain vault - [Labeled on Arkham](https://arkm.com/explorer/address/0x6b190A34Ca599a28402Dd64374679Ced13810a3E) ([Bitquery lists it as receiving 50 ETH](https://bitquery.io/investigations/k3-capital-sbold-hack)):**  
[0x6b190a34ca599a28402dd64374679ced13810a3e](https://etherscan.io/address/0x6b190a34ca599a28402dd64374679ced13810a3e)

**THORChain vault - [Labeled on Arkham](https://arkm.com/explorer/address/0x489dB109a54f37Ffe5464b86c0668ce84dd9cB02) ([Bitquery lists it as receiving 1 ETH](https://bitquery.io/investigations/k3-capital-sbold-hack)):**  
[0x489db109a54f37ffe5464b86c0668ce84dd9cb02](https://etherscan.io/address/0x489db109a54f37ffe5464b86c0668ce84dd9cb02)

**THORChain vault - [Labeled on Arkham](https://arkm.com/explorer/address/0x7D715394d03c70675bc9309ca2D877479E6AE156) ([Bitquery lists it as receiving 111 ETH](https://bitquery.io/investigations/k3-capital-sbold-hack)):**  
[0x7d715394d03c70675bc9309ca2d877479e6ae156](https://etherscan.io/address/0x7d715394d03c70675bc9309ca2d877479e6ae156)

**THORChain transfer 1 - [labeled as THORChain Vault on Arkham](https://arkm.com/explorer/address/0x489dB109a54f37Ffe5464b86c0668ce84dd9cB02) ([per GoPlus](https://x.com/GoPlusSecurity/status/2123390969299251243)):**  
[0xd9c18ff1d397816463d3d9b1ddb2fb6d0f6956aa81fb0ca81df2c38e721ba1cc](https://etherscan.io/tx/0xd9c18ff1d397816463d3d9b1ddb2fb6d0f6956aa81fb0ca81df2c38e721ba1cc)

**THORChain transfer 2- [labeled as THORChain Vault on Arkham](https://arkm.com/explorer/address/0x6b190A34Ca599a28402Dd64374679Ced13810a3E) ([per GoPlus](https://x.com/GoPlusSecurity/status/2123390969299251243)):**  
[0x0d097068c44bc79d771fc5c5044267ef678c07ba5a78371fb0c892b8901523b4](https://etherscan.io/tx/0x0d097068c44bc79d771fc5c5044267ef678c07ba5a78371fb0c892b8901523b4)

**THORChain transfer 3 - [labeled as THORChain Vault on Arkham](https://arkm.com/explorer/address/0x7D715394d03c70675bc9309ca2D877479E6AE156) ([per GoPlus](https://x.com/GoPlusSecurity/status/2123390969299251243)):**  
[0x49dfb325fc37a19918b97370c8303be8e2b399cc4b0db1b19bb12a4d5baaec33](https://etherscan.io/tx/0x49dfb325fc37a19918b97370c8303be8e2b399cc4b0db1b19bb12a4d5baaec33)

**Maya Protocol router ([listed by Bitquery](https://bitquery.io/investigations/k3-capital-sbold-hack)):**  
[0xe3985e6b61b814f7cdb188766562ba71b446b46d](https://etherscan.io/address/0xe3985e6b61b814f7cdb188766562ba71b446b46d)

**Maya depositWithExpiry transaction 1 (per [GoPlus](https://x.com/GoPlusSecurity/status/2123390969299251243)):**  
[0x88ca7d505097eb6ca91866b236379221d7f962755a5ef4dd2e31a0f275159bd2](https://etherscan.io/tx/0x88ca7d505097eb6ca91866b236379221d7f962755a5ef4dd2e31a0f275159bd2)

**Maya depositWithExpiry transaction 2 ([per GoPlus](https://x.com/GoPlusSecurity/status/2123390969299251243)):**  
[0xa5d78fb9d4d546fa3134e2370625ac5474242ade37091b864797d8f5a782ec93](https://etherscan.io/tx/0xa5d78fb9d4d546fa3134e2370625ac5474242ade37091b864797d8f5a782ec93)

**Maya depositWithExpiry transaction 3 ([per GoPlus](https://x.com/GoPlusSecurity/status/2123390969299251243)):**  
[0x9811d6a48ba199dcd4ef7173eb96637223f1e02ccc7cfd7449ead62c0b26b7ba](https://etherscan.io/tx/0x9811d6a48ba199dcd4ef7173eb96637223f1e02ccc7cfd7449ead62c0b26b7ba)

**Bitcoin destination (3.09 BTC, [per AMLBot](https://x.com/AMLBotHQ/status/2123110652663501043)):**  
[bc1qntp48nje379ycuxle28t467ggpuhpv2tmuchp4](https://mempool.space/address/bc1qntp48nje379ycuxle28t467ggpuhpv2tmuchp4)

**Bitcoin destination (2.63 BTC, [per AMLBot](https://x.com/AMLBotHQ/status/2123110652663501043)):**  
[bc1qvfk09vtrfhkwl0hs3a05yggvunnjzh68zt2qdf](https://mempool.space/address/bc1qvfk09vtrfhkwl0hs3a05yggvunnjzh68zt2qdf)

**Bitcoin destination (Roughly 1.40 BTC, [per AMLBot](https://x.com/AMLBotHQ/status/2123110652663501043)):**  
[bc1qchmv38rgxg62vzvhd0r896927f0nu48auan07y](https://mempool.space/address/bc1qchmv38rgxg62vzvhd0r896927f0nu48auan07y)

_Validator fee recipients are as follows ([K3 postmortem](https://x.com/k3_capital/status/2123395654214967426); ETH received, blocks, builder)..._

**Lido execution-layer rewards vault (256.31 ETH, 9 blocks, Titan; [per K3](https://x.com/k3_capital/status/2123395654214967426)):**  
[0x388c818ca8b9251b393131c08a736a67ccb19297](https://etherscan.io/address/0x388c818ca8b9251b393131c08a736a67ccb19297)

**Fee recipient (121.07 ETH, 3 blocks, BuilderNet, Titan, ultrasound; [per K3](https://x.com/k3_capital/status/2123395654214967426)):**  
[0x4675c7e5baafbffbca748158becba61ef3b0a263](https://etherscan.io/address/0x4675c7e5baafbffbca748158becba61ef3b0a263)

**Fee recipient contract (45.02 ETH, 2 blocks, Quasar, Titan; [per K3](https://x.com/k3_capital/status/2123395654214967426)):**  
[0x73f7b1184b5cd361cc0f7654998953e2a251dd58](https://etherscan.io/address/0x73f7b1184b5cd361cc0f7654998953e2a251dd58)

**[18 other fee recipients, one block each](https://x.com/k3_capital/status/2123395654214967426):** 564.15 ETH

**[Total](https://x.com/k3_capital/status/2123395654214967426):** 986.55 ETH across 32 blocks.

[By 15:30 UTC, two of the five Bitcoin addresses Bitquery found had received 3.10 BTC between them.](https://bitquery.io/investigations/k3-capital-sbold-hack) The other three had received nothing when it checked.

**The path is visible as far as the exits. What the recipients knew is not.**

_When more than half the loss went to block builders, and nearly all of it moved on to validators, what does K3 actually have to ask for?_  
  
### Two Audits, One Function

_K3's answer arrived on [November 19 as a postmortem and a recovery plan](https://x.com/k3_capital/status/2123395654214967426), with the technical analysis credited to ChainSecurity._

**[K3's partial recovery effort](https://x.com/k3_capital/status/2123395654214967426), is focused on funds received by block builders and validators.**  
  
[A war room with SEAL 911 opened at 13:24 UTC on the day of the attack](https://x.com/k3_capital/status/2123395654214967426), and K3 credits [c0ffeebabe and pcavers](https://x.com/k3_capital/status/2123395654214967426)a[ccio](https://x.com/k3_capital/status/2123395654214967426) with helping identify the fee recipients.

[It says it has identified 9 counterparties holding 894.50 ETH originating from the exploit, plus 131,316 yBOLD](https://x.com/k3_capital/status/2123395654214967426), together worth roughly 1.7 million BOLD at attack-time prices.

K3 says some of them have committed to the recovery effort, [including Bitcoin Suisse and Yearn](https://x.com/k3_capital/status/2123395654214967426).  
  
_Returned funds go to one address, [which K3 calls the only one it has designated](https://x.com/k3_capital/status/2123395654214967426)._

**K3 recovery address:**  
[0x2f02BCd2163176B29C7B070B43A1660A5341C795](https://etherscan.io/address/0x2f02BCd2163176B29C7B070B43A1660A5341C795)

[K3 is offering a 15% bounty to entities that take part in the recovery process](https://x.com/k3_capital/status/2123395654214967426), calculated on the funds each returns.  
  
Under the plan, [K3 would collect in ETH, convert the pot to BOLD, and redeem affected clients case by case through a dedicated channel](https://x.com/k3_capital/status/2123395654214967426). K3 says the amount available will depend on how much comes back and what ETH is worth at conversion.

[K3 says it is ready to engage law enforcement](https://x.com/k3_capital/status/2123395654214967426) if needed.

_[K3's postmortem gives two collection windows](https://x.com/k3_capital/status/2123395654214967426), two weeks in its summary and four weeks in its recovery plan, and doesn't say which applies, so anyone deciding whether to return funds should confirm the deadline with K3 directly._  
  
**[K3 describes the loss as confined to the sBOLD vault](https://x.com/k3_capital/status/2123395654214967426), noting that Liquity V2 and 1inch were not exploited, but it also says Pendle users with exposure to sBOLD were affected.**

[Pendle's SY-sBOLD wrapper held 399,993 sBOLD, 12.79% of all shares, before the attack](https://x.com/k3_capital/status/2123395654214967426), and K3 says its users lost value as the share price fell. K3's analysis to date does not quantify those losses.

Then there is the paperwork that came before the exploit.

**[K3's postmortem corrected the first public explanation](https://x.com/k3_capital/status/2123395654214967426):** None of Liquity's three branches emitted a liquidation event between blocks 26441900 and 26443122, and neither Liquity V2 nor 1inch was exploited. The loss arose in K3's own swap path.

_Two firms reviewed that path, in reports both dated May 19, 2025. The published reports discuss related risks, but neither describes the two-swap sequence used in November._

**[Dedaub's report, dated May 19, 2025](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/), reviewed [commit 3630c7f6247b8fc8a709a9cfd036a90028fe0064](https://github.com/K3Capital/sBOLD/commit/3630c7f6247b8fc8a709a9cfd036a90028fe0064) of a repository it describes as "at-the-time private," with two auditors spending four days on the codebase.**  
  
[Its Setting & Caveats section says the report "mainly covers" the contracts of that repository at that commit](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/), and lists the contracts the two auditors worked on, including SwapLogic.sol, [the file containing _execute](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2).

[The report describes the protocol as "aiming to use" 1inch's AggregationRouterV6 as the swap adapter](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2), and reproduces _execute: Approve the input amount to the adapter, call it with the swap data, then revert unless the BOLD balance rose by at least the minimum output.

[Its protocol-level note P2 says the protocol does not explicitly check the swap's calldata](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2). Its prepareSwap excerpt annotates that data as "not checked."  
  
_The note then says the protocol [checks "the side-effects of the swap" by enforcing that the post-swap BOLD balance is "close to the swapped collateral's denomination in BOLD"](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2)._  
  
**[It frames the danger around a Pyth BOLD-USD oracle that "malfunctions and reports a deviation from the typical BOLD price even momentarily,"](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2) in which case "anyone could force a bad swap on behalf of the vault and steal a significant portion of the available collateral."**  
  
In that scenario, it adds, the execution of a bad swap is made easier because [1inch's aggregator "allows arbitrary swap executors to be used."](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2)

[Its centralization note N1](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#n1), titled "Owner is a trusted party," is different.  
  
[Among the powers it lists for the owner is setting "an arbitrary swap adapter, allowing to use the following snippet as a gadget for arbitrary code execution"](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#n1). The snippet shown is SwapLogic::_execute, including its _adapter.call(_swapData) line.  
  
_[P2 describes the adapter as "set only by the owner,"](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2) so this risk ran through the owner, not an outside caller._  
  

**The report lists [P1 and P2](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#protocol-level-considerations) (both "info"), [L1](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#l1) (low, "acknowledged"), [N1](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#n1) and [A1 through A4](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#other--advisory-issues) (all "info"). Under its [critical](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#critical-severity), [high](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#high-severity) and [medium](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#medium-severity) headings it says "No critical severity issues," "No high severity issues" and "No medium severity issues."**  
  
None of the listed items identifies a missing check that the collateral was spent or an uncleared swap approval. The only approval in the report is the approve call in the _execute code, whose comment reads "Approve _inAmount for adapter."

**[One phrase from the report matters for what follows](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2):** The protocol was ["aiming to use"](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2) the 1inch router.  
  
Dedaub's replies, below, speak to what that meant for its review.

_We put five written questions to Dedaub about its review. In a reply on November 22, Dedaub answered "Yes" when asked whether the missing collateral-consumption check and the uncleared approval were present in the revision it reviewed._  
  
**[The report's own reproduction of _execute shows neither a spent-collateral check nor an approval reset](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2). Asked whether the November attack was possible against that revision, Dedaub answered: "Yes, but the attack is based on specific behavior of an external integration, not just on the audited code."**

Dedaub said the 1inch integration "was not in place at the time of the audit, although it was planned." It said it included P2 to anticipate problems with such integrations, but did not warn about the specific attack, which it "did not concretely foresee."  
  
Asked whether it had considered attacks with a correctly functioning oracle, including a swap that delivers enough BOLD without spending the approved collateral, it answered no, adding that the 1inch integration was not considered adversarially end to end.  
  
Asked whether unused router approvals were assessed, or concerns about them communicated to K3, publicly or privately, it answered no. Dedaub said its recommendation of checked swaps "was not enforced on the protocol because its degree of exploitability was deemed bounded." It said that had it discovered any of the key elements of the attack, which it described as hanging approvals that let direct donations be recovered through "faked swaps," it would have pushed for fixes.  
  
**It added that it is "not happy" it did not foresee and warn about the specific vector, and that it is examining what it can learn and improve going forward.**

_**Several questions remain open:** What it meant that the 1inch integration "was not in place at the time of the audit," as Dedaub put it in its reply, [given that the report names the router as its intended adapter](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2) and [excerpts both _execute and the router's swap function](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/#p2); what the "checked swaps" recommendation covered, since [the public report does not use that phrase](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/); who judged the risk bounded, since Dedaub's reply says only that exploitability "was deemed bounded"; and whether K3 accepted, declined or never implemented that recommendation._  
  
[K3's repository history lists a commit dated May 27, 2025](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94), titled "Add fixes from Dedaub audit phase one," eight days after Dedaub's report. Its parent is [3630c7f](https://github.com/K3Capital/sBOLD/commit/3630c7f6247b8fc8a709a9cfd036a90028fe0064), the commit Dedaub reviewed.  
  
**The commit changed [three files](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94), none of them SwapLogic.sol:** [BaseSBold.sol](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94#diff-c800c82e24bb86485dc2956b89139f8b0292208821bb7acd6420358d7d3d2726), [Constants.sol](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94#diff-1ee1a87e514c3317228e7dfe55c5d66db8d718e277219ab2001872eb4e6c06d9) and [a unit-test file](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94#diff-6416fcd9dfac382e307e4cb22a0b752916d6b86519cc428e55dfcaeabc48d9db). It [raised the hard-coded upper bound](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94#diff-1ee1a87e514c3317228e7dfe55c5d66db8d718e277219ab2001872eb4e6c06d9) on the [owner-set maxCollInBold](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf) from 7,500 to 1,000,000 BOLD, [removed the three-Stability-Pool cap](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94#diff-c800c82e24bb86485dc2956b89139f8b0292208821bb7acd6420358d7d3d2726), and changed [fee, reward and slippage limits](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94#diff-1ee1a87e514c3317228e7dfe55c5d66db8d718e277219ab2001872eb4e6c06d9).  
  
**[None of its changed lines adds either of the two checks K3's postmortem says are missing](https://x.com/k3_capital/status/2123395654214967426):** A spent-collateral check or an approval reset. The title doesn't say which Dedaub findings it addressed.

_**In short, [the commit labeled as Dedaub fixes changed configuration limits but left the swap code in SwapLogic.sol and sBold.sol exactly as Dedaub reviewed it](https://github.com/K3Capital/sBOLD/commit/4f52b863cb27ce9f610650d0874521b6d85fce94), which fits what Dedaub told us:** That it did not foresee the attack._  
  
**[ChainSecurity's audit report](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), dated the same day as [Dedaub’s May 19th audit](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/), reviewed three revisions of K3's code, received between December 12, 2024 and February 7, 2025 and ending at [commit e52e34078faa2238846a637cbf6263396e7363e6](https://github.com/K3Capital/sBOLD/tree/e52e34078faa2238846a637cbf6263396e7363e6).**  
  
[Its scope covered K3's own files, including SwapLogic.sol](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf). It excluded Liquity V2, third-party libraries (assumed to behave according to their specifications), and scripts and tests.  
  
[It describes the swap adapter as receiving an allowance for the balance of the collateral and being called with "user provided data,"](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf) with the vault checking for the desired increase in BOLD.

Three of its findings sit near the November attack.

_[CS-SBOLD-001](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), a critical Version 1 finding, warned that the 1inch router "calls a user-provided contract in its swap() function" and that swap routers let a call "execute arbitrary code in the form of a malicious token in the swap path."_  
  
**[It also warned that the balance check in SwapLogic._execute()](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), which checks the difference in BOLD balance before and after the call to swapAdapter, can be tricked by reentering to a function that increases the BOLD balance of the sBOLD contract. The withdraw() and redeem() functions do that, they increase the BOLD amount sitting in the sBOLD contract, because the call SP.withdrawFromSP() with the _doClaim flag set to true will transfer all the yield to sBOLD.**  
  
That is the same [BOLD balance check](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf) the [November attackers passed with a fake swap](https://x.com/k3_capital/status/2123395654214967426), by a different path.

The finding was [corrected with reentrancy guards in Version 2](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), and it concerned reentrancy, not a lingering allowance.  
  
[CS-SBOLD-008 describes new users who "can mint sBOLD at a discount and redeem it at the full value."](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf) The root cause is that collateral below maxCollInBold wasn't counted in total assets, so shares were underpriced until a swap() converted that collateral to BOLD and counted it.  
  
_[Its example assumes a 7.5K maxCollInBold](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), matching the [7,500 BOLD collateral limit K3 says the vault enforced](https://x.com/k3_capital/status/2123395654214967426), which [K3 says capped each attack round at about 7,460 BOLD](https://x.com/k3_capital/status/2123395654214967426)._  
  
**The route resembles the account in [Blockaid's early alert](https://x.com/blockaid_/status/2123036162847613184), although K3's postmortem says no Liquity liquidations occurred.**  
  
[ChainSecurity lists the finding as resolved and says Version 3 corrected the accounting](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf) by including collateral in the vault's valuation.

[CS-SBOLD-030](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), a low-severity finding listed as acknowledged rather than corrected, noted that an unpermissioned swap() caller could keep part of the collateral's value because of the slippage tolerance, and that an attacker could repeat this by generating liquidations, and then converting the collateral back to K3 Capital - sBOLD.  
  
ChainSecurity said changes to Liquity's BOLD made self-liquidations less practical and called the issue mitigated.

_[CS-SBOLD-001, -008 and -030 do not describe the leftover-approval sequence](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf) that drained the vault._

**[K3's public repository adds dates to that timeline](https://github.com/K3Capital/sBOLD/commits/master/). Its contract history begins with an October 23, 2024 "Initial commit."** 
  
A January 10, 2025 commit titled ["Chainsecurity - phase 1 audit fixes"](https://github.com/K3Capital/sBOLD/commit/585ce74a9c8156360e74244fdead478d72480026) was merged on January 12, 2025, in [commit adad09d](https://github.com/K3Capital/sBOLD/commit/adad09d774de31166849d61223c9c4ea73027a9e), the hash [ChainSecurity's report lists as Version 2](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf). The merge added partial swaps and swaps of a single collateral type, which the report says Version 1 did not allow.

[K3's postmortem credits ChainSecurity with the technical analysis of the November exploit](https://x.com/k3_capital/status/2123395654214967426), but it does not discuss ChainSecurity's earlier audit.

We emailed ChainSecurity on November 20 to ask whether the "missing collateral-consumption check and uncleared approval" were present in the final revision it reviewed, and whether "collateral consumption or unused router approvals" were assessed, or concerns about them "communicated to K3, publicly or privately."  
  
**The report's scope bears on that question. [Its scope covered K3's own files, including SwapLogic.sol](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf). It excluded Liquity V2, third-party libraries (assumed to behave according to their specifications), and scripts and tests. The exclusion does not name the 1inch router, which the report discusses in CS-SBOLD-001.**

_**[K3's postmortem identifies two missing checks in _execute](https://x.com/k3_capital/status/2123395654214967426):** That the adapter took the collateral, and that the allowance was reset._  
  
Dedaub told us both were absent from the revision it reviewed.  
  
Neither public report describes the two-swap sequence K3 says was used in November.  
  
Dedaub told us the scenario wasn't considered, and that a "checked swaps" recommendation went unenforced because exploitability was thought to be bounded.  
  
Dedaub told us the scenario wasn't considered, and that a recommendation about "checked swaps," whose scope is unclear, went unenforced because exploitability was thought to be bounded.

**The record doesn't show two auditors missing an exploit; it shows two reviews of code and integrations that may differ from what went live.**  
  
_So what did "audited" actually promise?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/03/rekt-linebreak.png)

_A vault whose swap function turned idle collateral back into BOLD ended up paying more than half its losses to the builders who sped the drain along._

**One function counted what arrived and never asked what left.**

Dedaub told us both missing checks were absent from the revision it reviewed in May 2025, about a year and a half before [the attackers needed about seven and a half minutes](https://x.com/k3_capital/status/2123395654214967426) to drain 99.9% of the vault.

[More than half the loss paid for the race itself](https://x.com/k3_capital/status/2123395654214967426), routed through Ethereum's standard block auction to validators.  
  
[K3 says it lists the recipients because they received exploit funds, not because they took part](https://x.com/k3_capital/status/2123395654214967426), and [Bitquery saw no sign the builders knew what the bot was doing](https://bitquery.io/investigations/k3-capital-sbold-hack).

_[The wallet that first deployed the attack and one it funded took about $520,000](https://bitquery.io/investigations/k3-capital-sbold-hack), while [Bitquery says one copycat bot pulled out 56% of the loss, most of it paid to block builders](https://bitquery.io/investigations/k3-capital-sbold-hack)._  
  
**[Bitquery traced part of the deployer's share toward Bitcoin through Maya Protocol](https://bitquery.io/investigations/k3-capital-sbold-hack), but could not see where the THORChain portion landed.**

Affected clients now wait [on a recovery plan that offers participating entities a 15% bounty on funds they return](https://x.com/k3_capital/status/2123395654214967426).

Both public reports engaged with this path without flagging the gap.

[ChainSecurity's records that the adapter is given allowance for the collateral balance and that swaps are checked for a BOLD increase](https://reports.chainsecurity.com/K3Capital/ChainSecurity_K3Capital_SBOLD_Audit.pdf), a check its critical finding on the first version showed could be tricked through reentrancy.

[Dedaub's reproduces _execute, names 1inch's AggregationRouterV6 as the intended adapter](https://dedaub.com/audits/k3-capital/sbold-may-19-2025/), and notes that the swap calldata isn't explicitly checked.

**An audit reviews a revision, a scope and a set time, and K3's postmortem shows a failure that sat outside what the public reports describe.**  
  
_When the badge stays and the scope disappears, who is it protecting?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/08/rekt-outline-conc.png)

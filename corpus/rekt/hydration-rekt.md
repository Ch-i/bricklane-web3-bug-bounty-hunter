---
affected_contracts: []
derives_from: []
id: rekt-hydration-rekt
ingested_at: '2026-12-13T19:20:22Z'
protocol_category: []
published_at: '2026-12-11T00:00:00Z'
related_swc: []
severity: Critical
source: rekt
source_url: https://rekt.news/hydration-rekt/
tags:
- rekt
- exploit
- post-mortem
- protocol:hydration
- protocol:rekt
- loss-bucket:1M-plus
title: Hydration -  Rekt
vuln_class: []
---

# Hydration -  Rekt

_Loss: $2,230,000_  
_Incident date: 12/3/2026_  
_Pre-exploit audit: N/A_  

> $2.23 million left Hydration after a signer appeared to act as its "nobody" address, the only one allowed to add price sources. Someone added one, faked a huge SPY price, put in a sliver of SPY as collateral, and borrowed. The lesson is to audit the whole stack.


_Source: [https://rekt.news/hydration-rekt/](https://rekt.news/hydration-rekt/)_


---

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2023/01/hydration-rekt-header.png)


_Nobody owned Hydration's SPY oracle, and that was supposed to be the security model._

**On December 3, [an attacker found a way to become nobody](https://x.com/hydration_net/status/2128399160571306162).**

[A bug in Frontier](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), the layer that lets Hydration run Ethereum contracts, let an attacker [sign as address(0)](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), the empty owner Hydration had handed its oracle to, in co-founder Hydrated Jakub's words, "[according to best practices](https://x.com/GregusJakub/status/2128409619965861930)."

Posing as that owner, the attacker [appears to have approved their own Base address as a price source](https://x.com/sprunky_eth/status/2128570619528671473) and sent a [genuinely signed Wormhole message](https://x.com/sprunky_eth/status/2128570619528671473) valuing [Robinhood's tokenized SPY](https://tokenterminal.com/explorer/projects/robinhood/robinhoodspyrhj) at [$2 billion apiece](https://x.com/sprunky_eth/status/2128570619528671473).

[0.01 SPY](https://x.com/sprunky_eth/status/2128570663602430150), worth under eight dollars at the [$772.94 price used in the listing referendum](https://hydration.subsquare.io/referenda/445), then [backed 19 borrows](https://x.com/sprunky_eth/status/2128570663602430150) across [17 assets](https://x.com/sprunky_eth/status/2128572652021264702) between [03:17:54 and 03:19:12 UTC](https://x.com/sprunky_eth/status/2128570663602430150), a window of 78 seconds.

[Roughly $2.23 million made it off the chain by Hydration's count](https://x.com/hydration_net/status/2128399160571306162), and by 13:00 UTC [more than 1,400 ETH was sitting in Tornado Cash](https://x.com/sprunky_eth/status/2128570826769436969).

**Following the funds is the easy part. The harder question is why the lock failed.**

_If renouncing ownership means handing the keys to nobody, who checked that nobody couldn't show up?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/09/rekt-investigates-linebreak.png)
_Credit: [Hydration](https://x.com/hydration_net/status/2128399160571306162), [Hydrated Jakub](https://x.com/GregusJakub/status/2128409619965861930), [Sprunky](https://x.com/sprunky_eth/status/2128570619528671473), [token terminal](https://tokenterminal.com/explorer/projects/robinhood/robinhoodspyrhj), [CertiK](https://x.com/CertiKAlert/status/2128431111533645961), [sorpaas](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), [Galactic Council](https://github.com/galacticcouncil/money-market/pull/88), [SigintZero](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover), [Polkadot Forum](https://forum.polkadot.network/t/hydration-s-spy-oracle-hack-squeeze-the-yield-not-the-security/19816), [SRLabs](https://dotpal.io/assets/files/frontier-srlabs-2505-718c3bfa5df9fed1862fed05de506859.pdf)_  


**At 03:08:36 UTC on December 3, [the address Hydration's oracle relay trusted as a price source on Base changed](https://x.com/sprunky_eth/status/2128570533528662476).**

[Nine minutes later](https://x.com/sprunky_eth/status/2128570533528662476), the relay accepted a Wormhole message carrying [thirteen guardian signatures, emitter chain 30, and the attacker's own address in the emitter field](https://x.com/sprunky_eth/status/2128570619528671473).

By 03:19:12, [the borrowing was over](https://x.com/sprunky_eth/status/2128570663602430150).

Before Hydration posted a word on Twitter, it had already been written to the attacker.

_[At 07:40:47 UTC](https://x.com/sprunky_eth/status/2128570826769436969), four hours and twenty-one minutes after the last borrow, [an onchain message went to the attacker](https://etherscan.io/tx/0x224e7301ab60af7b957627cb22c21c61628fccb3c9127f64ce84c4a0e0d00ff1), offering a bounty in exchange for the funds._  
  
**Onchain Message:**  
[0x224e7301ab60af7b957627cb22c21c61628fccb3c9127f64ce84c4a0e0d00ff1](https://etherscan.io/tx/0x224e7301ab60af7b957627cb22c21c61628fccb3c9127f64ce84c4a0e0d00ff1)

Twenty minutes later, everyone else found out. "[Hydration is currently responding to an active exploit](https://x.com/hydration_net/status/2128399160571306162)," the protocol posted at 08:01 UTC.

Its security procedures had been triggered and the affected operations paused. [About 1,421 ETH (~$2.23 million) had left Hydration](https://x.com/hydration_net/status/2128399160571306162). The remaining affected funds were frozen on-chain and "[reclaimable by the protocol](https://x.com/hydration_net/status/2128399160571306162)," with the affected path shut down to stop further extraction.

_No mechanism. No asset named. No mention of an oracle._

**Forty-one minutes later, [Hydration co-founder Hydrated Jakub, named Frontier as the culprit](https://x.com/GregusJakub/status/2128409619965861930).**

**CertiK Alert's thread, roughly ninety minutes after that, [named the attacker's address and called the price message unauthorized](https://x.com/CertiKAlert/status/2128431111533645961), then mapped the way out:**  [Part of the proceeds across Snowbridge to Ethereum](https://x.com/CertiKAlert/status/2128431117061525858), [1,421 ETH sitting unmoved in a second wallet](https://x.com/CertiKAlert/status/2128431117061525858), and a 160 ETH bounty on the table.

The money moved instead.

At 12:36 UTC, a wallet began feeding Tornado Cash. [Twenty-three minutes and 25 deposits later, 1,455.1 ETH was in the mixer](https://x.com/sprunky_eth/status/2128570826769436969).

**Attacker Address (Ethereum):**  
[0x0da7a527940cddfd8c4e6abfe671f07d41769f21](https://etherscan.io/address/0x0da7a527940cddfd8c4e6abfe671f07d41769f21)

**Cash-out Wallet (used for Tornado Cash):**  
[0xde7DE3D4DF5537054a81A4933d7f6B4624A8Fb99](https://etherscan.io/address/0xde7DE3D4DF5537054a81A4933d7f6B4624A8Fb99)

Later that day, CertiK cleared Wormhole outright: "[This was not a Wormhole exploit](https://x.com/CertiKAlert/status/2128582984995410029)."

At 22:53 UTC, nearly twenty hours after the drain, Hydration posted the first official update that names the cause: the runtime had been upgraded to fix "[the root cause of the exploit - Frontier, the Substrate EVM compatibility layer](https://x.com/hydration_net/status/2128623752640352500)."

[Funds caught by its Withdrawal Limiter had already been used to repay](https://x.com/hydration_net/status/2128623752640352500) the malicious borrows.  
  
**The books were being repaired, but the harder question was still open.**

_How does somebody else's bug end up draining your lending market?_

### Twenty Zero Bytes

_Frontier isn't a vendor or a service. It's open-source code Hydration compiled into its own chain._

**[Built by the polkadot-evm project](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), Frontier is [what Hydration calls its "Substrate EVM compatibility layer,"](https://x.com/hydration_net/status/2128623752640352500) the code that lets a Substrate chain run Ethereum-style contracts.**  
  
Hydration's runtime carries it so that Solidity contracts, [like the Aave v3 fork behind its money market](https://docs.hydration.net/products/borrowing/overview/), have somewhere to live.

[Frontier shipped an origin check called EnsureAddressTruncated](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7). Its job was to decide which Substrate account gets to speak for which 20-byte Ethereum address.

The rule was simple. [If the first 20 bytes of the signing account matched the EVM address](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), the account could act as that address. Nothing in the rule excluded the address made entirely of zeros.

_That gap alone shouldn't matter, because no one could realistically find a private key for an account that begins with 20 zero bytes. The advisory says the bypass is "[a signed extrinsic with a small-order key, not a hash preimage](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7)."_

**[Per Frontier's advisory](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), an ed25519 public key of "small order" can produce signatures that verify without any private key behind them. [The reporter's example, 0x00...0080](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), starts with at least 20 zero bytes.**

Sign with a key like that, and Frontier treats you as address(0).

**[The advisory ties the forgery to a specific stack](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7):**  sp-core 40.0.0 from polkadot-sdk stable2603, which verifies ed25519 through ed25519-zebra 4.0.3 without rejecting small-order keys.

In the advisory's words, the bypass is "[a signed extrinsic with a small-order key, not a hash preimage](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7)."  
  
_No private key was needed, just a key shape the verifier doesn't reject._

**The affected code sits in frame/evm/src/lib.rs, [lines 809 to 825 of the pre-fix parent commit 24fcbdb](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), and reaches the withdraw, call, create and create2 paths.**

[Frontier maintainer sorpaas published the advisory](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), GHSA-2w4h-mjq7-6gw7, on December 3, rated it Critical and credited Creditcoin with the report.

**[No known CVE, no workaround listed](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), and a one-line recommendation:** An emergency upgrade.

**[The version fields are of little use for checking exposure](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7):** "Affected" and "patched" both point to commit f04f155.  
  
**The repository was also [archived and made read-only the same day](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7).**

  
_**[The advisory lists what address(0) impersonation enables](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7):** Ownable2Step.acceptOwnership() when no transfer is pending, onlyOwner on contracts whose ownership was renounced, UUPS proxy upgrades, owner-level calls, minting and draining through contracts that trust address(0), and withdraw of the native balance mapped to address(0)._

It rates the bug Critical, and says user funds are at risk "[with certain smart contract designs](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7)."

Hydration had one of those designs sitting in front of its lending market.

Per the listing PR (merged Nov 4), [Hydration's SPY/USD oracle was a CheckedOracle for a Robinhood Chainlink SPY/USD feed relayed over Wormhole](https://github.com/galacticcouncil/money-market/pull/88), with the PR noting "unchecked mode until a pool EMA exists."  
  
_The Wormhole oracle relay code, including the Solana program that reads Kamino Scope prices and sends them to a Hydration receiver, [is in Galactic Council's whm monorepo](https://github.com/galacticcouncil/whm)._  
  
**If the SPY receiver follows [that relay's spec](https://github.com/galacticcouncil/whm/blob/master/docs/oracle/spec.md), it verified each VAA, checked the authorized emitter, rejected stale updates, scaled the value to 8 decimals, rejected anything that scaled to zero, and passed the result to the oracle.**

Which emitter counted as legitimate for each source chain was set by an [admin function, setAuthorizedEmitter(chain, addr)](https://github.com/galacticcouncil/whm/blob/master/docs/oracle/spec.md), which [only the contract's owner could call](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover).

[The relay's oracle spec says](https://github.com/galacticcouncil/whm/blob/master/docs/oracle/spec.md) "Ownership is renounced at the end of each migration, so adding a source means a fresh parallel deployment rather than reconfiguring an existing one."

Renounced, on an EVM chain, means the owner becomes address(0). A permanent lock, as long as address(0) can never sign anything.

_Frontier just made address(0) sign things._

**Hydration hasn't published a post-mortem as of December 11th, so what follows is a third-party reconstruction.**  
  
**[SigintZero decoded the extrinsic](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover):** Signed by account 0x…0080, with a source of 20 zero bytes, calling setAuthorizedEmitter (30, …) on the SPY receiver.

The pieces line up. Posing as address(0), the attacker appears to have called an owner-only function and added their own Base address as an authorized emitter.

_From there, the attacker's message cleared every check the receiver ran. [It carried 13 valid guardian signatures](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover), came from an emitter the contract now recognized, and was fresh._

**[Its price word was 2000000000000000000000000000](https://x.com/sprunky_eth/status/2128570619528671473), two billion dollars in 18 decimals, rescaled by 10^10 to 200000000000000000 for the oracle.**

If the SPY receiver follows [Hydration's relay spec](https://github.com/galacticcouncil/whm/blob/master/docs/oracle/spec.md), it would also have rejected a price that rounded to zero, and this one didn't.

The [relay spec describes](https://github.com/galacticcouncil/whm/blob/master/docs/oracle/spec.md), for its Solana and Ethereum sources, VAA verification, authorized-emitter checks, stale-update rejection and decimal scaling. It sets no upper bound on the price and no comparison against the last price, and the only value check it describes is rejecting a price that scales to zero.

The listing PR for SPY, [money-market #88](https://github.com/galacticcouncil/money-market/pull/88), describes the SPY/USD CheckedOracle running in "unchecked mode until a pool EMA exists." That PR was merged Nov. 4, and it doesn't show whether the oracle was still unchecked on Dec. 3.

_Before the attack, the last genuine SPY update the receiver had logged was $738.96. The forged price was $2 billion, about 2.7 million times higher, [by Sigintzero's own division of the two values in the receiver's PriceReceived events](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover). By the same analysis, the receiver put no bound on the price itself, so the jump passed the same checks as a normal update._  
  
**The forged price stood for 56 minutes, until the genuine Robinhood Chain feed's next update overwrote it. [Sigintzero's state read](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover) shows the attacker's emitter stayed in the receiver's table until 22:29 UTC.**  
  
**The root cause is a trust problem between two layers:** The vault is Hydration's oracle receiver, and the door is the chain's origin check underneath it.

  

**Think of it like this:** A bank vault lists its owner as "Nobody," so no one can ever change who may send it instructions.  
  
**The front door has a policy of its own:** Anyone who writes a name that matches their badge can sign in as that name, and it accepts a stamp that needs no ink to make.  
  
_A visitor shows up with a blank badge, writes "Nobody," and the door lets them in. They then add their own messenger to the vault's approved list._

  

**The vault did exactly what it was built to do, because it only ever trusted the door.**  
  
Hydration's [repair landed the same day as the exploit](https://x.com/hydration_net/status/2128623752640352500).  
  
Hydration's fix was merged on December 3 as [galacticcouncil/hydration-node#1578](https://github.com/galacticcouncil/hydration-node/pull/1578), titled "reject zero EVM origins and small-order senders."  
  
**[The PR title names both problems](https://github.com/galacticcouncil/hydration-node/pull/1578):** The zero-address origin and the small-order sender key. The PR raised the hydradx-runtime crate from v462.0.0 to v463.0.0, and [v57.0.0](https://github.com/galacticcouncil/hydration-node/releases/tag/v57.0.0) lists it as the release's only change.

_**[The PR changes 11 files (+261/−1,564) across three commits](https://github.com/galacticcouncil/hydration-node/pull/1578/files):** Most of the added lines are the fix and its tests: a new transaction extension that rejects signers whose account ID matches a known small-order ed25519 encoding, and a check in the EVM origin adapter that rejects the zero address. Almost all of the deleted lines are two DCA files, a migration and an integration-test file named dca_retirement, which matches the commit titled "cleanup dca migration."_

**[Referendum #471 later confirms the cleanup](https://hydration.subsquare.io/referenda/471):** It removes the unauthorized SPY price source from the SPY oracle receiver and leaves the Robinhood source unchanged.

The repair is done, but it doesn't answer why one forged message was enough.

**Frontier opened the door. Hydration had no second lock on the oracle.**  
  
_With a stranger writing the price, how far could less than eight dollars of SPY go?_

### Dark at Both Ends

  
_The money trail starts behind one privacy wall and ends behind another._

**The front door was Hyperliquid.**  
  
**[According to Sprunky’s reconstruction](https://x.com/sprunky_eth/status/2128570728626671645):** The stake began as a token minted as HXMR, routed through a hub charging a flat 1.0 USDC per transfer, until a settlement wallet sold 1.99 HXMR and withdrew 777.47 USDC.

That USDC left through Hyperliquid's Arbitrum deposit bridge.

**Hyperliquid Deposit Bridge 2 (Arbitrum, the funding exit):** [0x2df1c51e09aecf9cacb7bc98cb1742757f163df7](https://arbiscan.io/address/0x2df1c51e09aecf9cacb7bc98cb1742757f163df7)

_[A gas wallet then seeded 72 fresh addresses with exactly 0.0012 ETH each](https://x.com/sprunky_eth/status/2128570728626671645), and Mayan Swift turned 777.27 USDC into 0.46584632 ETH on Ethereum._

**Under eight hundred dollars, an XMR-flavored ticker, and a spray of throwaway wallets.**

[CertiK's thread names one address as the attacker](https://x.com/CertiKAlert/status/2128431111533645961) and says [the attacker added their own address as a trusted emitter](https://x.com/CertiKAlert/status/2128582984995410029), matching [Sprunky’s note that the emitter was the attacker's own address](https://x.com/sprunky_eth/status/2128570619528671473).

**Attacker Address ([named by CertiK](https://x.com/CertiKAlert/status/2128431111533645961)):**  
[0x0da7a527940cddfd8c4e6abfe671f07d41769f21](https://etherscan.io/address/0x0da7a527940cddfd8c4e6abfe671f07d41769f21)

On Hydration, the borrowed assets ran into a bottleneck. [CertiK traced 361 ETH and 1.35 million apyUSD out via Snowbridge](https://x.com/CertiKAlert/status/2128431117061525858), with the apyUSD swapped for roughly 1,085 ETH, and counted 60 similar attempts that failed.  
  
_[Etherscan's internal-transaction records](https://etherscan.io/txsInternal?a=0x0da7a527940cddfd8c4e6abfe671f07d41769f21) for the wallet it labels "Hydration Exploiter 1" match both figures. Ten Snowbridge transfers delivered 361 ETH between 03:50 and 05:16 UTC, the first of 100 ETH about 32 minutes after the last borrow at 03:19. Nine UniswapX transfers delivered 1,085.39 ETH between 04:30 and 04:48, led by one of 426.98 ETH._

**Everything else stayed put.**  
  
[Referendum #471 would later repay the attacker account's debt using 18 assets still sitting in its Hydration account](https://hydration.subsquare.io/referenda/471), about $4.91 million worth.

More value got stuck on Hydration than got out.

What did get out converged on a second wallet, which was used to cash out via Tornado Cash.  
  
**Cash-out Wallet (received 1,455.53 ETH that was later fed into Tornado Cash):** [0xde7DE3D4DF5537054a81A4933d7f6B4624A8Fb99](https://etherscan.io/address/0xde7DE3D4DF5537054a81A4933d7f6B4624A8Fb99)

_At 12:21:35 UTC, the wallet made one last swap through 1inch, a service that routes trades across exchanges. It turned [9,723 apyUSD into 13,164.290125 USDC, then into 8.67643452 ETH](https://x.com/sprunky_eth/status/2128570883639853269), about 15 minutes before the first Tornado Cash deposit._

**Fifteen minutes later, the mixer opened. [Twenty-five deposits between 12:36 and 12:59 UTC](https://x.com/sprunky_eth/status/2128570826769436969), 1,455.1 ETH in total.**

Hydration's offer had arrived hours before the mixer deposits.

**Bounty Message (on-chain offer to the attacker, 07:40:47 UTC):** [0x224e7301ab60af7b957627cb22c21c61628fccb3c9127f64ce84c4a0e0d00ff1](https://etherscan.io/tx/0x224e7301ab60af7b957627cb22c21c61628fccb3c9127f64ce84c4a0e0d00ff1)

[The offer was 160 ETH](https://etherscan.io/tx/0x224e7301ab60af7b957627cb22c21c61628fccb3c9127f64ce84c4a0e0d00ff1), with a December 5 deadline and a Safe built to receive whatever came back.

**Hydration Return Safe (named in the bounty message):** [0xD557AeAf1e0cB3D226BfF3B7a10C2cdA9dA081E7](https://etherscan.io/address/0xD557AeAf1e0cB3D226BfF3B7a10C2cdA9dA081E7)

_The Tornado deposits began about five hours later. Something did arrive at the Safe, just not from the attacker._  
  
**On December 4, a separate address returned apyUSD to it.**

**Whitehat Sender (returned apyUSD to the Safe):** [0xb603dF9F6633fED65f78970B52d05Ed8424F9F4e](https://etherscan.io/address/0xb603dF9F6633fED65f78970B52d05Ed8424F9F4e)

**Whitehat Return (118,550 apyUSD):**  
[0x19c174372886c86166c776ee6e48607952184bd2d4b490375156355efede9752](https://etherscan.io/tx/0x19c174372886c86166c776ee6e48607952184bd2d4b490375156355efede9752)

[Referendum #475 later counts 119,201 apyUSD](https://hydration.subsquare.io/referenda/475) returned by the whitehat and held by the treasury, slightly more than the 118,550 that reached the Safe.

**[Another piece of the hole was apyUSD. Referendum #475, since executed:](https://hydration.subsquare.io/referenda/475)**  Repaid about 1.38 million apyUSD of that debt, including roughly 18,000 attributed to the whitehat. It drew on eight looped positions, two treasury positions, the whitehat's return and treasury pool liquidity, and funded closing the loops with a HOLLAR write-off.

**Taking the money was one transaction. Paying it back took a referendum.**

_So who ends up holding the loss?_  
  
### Nobody Checked Nobody  
  
_By December 4, [Hydration called itself fully operational](https://x.com/hydration_net/status/2128924773296287792). The apyUSD market didn't get that memo._

**[Its reserve stays frozen at a 5% rate](https://hydration.subsquare.io/referenda/475), with about 12.5k apyUSD of ordinary borrowing still open, [and the apyUSD market remains paused pending bad-debt settlement](https://x.com/hydration_net/status/2128924773296287792).**

So who holds the loss? [Referendum #475 shows where the apyUSD came from](https://hydration.subsquare.io/referenda/475).

[Eight looped apyUSD positions were closed at a price of 1.447](https://hydration.subsquare.io/referenda/475), handing over 869,130 apyUSD in exchange for clearing their HOLLAR debt, with each account's remaining apyUSD, 163.6k in total, returned to its wallet. Two treasury positions put up 355,635 apyUSD, the whitehat's return added 119,201 apyUSD, and treasury pool liquidity covered 34,672 apyUSD.

To close the loops, [a new treasury-held facilitator minted 1,293,000 HOLLAR and the HOLLAR side was written off](https://hydration.subsquare.io/referenda/475).

_On December 4, [Hydration had said the protocol could cover the shortfall, subject to governance approval](https://x.com/hydration_net/status/2128924773296287792)._

**The vote that followed ran through Hydration's Whitelisted Caller track. The three tallies checked, #470, #471 and #475, show no votes against.**

[Referendum #470 authorized runtime 463](https://hydration.subsquare.io/referenda/470), "which contains security fixes that will enable the orderly resume of chain functionality," with about 4.11 billion HDX in favor.

[Referendum #471 used 18 assets still in the attacker's Hydration account](https://hydration.subsquare.io/referenda/471), worth about $4.91 million, to repay its debt. It also repaid the whitehat borrower's debt, about $789,000, with HOLLAR, NEAR, HYPE and tBTC that the treasury handed back from what the account had sent it. EVM calls were switched on only inside the call and paused again at its end.

[Referendum #475 repaid about 1.38 million apyUSD](https://hydration.subsquare.io/referenda/475), with about 3.03 billion HDX who voted for and none against.

_The EVM window leaves a question Hydration hasn't answered in public. If ownership was renounced to address(0), how did governance remove the attacker's price source?_

**Possible routes include a runtime-level path for governance to act as that owner, a separate admin role on the receiver, or governance writing the contract's state directly. Under any of them, "renounced" still left a way for governance to change the receiver.**

Governance had also flagged apyUSD risk well before the exploit. [Referendum #347 cut apyUSD's HOLLAR debt ceiling from 2,222,222 to 1,000,000](https://hydration.subsquare.io/referenda/347), citing market uncertainty and an ongoing apyUSD/apxUSD depeg, with 1.7 million HOLLAR already borrowed against it.  
  
After the exploit, [Hydration Jakub said that the withdrawal rate limiter "contained most of the possible damage" and that the treasury "should be able to cover losses fully."](https://x.com/GregusJakub/status/2128616893007216695) He didn't say how much the limiter prevented.

Others read the limiters differently. [In the opening post of a Polkadot Forum thread on December 3](https://forum.polkadot.network/t/hydration-s-spy-oracle-hack-squeeze-the-yield-not-the-security/19816), a user named Megadot argued that the rate limiters stopped further withdrawals only after funds had already left. That made them a last line of defense, Megadot wrote, and not proof the system was secure.  
  
**[The sharper point was about the renouncement](https://forum.polkadot.network/t/hydration-s-spy-oracle-hack-squeeze-the-yield-not-the-security/19816):** "Renouncing ownership is not a security audit." Setting an owner to the zero address, the post said, doesn't make a contract immune to flaws in its logic, its dependencies, or the way it interacts with the runtime.  
  
_**[The post then asked Hydration for five things in a post-mortem](https://forum.polkadot.network/t/hydration-s-spy-oracle-hack-squeeze-the-yield-not-the-security/19816):** Exact vulnerability in the Frontier/EVM compatibility layer? How did it allow the SPY oracle to be exploited despite ownership being renounced? How much was taken, and how much was recovered? Why did the rate limiters fail to prevent the initial withdrawals? What has been audited, patched, and independently verified since?_

**No Hydration team member answered there, and as of December 11, there still is no post-mortem.**  
  
**One of those questions has a partial answer in the public record:** What had been audited before the exploit?  
  
[Hydration's own security repo lists eleven audit entries](https://github.com/galacticcouncil/hydration-security), running from BlockScience's Omnipool math in March 2022 to Cantina's review of the Hollar Stability Module in June 2025.

[The Aave v3 money market has Cantina reports for its deployment in January 2025](https://github.com/galacticcouncil/hydration-security/blob/main/audit-reports/250123-cantina-aave-deployment.pdf) and [its on-chain liquidations](https://github.com/galacticcouncil/hydration-security/blob/main/audit-reports/250407-cantina-liquidations.pdf) in April 2025. [SRLabs reviewed Hydration's EVM precompiles in June 2024](https://github.com/galacticcouncil/hydration-security/blob/main/audit-reports/240603-SRLabs-evm-precompiles.pdf), and [Pashov covered ERC20 mapping](https://github.com/galacticcouncil/hydration-security/blob/main/audit-reports/241017-pashov-erc20-mapping.pdf) that October.

_Looking through the 11 audits found no mention of Wormhole, the oracle relay or the Withdrawal Limiter, though text inside images wasn't searched. Only [Pashov's October review](https://dotpal.io/assets/files/hydration-pashov-2410-67c1ceb18c3232f38112a957655b2a8a.pdf) names Frontier, in a background note on a low-severity finding about how Hydration handles EVM exit statuses. Its nine findings, one High, three Medium and five Low, don't concern who can act as a caller or own a contract._

**Its newest report, [Cantina's June 2025 review of the Hollar Stability Module](https://github.com/galacticcouncil/hydration-security/blob/main/audit-reports/250628-cantina-hollar-stability-module.pdf), predates the exploit by about 17 months, and nothing on the list covers the SPY listing or the oracle relay that priced it.**

[The relay repo, whm](https://github.com/galacticcouncil/whm), shows no audit folder. [The SPY listing referendum, #445](https://hydration.subsquare.io/referenda/445), mentions no outside review.

The component that actually broke did get a professional look, though Hydration didn't commission it.

[SRLabs audited Frontier for the Polkadot Assurance Legion](https://dotpal.io/assets/files/frontier-srlabs-2505-718c3bfa5df9fed1862fed05de506859.pdf), not Hydration, and [delivered its final report on May 24, 2025](https://dotpal.io/assets/files/frontier-srlabs-2505-718c3bfa5df9fed1862fed05de506859.pdf), on Frontier code as of late February 2025. pallet-evm sat in the high-priority scope, and account mapping was named a key area of scrutiny.  
  
_[The advisory places the bug in frame/evm](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), the code behind that pallet._  
  
**[The SRLabs report, prepared for the Polkadot Assurance Legion doesn't describe testing how signatures map to origins](https://dotpal.io/assets/files/frontier-srlabs-2505-718c3bfa5df9fed1862fed05de506859.pdf), and none of its five findings touches zero-address origins. The closest caller-check issue, S3-55, involved contracts passing as ordinary accounts during construction, a different layer from the extrinsic-to-origin step involved here.**

There is a possible defense for the auditors, but it is our inference, not a finding.  
  
[The advisory ties the forgery to sp-core 40.0.0 and ed25519-zebra 4.0.3](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), and doesn't say whether earlier versions behaved differently.  
  
[SRLabs reviewed Frontier only up to a late-February 2025 commit](https://dotpal.io/assets/files/frontier-srlabs-2505-718c3bfa5df9fed1862fed05de506859.pdf), and the separate EVM repository only up to a January 2025 commit.  
  
_[The advisory lists every commit up to the fix as affected](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), but it doesn't say how far back the flaw reaches. The code SRLabs reviewed answers that._ 
  
**[The advisory quotes the pre-fix check in EnsureAddressTruncated](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7), which has no zero-address rejection.**  
  
**The same check was present in the code SRLabs reviewed:** In [the file at commit 4dddde8](https://github.com/polkadot-evm/frontier/blob/4dddde8/frame/evm/src/lib.rs), the cutoff of the [SRLabs report's](https://dotpal.io/assets/files/frontier-srlabs-2505-718c3bfa5df9fed1862fed05de506859.pdf) Frontier review, EnsureAddressTruncated accepted any signed origin whose first 20 bytes matched the address, again with no zero-address rejection.

Solidity treats address(0) as ["nobody,"](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7) so no genuine user should be able to act as it. A reviewer reading the check could have asked what happens when an account's first 20 bytes are all zero, without needing to know which signature library sat underneath.

_That check sat beneath the oracle._  
  
**The Wormhole price-feed path above it is where we found no published audit. The [Wormhole messaging repo, whm](https://github.com/galacticcouncil/whm), has no audit folder at its top level.**  
  
No published audit of the receiver contracts that took Hydration's oracle prices was found, so the best evidence of what they checked comes from outside readers of the code and its on-chain state.  
  
[Sigint Zero reads the receiver's OracleReceiver contract as rejecting stale updates and any older than a 300-second maxPriceAge](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover), but as placing no limit on the price itself.  
  
_By that reading, the forged update cleared the freshness check because it was fresh. Its price was about 2.7 million times the last genuine one, [by Sigint Zero's own division of the receiver's logged values](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover)._  
  
**[Sigint Zero also read the receiver's owner() and got address(0)](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover), including at a November 30 block, so the renounced state predates the attack.**  
  
[A Polkadot forum thread likewise says ownership had "reportedly" been renounced to the zero address](https://forum.polkadot.network/t/hydration-s-spy-oracle-hack-squeeze-the-yield-not-the-security/19816), though that is a secondhand report and not an independent check.  
  
[The text of the SPY listing referendum mentions no outside review](https://hydration.subsquare.io/referenda/445). It covers the listing terms, including a 70% loan-to-value, supply and borrow caps, and pricing by the SPY/USD oracle.

**So the public record shows a renounced owner, no outside review that we could find, and [by Sigint Zero's reading](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover), no ceiling on the oracle's price.**  
  
_If the receiver had no price bound, what exactly were Hydration's depositors trusting?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/03/rekt-linebreak.png)


_An empty address held the keys to Hydration's SPY price feed._  
  

**Renouncing ownership was meant to retire that job for good.**  
  
Then an origin check that accepted any signer whose first 20 bytes matched the address let a keyless signer appear to act as address(0), [by Sigint Zero's reading](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover).  
  
At 03:08 UTC on December 3, a signed extrinsic from a keyless account, [which Sigint Zero decoded from Hydration's public chain data](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover), called the SPY receiver as address(0) and added the attacker's Base address as a trusted price emitter.  
  
The account's key is a small-order ed25519 key, [which the Frontier advisory says can produce valid signatures without a private key](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7).  
  
_Who submitted the extrinsic has not been established publicly, [and the attacker remains unattributed](https://observatorioblockchain.com/en/cybersecurity/frontier-fallo-direccion-cero-hydration/)._  
  
**The assumption under all of it was that address(0) could never speak. That holds on Ethereum, so a contract-level review would have passed it, [Sigint Zero argues](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover).**  
  
We found no published audit of the receiver path. [Frontier's advisory rates the flaw critical because funds are at risk "with certain smart contract designs," and renounced-ownership contracts are among the ones it names](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7).  
  
[Hydration's SPY receiver](https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover) was one of them.

**The adapter came from Frontier, but Hydration's runtime carried its own copy, and its fix had to edit that copy. The bet on emptiness was Hydration's own.**

_**Take-away:** Audit everything that touches your protocol, not only the code you wrote. That means the runtime's origin rules, the signature library under them, the relay and the oracle's bounds._  
  
[Hydration's published audit folder lists reports](https://github.com/galacticcouncil/hydration-security/tree/main/audit-reports) from Runtime Verification, SRLabs, Pashov, Cantina and others, yet no report title names the Wormhole receiver or the runtime's EVM origin rules.  
  
An audit protects only what it was scoped to cover.  
  
**If you aren't auditing the whole stack, you are already losing.**

_Teams renounce ownership so that nobody is home, so how many Frontier chains still rely on that empty chair without anyone having asked who can sign as address(0)?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/08/rekt-outline-conc.png)

---
affected_contracts: []
derives_from: []
id: rekt-apecoin-rekt
ingested_at: '2026-12-13T19:20:22Z'
protocol_category: []
published_at: '2026-12-09T00:00:00Z'
related_swc: []
severity: Critical
source: rekt
source_url: https://rekt.news/apecoin-rekt/
tags:
- rekt
- exploit
- post-mortem
- protocol:apecoin
- protocol:apechain
- protocol:rekt
- loss-bucket:1M-plus
title: Apecoin -  Rekt
vuln_class: []
---

# Apecoin -  Rekt

_Loss: $9,870,000_  
_Incident date: 12/2/2026_  
_Pre-exploit audit: N/A_  

> ApeChain's undo button forgot the debt. 28 reverts doubled 1 APE into 268 million. 138 million crossed to Ethereum and pulled ~$9.87 million in real APE out of ApeCoin Staking. LayerZero verified it, and the adapter paid.


_Source: [https://rekt.news/apecoin-rekt/](https://rekt.news/apecoin-rekt/)_


---

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2023/01/apecoin-rekt-header.png)

_Back in November 2024, an ApeChain ecosystem promoter called native yield "[a money glitch](https://www.theboredapegazette.com/post/ape-in-apechain-now-offers-native-yield-and-ape-holders-are-earning-insane-gains-for-bridging-the)."_

**On December 2, somebody found the real one.**

One transaction, [28 rounds of build, self-destruct and deliberate revert](https://x.com/apecoin/status/2128610021529325674), and 1 APE became 268,435,456 APE that ApeChain never issued.

Each revert [restored the fixed amount but left the debt at zero](https://x.com/apecoin/status/2128610021529325674), so the delegate's spendable balance equaled the attacker's entire balance, and the attacker could pull it back.  
  
**Each round doubled it.**

[LayerZero carried 138 million of those coins to Ethereum](https://x.com/apecoin/status/2128610021529325674) in [85 seconds](https://x.com/sprunky_eth/status/2128241062078828969), where a bridge adapter with [no cap, no rate limit and no pause](https://x.com/sprunky_eth/status/2128241062078828969) pulled [138 million real APE out of ApeCoin Staking](https://etherscan.io/tx/0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6) to honor them.

About [$9.87 million in APE on paper](https://x.com/blockaid_/status/2128199662834499933) became [4,431.84 ETH within two and a half hours](https://x.com/apecoin/status/2128610021529325674), while [another 130.4 million APE that should have never existed sat in the attacker's wallet](https://x.com/apecoin/status/2128610021529325674) behind a paused chain.

**Yuga Labs answered through Quit, its vice president of blockchain, that this was [not a bug "within the token or the bridge contracts, but the chain itself"](https://x.com/0xQuit/status/2128222775961944275), and that [LayerZero's verifiers "worked as expected"](https://x.com/apecoin/status/2128610021529325674) on what was a valid message from the ApeChain bridge contract.**

_If the message was valid and the verifier did its job, who was watching the money?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/09/rekt-investigates-linebreak.png)
_Credit: [The Bored Ape Gazette](https://www.theboredapegazette.com/post/ape-in-apechain-now-offers-native-yield-and-ape-holders-are-earning-insane-gains-for-bridging-the), [ApeCoin](https://x.com/apecoin/status/2128610021529325674), [Sprunky](https://x.com/sprunky_eth/status/2128241062078828969), [Blockaid](https://x.com/blockaid_/status/2128199662834499933), [Quit](https://x.com/0xQuit/status/2128222775961944275), [Wire News](https://x.com/_wirenews_/status/2128189432734069153), [Artemon](https://x.com/imartemon/status/2128192207500820560), [defiprime](https://defiprime.com/apechain-pauses-native-yield-exploit), [Sigintzero](https://sigintzero.com/blog/apechain-9-87m-native-yield-selfdestruct-inflation), [Chainalysis](https://x.com/chainalysis/status/2128566307524161898), [figge](https://x.com/mfigge/status/2128588693963444288), [crypto.news](https://crypto.news/apechain-chainlink-ccip-ape-usdc-layerzero-migration/)_

**In under three minutes after 138 million APE left the Ethereum bridge, a newswire account already had the number.**

**[Wire News posted at 18:07 UTC](https://x.com/_wirenews_/status/2128189432734069153):** A suspected Ape bridge exploit, 138 million APE, about $9.8 million drained from the Ethereum lock contract in one LayerZero delivery. All of it, the post added, was still in the attacker's wallet, at the time.

That detail aged fast.

By 18:18, [Artemon was watching the same wallet sell into ETH through a DEX aggregator](https://x.com/imartemon/status/2128192207500820560), in chunks of 1 million, 1.5 million and 500,000 APE every few minutes.  
  
_APE had fallen 15% in ten minutes, and [the Binance perp slid from 0.0716 to 0.0579 before bouncing to 0.0611](https://x.com/imartemon/status/2128192207500820560). He counted [about 135 million APE still in the wallet](https://x.com/imartemon/status/2128192207500820560), and what had been sold so far, he wrote, was "a few percent of that."_

**[The post-mortem has ApeChain paused at about 18:29](https://x.com/apecoin/status/2128610021529325674), and outbound bridging halted with LayerZero.**  
  
But a pause on ApeChain could only hold what was still on ApeChain.  
  
That pinned the roughly 130 million created APE still in the attacker's ApeChain wallet, [the balance Quit would later say the team had frozen](https://x.com/0xQuit/status/2128222775961944275).  
  
It did nothing about the APE already on Ethereum. The post-mortem has [the attacker selling until 20:30](https://x.com/apecoin/status/2128610021529325674).

_**[Blockaid's alert landed at 18:48 and laid out the mechanics](https://x.com/blockaid_/status/2128199662834499933):** A CREATE2/SELFDESTRUCT loop that inflated 1 APE into about 268 million, 138 million bridged through the official LayerZero OFT, and [roughly $9.87 million in real APE unlocked from ApeCoin Staking](https://x.com/blockaid_/status/2128199662834499933)._  
  
**A minute later, [a follow-up named the exploiter address, an example drain transaction and the victim adapter](https://x.com/blockaid_/status/2128199800453816333).**

Five minutes after that, [DBCrypt0 tallied about 38 million APE dumped through CoW Swap, 0x and LI.FI in about 40 minutes](https://x.com/DBCrypt0/status/2128200812438634688).  
  
[He put the bridge contract at zero and the wallet at about 99.9 million APE plus about 1,183 ETH](https://x.com/DBCrypt0/status/2128200812438634688), and said he wouldn't guess at a root cause.

_At 19:25, [Yuga's multisig sent the attacker a bounty offer on-chain](https://x.com/apecoin/status/2128610021529325674)._

**55 minutes later, Quit gave an account from inside. An attacker had pointed their yield at a contract and self-destructed it within the same transaction, and a bug caused it to "[leave behind a copy of the attacker's balance](https://x.com/0xQuit/status/2128222775961944275)."**  
  
[Quit said about 130 million APE had been frozen](https://x.com/0xQuit/status/2128222775961944275), 138 million had been bridged out and was being steadily sold, and a 10% bounty was on offer.

In an update at 23:40 UTC, Yuga CEO Michael Figge wrote that "[the attacker was still able to find enough paired liquidity on Mainnet to sell into](https://x.com/mfigge/status/2128275785756901426)" and that the attacker was "now out of coins to sell."  
  
**Not quite. [A secondary wallet sold its remaining 849,000 APE for about $29,500 in USDT on December 3](https://x.com/apecoin/status/2128610021529325674).**

_With the ETH banked and the sequencer dark, how does one APE become 268 million inside a single transaction?_

### Half an Undo

_A revert is supposed to be a promise: whatever a failed call changed, the chain puts back._

**ApeChain put back half.**

ApeCoin's own launch pitch called APE "[the first token that can earn native yield](https://x.com/apecoin/status/1846992753730982236)."  
  
[By default, an externally owned account earns yield "automatically… each block,"](https://x.com/apecoin/status/1847850237328515397) and its balance is incremented "without the need for manual intervention."  
  
But the exploit didn't touch that everyday path. It lived in the rules for contracts and for delegated yield.

**Contracts, by default, [start in "void" mode, with yield switched off](https://defiprime.com/apechain-pauses-native-yield-exploit). A contract can switch its own mode, or send its yield to a delegate, by calling ArbInfo, [a system contract built into the chain that handles yield settings](https://sigintzero.com/blog/apechain-9-87m-native-yield-selfdestruct-inflation). Only the account itself can change its own mode.**

_**According to [SigIntZero](https://sigintzero.com/blog/apechain-9-87m-native-yield-selfdestruct-inflation) and [DeFi Prime](https://defiprime.com/apechain-pauses-native-yield-exploit), ApeChain added five fields to every account:** Flags, fixed, shares, debt and delegate. A balance is shares × share price + fixed − debt._

That gives the formula but not what debt does. The post-mortem fills that gap.

A delegated account's balance is held as two numbers, [a fixed amount and a matching debt that cancels it out](https://x.com/apecoin/status/2128610021529325674). What the account can spend is the difference.

Like every EVM chain, [ApeChain records each state change in a journal](https://x.com/apecoin/status/2128610021529325674). If a call fails and reverts, the journal is used to undo everything that call did.

_When a yield delegate self-destructed, [ApeChain's code reset its debt to zero without writing that change to the journal](https://x.com/apecoin/status/2128610021529325674)._

**It did journal the balance change. That entry only knew how to restore the fixed amount and shares. [It had no field for debt](https://x.com/apecoin/status/2128610021529325674).**

**[The post-mortem lays out the attacker's loop in three moves](https://x.com/apecoin/status/2128610021529325674):** Point the yield at a contract address, have that contract self-destruct inside a call, then revert the call on purpose.

The revert brought the fixed amount back. The debt stayed at zero.

The revert [restored the fixed amount but left the debt at zero](https://x.com/apecoin/status/2128610021529325674). The delegate's spendable balance was then [equal to the attacker's entire balance, and the attacker could pull it back](https://x.com/apecoin/status/2128610021529325674). [Each round doubled the balance](https://x.com/apecoin/status/2128610021529325674).

**On ApeChain, [the whole job took two transactions](https://x.com/sprunky_eth/status/2128240939978174794). Nonce 0 deployed the exploit contract. Nonce 1 ran the inflation and the bridge send together, starting from 1 APE.**

_**[His trace of nonce 1 counts 56 CREATE2 calls paired with 56 SELFDESTRUCTs across 28 unique addresses](https://x.com/sprunky_eth/status/2128240939978174794), doubling every round:** 1 + (1 + 2 + 4 + … + 2^27) = 2^28 = 268,435,456 APE._

The output closes exactly. [138,000,037 APE went into the OFT](https://www.scanner.net/blog/apechain-exploit-traced), and [130,435,419 APE came back to the attacker](https://www.scanner.net/blog/apechain-exploit-traced). Added together, the two come to 268,435,456, the same total the 28 doublings produce.  
  
**ApeChain Exploit Transaction:** [0xee4ab556e8073393ee779d7381fed7528e520bf47f3e4145d56f643ac6cde949](https://apescan.io/tx/0xee4ab556e8073393ee779d7381fed7528e520bf47f3e4145d56f643ac6cde949)

The post-mortem says the team reproduced the exploit against pre-exploit chain state, and that [SEAL 911 independently pinpointed the same code blocks](https://x.com/apecoin/status/2128610021529325674).

_**[The fix, per the post-mortem, is small](https://x.com/apecoin/status/2128610021529325674):** Record the debt change in the journal before clearing it, and restore it on revert. The team says it is also auditing the yield code for any other state writes that skip the journal._

**[ApeCoin's December 5 update says the patch "has been deployed on testnet Blue"](https://x.com/apecoin/status/2129333058147119208), that initial testing "has been successful," and that "further security testing and validation are underway."**  
  
The bug's anatomy rests on ApeCoin's account.

How long the debt went unrecorded is still open. [The post-mortem dates the bug to "at least April of 2026, and possibly since the launch of ApeChain in October of 2024,"](https://x.com/apecoin/status/2128610021529325674) and says the team will work backwards to find out.

It credits the discovery to "[the recent increase in the capability of frontier and opensource AI models](https://x.com/apecoin/status/2128610021529325674)," without offering evidence for how the bug was found.  
  
**Cue the new all-purpose culprit:** AI. The post-mortem names no tool, no finder and no method."

**However it was found, the bug only conjured the balance. Cashing it out meant crossing to Ethereum.**

_ApeChain now believed 268 million APE existed. What on Ethereum was built to disagree?_

### Cash on Delivery

  
_Nothing on Ethereum disagreed._

**The groundwork started on Ethereum, hours before ApeChain ever saw an exploit contract.**

At 15:45:23 UTC on December 2, the attacker’s address [received 0.357180258355685312 ETH](https://etherscan.io/tx/0xdc19318317668eee8bc83958d03bd0004c032194417833c7b6ef2ef90a41f4bc).  
  
[Chainalysis said the attacker used an instant exchange to fund the exploit](https://x.com/chainalysis/status/2128566307524161898), the kind of service that forwards purchases straight to their destination and often skips KYC.  
  
BlockSec's Phalcon compliance tool [labels the funding address ChangeHero and flags it as a "No KYC Exchange"](https://app.blocksec.com/phalcon/compliance/address/detail/a_ef60b90540894b73828a27ad5265a452?trigger_source=shared_report).

**Gas Funding Transaction (0.357 ETH):** [0xdc19318317668eee8bc83958d03bd0004c032194417833c7b6ef2ef90a41f4bc](https://etherscan.io/tx/0xdc19318317668eee8bc83958d03bd0004c032194417833c7b6ef2ef90a41f4bc)

**Funder (instant exchange, per Chainalysis):** [0x016606Acc6B0cFE537acc221e3bf1bb44B4049Ee](https://etherscan.io/address/0x016606acc6b0cfe537acc221e3bf1bb44b4049ee)

**Attacker EOA (Ethereum):**  
[0x484651FFAcF3f43fC4861b4190b880a4e15f3DB7](https://etherscan.io/address/0x484651FFAcF3f43fC4861b4190b880a4e15f3DB7)

**Attacker EOA (Apechain):**  
[0x484651FFAcF3f43fC4861b4190b880a4e15f3DB7](https://apescan.io/address/0x484651FFAcF3f43fC4861b4190b880a4e15f3DB7)

It went shopping with 0.3 ETH, two buys on 0x, and [came away with 6,946.51 APE](https://x.com/sprunky_eth/status/2128240939978174794)

**APE Purchase via 0x (0.2 ETH):**  [0xb3118ce9254862b6c8bc33277984960c6e195228afb7e3aff99bb998994ace75](https://etherscan.io/tx/0xb3118ce9254862b6c8bc33277984960c6e195228afb7e3aff99bb998994ace75)

**APE Purchase via 0x (0.1 ETH):** [0xcf3309efeca3142455c0fb94f6597a0806ba0bd8fcbbbab3c26cd049505108bd](https://etherscan.io/tx/0xcf3309efeca3142455c0fb94f6597a0806ba0bd8fcbbbab3c26cd049505108bd)

**0x AllowanceHolder:**  
[0x0000000000001fF3684f28c67538d4D072C22734](https://etherscan.io/address/0x0000000000001fF3684f28c67538d4D072C22734)

_The whole funding round, [Chainalysis noted, was "nearly $600"](https://x.com/chainalysis/status/2128566307524161898)._

**[Then the attacker paid Relay to carry 2,736.63 APE onto ApeChain](https://x.com/sprunky_eth/status/2128240939978174794), in one deposit of 1,736.63 APE and a straight transfer of 1,000.**

**APE Approval Ahead of the Relay Deposit:** [0x135a6cf63c1153161313698aa097133bda1c41aba0b3af9f47f85fe5d5deb171](https://etherscan.io/tx/0x135a6cf63c1153161313698aa097133bda1c41aba0b3af9f47f85fe5d5deb171)

**Relay Deposit (1,736.63 APE):** [0x66cfb2c6377da9b10e7e975ac82ff151f63d88e9db5ae5fb8e5867c766074bab](https://etherscan.io/tx/0x66cfb2c6377da9b10e7e975ac82ff151f63d88e9db5ae5fb8e5867c766074bab)

**Relay Transfer (1,000 APE):** [0xbc8fe82ec3b85da3ff1e229026d5cf1e49414130328ca8292d1f2660fa75e128](https://etherscan.io/tx/0xbc8fe82ec3b85da3ff1e229026d5cf1e49414130328ca8292d1f2660fa75e128)

**RelayDepository:**  
[0x4cD00E387622C35bDDB9b4c962C136462338BC31](https://etherscan.io/address/0x4cD00E387622C35bDDB9b4c962C136462338BC31)

_[Between 16:12 and 16:19 UTC](https://x.com/apecoin/status/2128610021529325674), [2,723.3715811784837 APE landed on ApeChain](https://x.com/sprunky_eth/status/2128243378802315459), after a 0.4844% fee._

**One of those APE became 268 million. [Sprunky's reconciliation leaves just under half an APE spent on gas for the deploy and the attack.](https://x.com/sprunky_eth/status/2128243378802315459)**

At 18:03:34, [the exploiter sent 138,000,037.34 APE into ApeChain's OFT](https://sigintzero.com/blog/apechain-9-87m-native-yield-selfdestruct-inflation).  
  
LayerZero carried the message to Ethereum in 85 seconds, [according to Sprunky](https://x.com/sprunky_eth/status/2128241062078828969). Three independent verifiers, which LayerZero calls DVNs, had approved it, so the Ethereum side treated it as genuine.

The attacker didn't send the Ethereum transaction. LayerZero's own delivery service did, [calling the same routine function it uses for ordinary transfers](https://etherscan.io/tx/0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6). The ApeOFTAdapter then paid out, as designed.

_It claimed staking rewards, [pulled the shortfall out of ApeCoin Staking with withdrawSelfApeCoin()](https://x.com/sprunky_eth/status/2128241062078828969), and [handed 138,000,000 APE to the attacker in block 26,544,111](https://etherscan.io/tx/0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6)._

**Sprunky's read of the adapter found no cap, no rate limit and no pause function, with [msgInspector and preCrime both set to the zero address](https://x.com/sprunky_eth/status/2128241062078828969).**  
  
[Etherscan's verified ABI lists no pause or rate-limit function](https://etherscan.io/address/0x5182fede730b31a9cf7f49c5781214b4a99f2370#code). The owner could still cut the link to ApeChain by changing the contract's peer setting

**Drain Transaction (138,000,000 APE, 18:04:59 UTC):** [0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6](https://etherscan.io/tx/0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6)

**ApeOFTAdapter:**  
[0x5182feDE730b31a9CF7f49C5781214B4a99F2370](https://etherscan.io/address/0x5182fede730b31a9cf7f49c5781214b4a99f2370)

**ApeCoin Staking:**  
[0x5954aB967Bc958940b7EB73ee84797Dc8a2AFbb9](https://etherscan.io/address/0x5954ab967bc958940b7eb73ee84797dc8a2afbb9)

**APE Token:**  
[0x4d224452801ACEd8B2F0aebE155379bb5D594381](https://etherscan.io/token/0x4d224452801ACEd8B2F0aebE155379bb5D594381)

**LayerZero Executor (transaction signer):** [0xd302AE25FDC480e1574cDd1BFcc654190e6E9FbC](https://etherscan.io/address/0xd302AE25FDC480e1574cDd1BFcc654190e6E9FbC)

**LayerZero Executor Proxy:**  
[0x173272739Bd7Aa6e4e214714048a9fE699453059](https://etherscan.io/address/0x173272739bd7aa6e4e214714048a9fe699453059)

The first approval came 2 minutes and 24 seconds later. [The first sale followed 12 seconds after that](https://etherscan.io/tx/0xd8c4dcefa4a61e9476bb9b1ece54c12abb96f61e6fcf1f8245d36fe20775edfd).

**First Post-Drain APE Approval (18:07:23 UTC):** [0x2e63fc85ac16beb1da73cb11f04462288da26dc5de726da55b7c1701e6698fa7](https://etherscan.io/tx/0x2e63fc85ac16beb1da73cb11f04462288da26dc5de726da55b7c1701e6698fa7)

**First Post-Drain Sale via 0x (18:07:35 UTC):** [0xd8c4dcefa4a61e9476bb9b1ece54c12abb96f61e6fcf1f8245d36fe20775edfd](https://etherscan.io/tx/0xd8c4dcefa4a61e9476bb9b1ece54c12abb96f61e6fcf1f8245d36fe20775edfd)

**First LI.FI Swap (18:31:11 UTC):** [0xa9929240463f213d422f86e965253685a3cf921c054043c094eb4e6680441615](https://etherscan.io/tx/0xa9929240463f213d422f86e965253685a3cf921c054043c094eb4e6680441615)

_[Sprunky's breakdown puts 92.51 million APE through an unverified upgradeable proxy](https://x.com/sprunky_eth/status/2128241204059943413), hopping through a second contract into Uniswap V4's PoolManager across 403 transfers._  
  
**[Another 23.50 million went through LI.FI in 11 transactions that emitted zero bridge events](https://x.com/sprunky_eth/status/2128241204059943413), local swaps only. CoW Protocol took 8.40 million, and 0x's MainnetSettler 5.00 million. Together, those four routes come to about 129.41 million APE.**

**Unverified Upgradeable Proxy ([labeled as LiquidMesh on Arkham](https://arkm.com/explorer/address/0x3d90f66B534Dd8482b181e24655A9e8265316BE9)):**  
[0x3d90f66B534Dd8482b181e24655A9e8265316BE9](https://etherscan.io/address/0x3d90f66B534Dd8482b181e24655A9e8265316BE9)

[Sprunky's trace says all 138,004,209.88 APE on the wallet had been liquidated](https://x.com/sprunky_eth/status/2128241204059943413), with none left. That is the 138 million drained plus 4,209.88 APE the attacker had bought before the attack and not sent on to ApeChain.  
  
[The post-mortem is narrower. It counts about 132 million APE sold across 531 transfers between 18:05 and 20:30 UTC](https://x.com/apecoin/status/2128610021529325674), with a secondary wallet selling its remaining 849,000 APE on December 3.  
  
_Selling didn't stop at 20:30. [Etherscan records](https://etherscan.io/address/0x484651ffacf3f43fc4861b4190b880a4e15f3db7) show sales still running at 20:34 UTC ([transaction](https://etherscan.io/tx/0xb2ed7d813f2e6c0f8a6467b8e2a0ed379d6d94c3b286e16770ef55c60257c25c)) and 20:37 UTC ([transaction](https://etherscan.io/tx/0x3a046b95f915ce7832414c9f37134f8c30490b89ea33dd8beaaf52d45383ecf9)), after the post-mortem's 20:30 window closed._  
  
**At 20:32:47, [1 ETH](https://etherscan.io/tx/0x0a2e7620b110400643e8065ceda73deff282ece69d4f2278dc12c967c00af683) went to the [proceeds wallet](https://etherscan.io/address/0x6a3b551196998e97A83c7e318F723Ed2Be546fCD). [2,000 ETH](https://etherscan.io/tx/0x3aa1eebf7bb15be410387d4f975c58def36f328d3c30c1e3b9461d058bd72110) followed 48 seconds later, and the remaining [2,430.84 ETH](https://etherscan.io/tx/0x768149ea2e0be56b95101a2c8cd6b45f905cf833e2947deae9d53b41577ffe3e) a minute after the final sale, at 20:38:35.**

**Consolidation Test (1 ETH):** [0x0a2e7620b110400643e8065ceda73deff282ece69d4f2278dc12c967c00af683](https://etherscan.io/tx/0x0a2e7620b110400643e8065ceda73deff282ece69d4f2278dc12c967c00af683)

**Consolidation Transfer (2,000 ETH):** [0x3aa1eebf7bb15be410387d4f975c58def36f328d3c30c1e3b9461d058bd72110](https://etherscan.io/tx/0x3aa1eebf7bb15be410387d4f975c58def36f328d3c30c1e3b9461d058bd72110)

**Consolidation Transfer (2,430.84 ETH):** [0x768149ea2e0be56b95101a2c8cd6b45f905cf833e2947deae9d53b41577ffe3e](https://etherscan.io/tx/0x768149ea2e0be56b95101a2c8cd6b45f905cf833e2947deae9d53b41577ffe3e)

**Proceeds Wallet (4,431.842193690747261282 ETH):** [0x6a3b551196998e97A83c7e318F723Ed2Be546fCD](https://etherscan.io/address/0x6a3b551196998e97A83c7e318F723Ed2Be546fCD)

As of 20:02 UTC on December 9th, [the proceeds wallet had never sent a single transaction](https://etherscan.io/address/0x6a3b551196998e97A83c7e318F723Ed2Be546fCD).  
  
One more wallet was still working.

Starting at 18:48:47 on December 2, [one of the attacker addresses began sending APE to a second address in 17,000-APE transfers](https://etherscan.io/tx/0x31e2411307c78305cfc19ac7398962e05510d966dbb66fdb312d9c88bad3fef7). The post-mortem [lists that address among the attacker's](https://x.com/apecoin/status/2128610021529325674).

**First 17,000 APE Transfer to the Secondary Wallet:** [0x31e2411307c78305cfc19ac7398962e05510d966dbb66fdb312d9c88bad3fef7](https://etherscan.io/tx/0x31e2411307c78305cfc19ac7398962e05510d966dbb66fdb312d9c88bad3fef7)

**Secondary Wallet:**  
[0x11206bECcCfF37C6A36a995d21708F6AF0bc7529](https://etherscan.io/address/0x11206bECcCfF37C6A36a995d21708F6AF0bc7529)

The second address held its APE until the morning of December 3, then [sold about 849,000 APE in a single transaction](https://etherscan.io/tx/0x3a77397279bfe1e422edb1f50e547d8a519e863e89574aaf4cd8f919f5e15e60) through the same proxy, mostly into Uniswap pools and SushiSwap, for 29,547 USDT.

**Secondary Wallet APE Approval (07:45:23 UTC):** [0x3a0746982999f7700764c4fe277fd1896fcddf51a587dc8c247965d0d65ae872](https://etherscan.io/tx/0x3a0746982999f7700764c4fe277fd1896fcddf51a587dc8c247965d0d65ae872)

**Secondary Wallet Sale (~849k APE, 07:45:47 UTC):** [0x3a77397279bfe1e422edb1f50e547d8a519e863e89574aaf4cd8f919f5e15e60](https://etherscan.io/tx/0x3a77397279bfe1e422edb1f50e547d8a519e863e89574aaf4cd8f919f5e15e60)

Twenty-eight minutes later, [29,551.09 USDT went to an address](https://etherscan.io/tx/0x270d60f74d744f0097183ff0f64838b5c1d77309ed19dccdf0e861abf90a4530)  [Etherscan tags as a Binance deposit address](https://etherscan.io/address/0x234A0B88c6F8b703FEfE5feAe837E24Df40D3f06). The post-mortem lists that address [among the attacker's too](https://x.com/apecoin/status/2128610021529325674).

**USDT Transfer to Binance Deposit Address (29,551.09 USDT, 08:13:35 UTC):** [0x270d60f74d744f0097183ff0f64838b5c1d77309ed19dccdf0e861abf90a4530](https://etherscan.io/tx/0x270d60f74d744f0097183ff0f64838b5c1d77309ed19dccdf0e861abf90a4530)

**Binance Deposit Address:**  
[0x234A0B88c6F8b703FEfE5feAe837E24Df40D3f06](https://etherscan.io/address/0x234A0B88c6F8b703FEfE5feAe837E24Df40D3f06)

The post-mortem said the secondary wallet "[moves the USDT onward](https://x.com/apecoin/status/2128610021529325674)." Onward was a centralized exchange deposit address.

**[The 4,431.84 ETH hasn't moved](https://etherscan.io/address/0x6a3b551196998e97A83c7e318F723Ed2Be546fCD). The 29,551 USDT reached an exchange. The 130 million APE can't move at all, for now.**

_So with the chain stopped and the money parked, why was the door on the Ethereum side [still open hours later](https://x.com/sprunky_eth/status/2128241119313948888)?_

### After Hours  
  
_Yuga Labs, the company behind Bored Ape Yacht Club and Otherside, helped launch ApeChain with the ApeCoin DAO, lead the response._  
  
**Yuga's [bounty offer went to the attacker on-chain](https://etherscan.io/tx/0xe4f67abfb693d0aca4f1cdf428fb04585783ebcf4d953eddf7bd9889ac794ec7).**  
  
At 22:03:23 UTC on December 2, [a Yuga multisig signer sent a message telling the attacker to stop selling and return the unsold APE](https://etherscan.io/tx/0xe4f67abfb693d0aca4f1cdf428fb04585783ebcf4d953eddf7bd9889ac794ec7) and the proceeds of any sales by 18:00 UTC on December 4.  
  
In exchange, [Yuga offered a whitehat bounty of 10% of the value returned, paid in USDC and capped at 989,598 USDC](https://etherscan.io/tx/0xe4f67abfb693d0aca4f1cdf428fb04585783ebcf4d953eddf7bd9889ac794ec7), within 72 hours of confirmation. If the funds weren't returned in full, it said it would pursue legal and law enforcement remedies.  
  
**Yuga Multisig Signer Message to the Proceeds Wallet:** [0xe4f67abfb693d0aca4f1cdf428fb04585783ebcf4d953eddf7bd9889ac794ec7](https://etherscan.io/tx/0xe4f67abfb693d0aca4f1cdf428fb04585783ebcf4d953eddf7bd9889ac794ec7)

**Yuga Labs: Multisig Signer:**  
[0xe2d8761a2a87b06413e39D08C31b683cDD4dF4a4](https://etherscan.io/address/0xe2d8761a2a87b06413e39D08C31b683cDD4dF4a4)

_The attacker never responded, nor sent back the funds._  
  

**The chain however, did come back.**  
  
ApeChain came back on December 8, six days after the pause.  
  
By [19:44:53 UTC it was producing blocks again](https://apescan.io/block/56535992), and at 21:02 UTC Quit, Yuga's VP of blockchain, [wrote that the attacker's 130M ApeCoin balance "has been wiped to zero via a governed state change."](https://x.com/0xQuit/status/2130407649305071942)

_That was the fix Yuga had promised. The post-mortem said the created APE ["will be removed via governance,"](https://x.com/apecoin/status/2128610021529325674) and Figge's restart plan called for ["appropriate security council parties"](https://x.com/mfigge/status/2128588693963444288) to do it._  
  
**In plain terms, Yuga changed the chain's records so that balance reads zero, rather than moving the APE out of the wallet.**  
  
The 138M that left ApeChain is the second half of the cleanup. The LayerZero bridge ["will be up and running shortly,"](https://x.com/0xQuit/status/2130407649305071942) and once bridges are operational Yuga will deposit 138M ApeCoin to the Ethereum bridge and burn the output on ApeChain. Quit says that "effectively restores the total supply of ApeCoin to its proper 1B."  
  
Yuga says it is still weighing ["our long-term approach to ApeChain,"](https://x.com/mfigge/status/2128588693963444288) after finding that the exploited code had been there since the chain's launch.

**Yuga can zero a balance and refill the bridge from its treasury. What it hasn't said is who was supposed to catch a bug this old.**

_Who checks that the next feature remembers what it owes?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/03/rekt-linebreak.png)

_[KOKO's money glitch](https://www.theboredapegazette.com/post/ape-in-apechain-now-offers-native-yield-and-ape-holders-are-earning-insane-gains-for-bridging-the) was a yield rate._  
  
**[For 28 rounds on December 2](https://x.com/0xQuit/status/2128222775961944275), it was the real thing.**  
  

[The post-mortem describes no stolen key or broken signature](https://x.com/apecoin/status/2128610021529325674): One debt reset never made it into the journal, and the chain forgot what a wallet owed.  
  

Everything downstream then did what it was built to do, [LayerZero verifying a real message](https://x.com/apecoin/status/2128610021529325674), the adapter paying out on it, [ApeCoin Staking releasing 138 million real APE](https://x.com/apecoin/status/2128610021529325674).  
  

Yuga restarted ApeChain on December 8, [wiped the attacker's 130M ApeCoin balance through a governed state change](https://x.com/0xQuit/status/2130407649305071942), and plans to put 138M ApeCoin back into the Ethereum bridge.  
  

**None of that explains why an Ethereum adapter tied to a LayerZero bridge ApeCoin [said in November it would replace](https://crypto.news/apechain-chainlink-ccip-ape-usdc-layerzero-migration/) could pull 138 million APE out of staking with, in [Sprunky's reading of the contract](https://x.com/sprunky_eth/status/2128241062078828969), "no cap, no rate limit, no pause function." One valid message was enough.**

  
It also doesn't explain why [a bug possibly as old as the chain](https://x.com/apecoin/status/2128610021529325674) sat waiting for an attacker.  
  

[The post-mortem credits AI for the bug being found](https://x.com/apecoin/status/2128610021529325674), but never says who was supposed to find it first.  
  
**In other words, The dog ate the homework, and the dog has not been named, shown or asked to testify.**  
  

_If a chain can be talked out of its own debts, what exactly is a bridge verifying when it calls a message valid?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/08/rekt-outline-conc.png)

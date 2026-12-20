---
affected_contracts: []
derives_from: []
id: rekt-hylo-rekt
ingested_at: '2026-12-20T10:17:29Z'
protocol_category: []
published_at: '2026-12-16T00:00:00Z'
related_swc: []
severity: Critical
source: rekt
source_url: https://rekt.news/hylo-rekt/
tags:
- rekt
- exploit
- post-mortem
- protocol:hylo
- protocol:rekt
- loss-bucket:1M-plus
title: Hylo -  Rekt
vuln_class: []
---

# Hylo -  Rekt

_Loss: $5,190,000_  
_Incident date: 12/11/2026_  
_Pre-exploit audit: N/A_  

> Two prices for one token let a 25K SOL donation push hyloSOL's live rate 13% above Hylo's stale stored rate, and flash-loan arbitrage burned $9.86 million of Earn Pool depositors' hyUSD. The attacker netted an estimated $5.19 million.


_Source: [https://rekt.news/hylo-rekt/](https://rekt.news/hylo-rekt/)_


---

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2023/01/hylo-rekt-header.png)

_[Someone sent Hylo's staked SOL pool 25,000 SOL](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), and asked for nothing back._

**That gift [lifted hyloSOL's live price about 13% above the one Hylo had stored at the start of the epoch](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).**  
  
On December 11, [in a window Hylo puts at 12 seconds](https://x.com/hylo_so/status/2131576253475946896), the attacker used [flash loans](https://x.com/hylo_so/status/2131576253475946896) to [sell hyloSOL to the protocol at the live rate and buy it back through xSOL](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033) at the stale one.

[Hylo booked the hyloSOL it received through the swap at the lower stored rate and charged the difference to the Earn Pool](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), and under its rebalancing rules, losses are covered by destroying hyUSD held in the pool, so [9,863,670 hyUSD was burned from the Earn Pool](https://x.com/hylo_so/status/2131576257728991546), the yield product depositors trusted to absorb risk, not to become it.

[The attacker walked with roughly $5.19 million](https://x.com/hylo_so/status/2131576257728991546), Hylo by its own count kept $2.68 million in fees from the same trades, [and eHYUSD fell about 78%](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).

[Accretion had described the stale-price window in a July audit](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf), and Hylo acknowledged it, citing ["low intra-epoch value differentials,"](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033) a safe bet right up until someone made the differential on purpose.

**[Forty-one minutes after the first transaction](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), the attacker's wallet signed off onchain with ["gg no re see you on x.com,"](https://x.com/sprunky_eth/status/2131666858235351096) and [Hylo's 48-hour bounty ran out early on December 14](https://x.com/hylo_so/status/2131594786154881122), with [no sign of the funds being returned as of December 16th](https://etherscan.io/address/0xE140e79b18dbf5C50F7761Fc960C2fccF4197da5).**
  
_Hylo activated its emergency pause [13 minutes after the first transaction](https://x.com/hylo_so/status/2131576253475946896), so why did its [first public statement](https://x.com/hylo_so/status/2131525796699550178) not come until 49 minutes in?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/09/rekt-investigates-linebreak.png)
_Credit: [The Block](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), [Hylo](https://x.com/hylo_so/status/2131576253475946896), [Sprunky](https://x.com/sprunky_eth/status/2131666561958055941), [Bitquery](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin), [The Defiant](https://thedefiant.io/news/hacks/hyusd-falls-to-84-cents-after-hylo-announces-emergency-pause), [Loopscale](https://x.com/Loopscale/status/2131534243029270805), [Solana Tracker](https://www.solanatracker.io/blog/hylo-exploit), [OtterSec](https://hylo-audits.s3.us-east-2.amazonaws.com/OtterSec-Exchange-Stability-Pool-20250513.pdf), [Accretion](https://x.com/accretion_xyz/status/2131938189493375050), [miles](https://x.com/wedtm/status/2131944383381688380)_

**The first public statement from Hylo came late.**

At 23:05 UTC on December 11, [Hylo posted that it had "detected unusual activity" and activated the protocol's emergency pause](https://x.com/hylo_so/status/2131525796699550178), with the team "actively investigating".

By the time Hylo posted, [the money had already changed chains](https://x.com/hylo_so/status/2131576259733868987).

[Per Sprunky's trace, the pause landed onchain at 22:29:41 UTC](https://x.com/sprunky_eth/status/2131666561958055941), and [the first Wormhole exit left the attacker's Solana wallet 31 seconds later, at 22:30:12, with a second at 22:31:06](https://solscan.io/tx/oEwtveApNqrELobaUP3sJ2aJmdppZRqtsbTKPtDKQVcdAQPiQVCdHrzgyBM3B3m3TDhsoHxrgzamUwNrJC1YUD7).

_[4,169.3647 ETH then arrived on Ethereum between 22:40 and 22:42](https://x.com/sprunky_eth/status/2131666702706352281), at the [same address that had bankrolled the attack](https://x.com/hylo_so/status/2131576259733868987) hours earlier._

**By 22:55 UTC, [Hylo's own snapshot had that wallet holding about 4,169 ETH and 67,221 DAI](https://x.com/hylo_so/status/2131576259733868987).**

The attacker's sign-off beat the announcement too. ["gg no re see you on x.com" went out from the Solana wallet at 22:57:19](https://x.com/sprunky_eth/status/2131666858235351096), eight minutes [before Hylo said a word in public](https://x.com/hylo_so/status/2131525796699550178).

The peg outlasted the announcement. [hyUSD held near $1 for about 70 minutes after the drain](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin), and only cracked after Hylo spoke, [falling to about 84 cents within an hour of the post](https://thedefiant.io/news/hacks/hyusd-falls-to-84-cents-after-hylo-announces-emergency-pause).

_[One of the earliest outside reactions came from Loopscale](https://x.com/Loopscale/status/2131534243029270805). At 23:39 UTC it announced they paused its Hylo USDC Vault and hyUSD Vault._

**[Hylo's preliminary report landed at 02:25 UTC on December 12](https://x.com/hylo_so/status/2131576253475946896), four hours and nine minutes [after the exploit began at 22:16 UTC](https://x.com/sprunky_eth/status/2131666511244734810).**

**[The report filled in what the first post left out](https://x.com/hylo_so/status/2131576253475946896):** 22:16 UTC start, 11 flash-loan transactions from one wallet in 12 seconds, a pause at 22:29, and that the attacker had funded the wallet several hours earlier with roughly $875,000 moved from Ethereum to Solana.

**[It named the root cause](https://x.com/hylo_so/status/2131576255602397295), [split the loss four ways](https://x.com/hylo_so/status/2131576257728991546), [traced 36 bridge transactions](https://x.com/hylo_so/status/2131576259733868987) back to Ethereum, and published the address holding the proceeds:**  
[0x076e8513e62c7779f0d6a97b59e6ae10d418b4a3](https://etherscan.io/address/0x076e8513e62c7779f0d6a97b59e6ae10d418b4a3)

**[Hylo says it is "working closely with multiple security firms" to trace the funds](https://x.com/hylo_so/status/2131576259733868987). It has not said which ones.**

_Hylo had an answer within hours, but how did one token end up with two prices?_

### The Donation That Paid for Itself

_[Hylo issues two tokens](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin): hyUSD, a dollar stablecoin, and xSOL, a leveraged bet on SOL whose holders absorb losses first, both backed by the same pool of assets._

**Depositors who want yield [lock hyUSD in the Earn Pool and hold eHYUSD as a receipt token](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin).**

**[Hylo's own risk-management docs describe the backstop](https://docs.hylo.so/protocol-overview/risk-management):** When a collateral pool's ratio falls below 100%, the protocol burns hyUSD held in the Earn Pool to retire the unbacked supply and restore the ratio to 100%.

[Hylo's own docs call Earn Pool depositors the protocol's first-loss capital](https://docs.hylo.so/technical-addendum/additional-risk-management). If a collateral pool's ratio falls below 100%, their hyUSD is burned to recollateralize it.

[hyloSOL is Hylo's own liquid staking token](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), each one a share of the SOL sitting in its stake pool.

**[Hylo valued it two ways](https://x.com/hylo_so/status/2131576255602397295):** One rate read the stake pool live. The other was stored at the start of each Solana epoch, roughly every two days, and left alone until the next one.

_**[On a normal day the two barely differed](https://x.com/hylo_so/status/2131576255602397295):** "Under normal operating conditions, the difference between these two rates remained minimal."_

**[The pool's exchange rate is the SOL it holds divided by the hyloSOL in circulation](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin), so adding SOL without issuing new tokens makes each existing hyloSOL worth more.**

The pool accepted a donation directly, [and refreshing its balance is something anyone can do](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).

[The attacker deployed its own Solana program around 18:09 UTC](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), about four hours before the drain.

[Once the drain began at 22:16 UTC](https://x.com/hylo_so/status/2131576253475946896), the [attacker flash-borrowed about 322,000 SOL, roughly $18 million, from Kamino and Solend in one of the exploit transactions](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).

_First, [it used the borrowed SOL to turn the pool's staked SOL back into plain SOL](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin), depositing 192,486 SOL and pulling the staked SOL out._

**[Then the attacker "gifted" 25,000 SOL to the hyloSOL stake pool](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), sending it directly with no new hyloSOL issued in return, and then called the function that updates the pool's balance.**

[The live rate jumped from about 1.09 SOL per hyloSOL to about 1.23 SOL within the same block](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033). Hylo's stored rate stayed at the old level.

[That left a gap of about 13% between two prices for the same token](https://x.com/hylo_so/status/2131576255602397295), and [the attacker worked it over and over](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).

Borrowed SOL bought hyloSOL from the stake pool. Hylo then bought that hyloSOL for USDC at the live rate, [about $70 a token](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).

_[The attacker got hyloSOL back from Hylo by minting and redeeming Hylo's leveraged token, xSOL](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), which used the lower stored rate, at about $62 per hyloSOL._

**[That hyloSOL went back into the stake pool for SOL at the inflated live rate](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), and the flash loans were repaid.**

[Hylo then booked those same tokens at the stored rate](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033), one purchase carried at two prices. Each time, the difference between what it paid and what it recorded landed on the Earn Pool.

**[One round shows how it worked](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin):** Hylo paid out 9.11 million USDC, about $1.05 million more than the hyloSOL it received was worth at the old rate, and the Earn Pool burned almost exactly that much hyUSD in the same step. Across the 11 rounds, each burn ran from 0.80 million to 1.05 million hyUSD, for 9.86 million in total.

**[Hylo's root-cause post puts the outcome in accounting language](https://x.com/hylo_so/status/2131576255602397295):** The losses "were recognized by the protocol as rebalancing losses and automatically settled against the Earn Pool."

[The xBTC, xHYPE, xZEC and xONYC markets price their collateral from a Pyth feed per asset](https://x.com/hylo_so/status/2132185322440315248), which Hylo says left them unexposed to the discrepancy.  
  
**Hylo paused the protocol anyway, [and as of Dec. 13 it was only planning to reopen them one at a time](https://x.com/hylo_so/status/2132185322440315248).**

_A live price anyone could move and a stored price that refreshed only about every two days, so who had already written down both halves of that combination?_

### The Wallet That Paid for Itself  
  
_The money went out and [came home to the same address](https://x.com/hylo_so/status/2131576259733868987)._

**Hylo says [the attacker funded its Solana wallet several hours before the drain by moving about $875,000 from Ethereum](https://x.com/hylo_so/status/2131576253475946896).**  
  
The trail runs back further than that. Bitquery traces Hylo's figure to [$875,654 USDT, swapped from DAI and sent to Solana over the Relay bridge three to four hours before the attack](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin), with pay-ins between 17:56 and 19:16 UTC.

The Ethereum wallet behind that swap had been funded almost three months earlier, [receiving about 942,000 DAI from two wallets on September 20](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin).  
  
After the drain, [Hylo traced 36 bridge transactions from Solana to a single Ethereum address](https://x.com/hylo_so/status/2131576259733868987), with the funds "subsequently transferred to the same wallet that provided the initial capital".

  
_[Bitquery has the exits going back over Relay in 36 transfers](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin), 105,556 SOL in all. An Ethereum address, collected the ETH and passed all 4,169 ETH to the funding wallet within half an hour._  
  
**[The last transfer, 3,159.36 ETH, landed at 22:42:35 UTC](https://x.com/sprunky_eth/status/2131666702706352281). The proceeds took two hops back, from Solana to the bridge receiver and from there to the funding wallet, and ended where the money started.**

  

**Attacker's Ethereum wallet, which funded the attack and received the proceeds:**  
[0x076E8513e62C7779f0D6a97B59e6AE10d418b4A3](https://etherscan.io/address/0x076E8513e62C7779f0D6a97B59e6AE10d418b4A3)

**Sender, the bridge receiver that collected the ETH from Relay:**  
[0x151355702244245A88d00Ae2cE6C9d2d1d6b31Ae](https://etherscan.io/address/0x151355702244245A88d00Ae2cE6C9d2d1d6b31Ae)

  
**Consolidation transfer 1 of 3, bridge receiver to attacker's wallet, 10 ETH:**  
[0xc1a6fa66c426727ca74f3b83e1dbf9c0e96a409268129016f1baa059326101e7](https://etherscan.io/tx/0xc1a6fa66c426727ca74f3b83e1dbf9c0e96a409268129016f1baa059326101e7)

**Consolidation transfer 2 of 3, bridge receiver to attacker's wallet, 1,000 ETH:**  
[0xca80c5c2026d7ac5fbe826a0a869af72489987d96fe67dbb380e2b3ac939b061](https://etherscan.io/tx/0xca80c5c2026d7ac5fbe826a0a869af72489987d96fe67dbb380e2b3ac939b061)

**Consolidation transfer 3 of 3, bridge receiver to attacker's wallet, 3,159.3647 ETH, 22:42:35 UTC:**  
[0xda156db115241830bb44117f8d7219bd4ef0286c2d729e6c0fbe48a3bafba238](https://etherscan.io/tx/0xda156db115241830bb44117f8d7219bd4ef0286c2d729e6c0fbe48a3bafba238)

By 22:55 UTC, [Hylo put that wallet at about 4,169 ETH and 67,221 DAI](https://x.com/hylo_so/status/2131576259733868987), a balance it says includes the attacker's initial capital.

**Hours later, [Hylo offered a 10% white hat bounty through an onchain message to the attacker's Solana wallet](https://x.com/hylo_so/status/2131594786154881122):** Return 90% of the funds within 48 hours or face legal action in cooperation with law enforcement and centralized exchanges linked to the exploiter's wallet.  
  
**Bounty Offer:**  
[RmJ5AgSZvZArboS8oSzopDXuQF3QsaLDdL4hdJwJ2zx5kJDvc2a747N4NKNLWqNz1GiyPgMGfapdMBZwEfz4T2b](https://solscan.io/tx/RmJ5AgSZvZArboS8oSzopDXuQF3QsaLDdL4hdJwJ2zx5kJDvc2a747N4NKNLWqNz1GiyPgMGfapdMBZwEfz4T2b)

[The ETH sat untouched until the next morning](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin). Then at 07:58 UTC on December 12, the funding wallet sent 1 ETH to a new wallet, then 1,427 ETH more five minutes later, 1,428 ETH in all.  
  
**Second wallet, [which received 1,428 ETH](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin):**  
[0x22280a2c4e20d3c70b934dc37f38e5359cb2e138](https://etherscan.io/address/0x22280a2c4e20d3c70b934dc37f38e5359cb2e138)

**1 ETH sent:**  
[0x3a8764bc27e46ee1b09b79e07f39bc322cae541479250ccb65ac1407a82aa3a](https://etherscan.io/tx/0x3a8764bc27e46ee1b09b79e07f39bc322cae541479250ccb65ac1407a82aa3a5)

**1427 ETH Sent:**  
[0xb69f3799d12958112e9fdd3d70545ecde15a5fa542e7b5731e7a5b288a3d2891](https://etherscan.io/tx/0xb69f3799d12958112e9fdd3d70545ecde15a5fa542e7b5731e7a5b288a3d2891)

[That second wallet swapped the 1,428 ETH for about 2.08 million USDS through ParaSwap](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin) at 13:15 UTC.  
  
**Swap settlement, 1,428.01 ETH to 2,082,804.39 USDS (13:15 UTC):**  [0x5d1a29f3b823f2c5a4b1c6e43bf0dce4138a4f1dccffcb58fcd1d934d6f889ff](https://etherscan.io/tx/0x5d1a29f3b823f2c5a4b1c6e43bf0dce4138a4f1dccffcb58fcd1d934d6f889ff)

**The 2nd wallet then deposited into Sky sUSDS, 14:00:35 UTC:**  [0xb9fb3bc6181f8af57b3be17201948f47438cdddadc5754beb532683fa0a04d4e](https://etherscan.io/tx/0xb9fb3bc6181f8af57b3be17201948f47438cdddadc5754beb532683fa0a04d4e)

**The attacker's original wallet stayed put:** As of December 16th, [it still holds 2,741 ETH and 67,220.63 DAI](https://etherscan.io/address/0x076E8513e62C7779f0D6a97B59e6AE10d418b4A3#asset-multichain).
  

[Hylo's 48-hour, 10% bounty](https://x.com/hylo_so/status/2131594786154881122) went unanswered.

  
_The rest of onchain trail, for anyone who wants to check it out…_

**Attacker's Solana wallet:**  
[7FLVBYpdyw8oXjzRSjAGKwfzumE5GjY6y9WM5xqMFoXE](https://solscan.io/account/7FLVBYpdyw8oXjzRSjAGKwfzumE5GjY6y9WM5xqMFoXE)

**Hylo Earn Pool vault:**  
[5YrRAQag9BbJkauDtJkd1vsTquXT6N46oU8rJ66GDxHd](https://solscan.io/account/5YrRAQag9BbJkauDtJkd1vsTquXT6N46oU8rJ66GDxHd)

**hyloSOL stake pool's cash account:**  
[rz5G8P4tMbUS9NjwJbbbWMZqrCWEZGV3VmkNdNSn7s9](https://solscan.io/account/rz5G8P4tMbUS9NjwJbbbWMZqrCWEZGV3VmkNdNSn7s9)

**[Step one, the prime transaction](https://bitquery.io/investigations/hylo-exploit-solana-stablecoin) that turned the pool's staked SOL into plain SOL:**  
[4dmEz8gnRSzfTBxCioZ7c1jwsA4jVkNqpgNGUPWJkQ2uxcpBhxTUtfmVg5a5dBg43xLJBhiLFCogD7XaeqRzzBtN](https://solscan.io/tx/4dmEz8gnRSzfTBxCioZ7c1jwsA4jVkNqpgNGUPWJkQ2uxcpBhxTUtfmVg5a5dBg43xLJBhiLFCogD7XaeqRzzBtN)

**Step two, the 25,000 SOL donation:** 
[2WqFMpXzFYpkFyEaimmNz9ZCEhwP5swWQWt63Zs3ftkbvud6BM8XQehZ3a6yVjTrXCD3Vhi4ipgR39QcQQmjtXsk](https://solscan.io/tx/2WqFMpXzFYpkFyEaimmNz9ZCEhwP5swWQWt63Zs3ftkbvud6BM8XQehZ3a6yVjTrXCD3Vhi4ipgR39QcQQmjtXsk)

**One selling round:**  
[51S34kQyDsbYHUWDb3TTdxoNoymUVQRPPtHr8hSTFFR8bMqiybCJ7XXHbfrCRheqpUZcUNEEpHUzt5AMonzdzZZz](https://solscan.io/tx/51S34kQyDsbYHUWDb3TTdxoNoymUVQRPPtHr8hSTFFR8bMqiybCJ7XXHbfrCRheqpUZcUNEEpHUzt5AMonzdzZZz)

**The route was the easy part to follow:** Solana, a bridge, and back to the wallet that paid for the attack, all of it traceable by the time Hylo published its report about four hours later.  
  
For every hash this piece leaves out, including all 37 bridge transfers, [Solana Tracker's trace](https://www.solanatracker.io/blog/hylo-exploit) lists them in one place, with data current to December 12.  
  
**The harder question was how the money got out at all.**  
  
_How long had the flaw behind it been written down in an audit?_

### Low Intra-Epoch Value Differentials  
  
_[Hylo's audits page lists three audits](https://docs.hylo.so/security/audits) and mentions no bug bounty program._

**[OtterSec reviewed the Exchange and Stability Pool](https://hylo-audits.s3.us-east-2.amazonaws.com/OtterSec-Exchange-Stability-Pool-20250513.pdf) in February 2025.**  
  
[Accretion reviewed the same two components in December 2025](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-Hylo-Dec2025.pdf), then came back for V2, the version with the Earn Pool, [in a security assessment dated July 8, 2026](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf).

[That July review ran from February 23 to July 2](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf). Its scope lists two programs, the Earn Pool and the Exchange, at a single audited commit.  
  
The exploit ran straight through both.  
  

_Hylo's audit page [describes the same review as covering a Router as well](https://docs.hylo.so/security/audits)._  
  
**[The report's scope section names only the two programs](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf), though three Low findings (ACC-L11, L12 and L13) cite Router code.**  
  

**[Accretion logged 51 findings](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf):** 16 Medium, 25 Low, 10 Informational, nothing Critical or High.  
  
[The summary says 44 were fixed and 6 "accepted or acknowledged."](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf) The issues table marks 7 as acknowledged.  
  

**[One of those seven that was acknowledged was ACC-I1, rated Informational](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf):** "Same-Epoch Stale LST Prices Can Misprice LST Swaps and Leak Vault Value."  
  
**[It described Hylo quoting LST-to-LST swaps from cached prices whose only freshness check was that they belonged to the current epoch](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf). The finding said "No PnL settlement corrects the loss."**  
  

_**[Its mitigation suggestion was](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf):** "Do not price swap_lst_to_lst only from epoch-fresh cached prices." It also advised validating both LST prices against live Sanctum calculator values before quoting._  
  
**[The report's remediation note is one line](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf):** "This issue has been acknowledged due to low intra-epoch value differentials."

**[Hylo's answer fit on one line](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf):** "This issue has been acknowledged due to low intra-epoch value differentials."

[Accretion says it first rated the finding Low, then lowered it to Informational after Hylo](https://x.com/accretion_xyz/status/2131938189493375050) acknowledged it.  
  
_[Accretion's public statement](https://x.com/accretion_xyz/status/2131938189493375050), posted about a day after the drain, names ACC-I1 as "the root cause of the exploit." It says the team judged the risk by the small price drift that happens naturally within an epoch, and "didn't see that an attacker could move the live price on purpose by donating to the hyloSOL reserve and profit from it."_

**[Accretion says it recommends fixing every finding, including Low and Informational ones](https://x.com/accretion_xyz/status/2131938189493375050). It also says acknowledging an issue can be a reasonable call when a fix is complex and the risk looks low, and that here the call "rested on our risk assessment, and our assessment was wrong."**  
  
**The admission drew praise. Within half an hour, [one reader, named miles, replied that Accretion "didn't have to eat crow on the downgrade explanation," adding](https://x.com/wedtm/status/2131944383381688380):** "Kudos for the extreme transparency."  
  
So the auditor found the stale price and wrote down a mitigation. What it missed was that a single donation could push the live price away from it. [The audit flagged the stale price, described the leak, and recommended checking cached prices against live ones more than five months before the exploit](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf).  
  
Hylo acknowledged it without changing anything.

_[Hylo acknowledged the finding during the audit without fixing it](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf). In its [public updates](https://x.com/hylo_so) through December 14, it has not addressed ACC-I1 or explained that decision beyond [the one line in the report](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf)._

**[What Hylo has published since is a reopening plan](https://x.com/hylo_so/status/2132185322440315248). Its December 13 update, issued after "an internal protocol audit and consultations with relevant partners and our auditor," says it plans to unpause xBTC, xHYPE, xZEC and xONYC one market at a time, since their Pyth feeds left them "not exposed to the LST pricing discrepancy exploited in the incident."**  
  
[xSOL stays paused pending engineering work and security checks](https://x.com/hylo_so/status/2132185322440315248), and eHYUSD stays paused "until the team and relevant stakeholders approve a plan for affected holders."  
  

A day later, [Hylo said it would introduce volume limits "as an additional safeguard against unusual activity," a measure "currently undergoing an external security audit."](https://x.com/hylo_so/status/2132593751960715441)  
  
[On December 15 it unpaused xZEC "with volume safeguards in place"](https://x.com/hylo_so/status/2132973385911062693) and said it was "on track to unpause other xAssets in the near term."  
  

**Accretion has [admitted it misjudged the risk](https://x.com/accretion_xyz/status/2131938189493375050).**  
  
_When does Hylo explain why it acknowledged the finding and left the code as it was?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/03/rekt-linebreak.png)

_Hylo's depositors signed up to earn yield and ended up absorbing the rebalancing losses._

  
**One transfer into a stake pool, and a price that stayed fixed until the next epoch began, opened a gap that eleven flash-loan transactions turned into [9,863,670 hyUSD burned from the Earn Pool](https://x.com/hylo_so/status/2131576257728991546).**

  
[By Hylo's preliminary estimate](https://x.com/hylo_so/status/2131576257728991546), the attacker netted about $5.19 million and Hylo retained $2.68 million in protocol fees from the same trades.  
  
By Saturday morning, [eHYUSD had fallen about 78%](https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033).  
  

[Accretion had put the stale price in writing in July](https://hylo-audits.s3.us-east-2.amazonaws.com/Accretion-HyloV2-July2026.pdf), and Hylo answered with a single line about low differentials.  
  

_The bounty expired with none of the funds returned._

  
**[Accretion has admitted its assessment was wrong](https://x.com/accretion_xyz/status/2131938189493375050), naming its own finding as the root cause and promising a full technical write-up once the protocol is back online.**  
  
In my experience, that's the honor code security researchers tend to live by, doing right even when it costs them, and it earns a tip of the cap. Some others in the space should take note.

  

[Hylo has unpaused xZEC](https://x.com/hylo_so/status/2132973385911062693) and says other xAssets are next.  
  
**For eHYUSD holders, [its only word so far is that the pool stays paused "until the team and relevant stakeholders approve a plan for affected holders."](https://x.com/hylo_so/status/2132185322440315248)**

  

_If a protocol can collect fees on the trades that drain its own depositors, who exactly is the Earn Pool earning for?_

![](https://raw.githubusercontent.com/RektHQ/Assets/main/images/2021/08/rekt-outline-conc.png)

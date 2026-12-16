# Lords of Finance — Executive Summary

*Stability in an unstable world*

Lords of Finance is a way to hold, lend and borrow dollars on Ethereum without a bank, a company or a single dollar behind them. Its dollar, **Denarus**, earns interest; behind it are loans against ETH.

## A unit of account

Every money does two jobs: it is the unit in which prices and debts are written, and it is the thing handed over to pay them. Today both jobs are done by the same thing, the dollar, issued by a central bank. Whoever issues the means of payment can pay his debts by issuing more, and every price and debt written in the unit falls with it.

The two jobs have not always gone together. In the sixteenth century, the bankers who met at the great fairs of Lyon and Besançon wrote their debts in the écu de marc, a unit no one minted, and paid them in whatever coins were at hand, at the price of the day. In Amsterdam, merchants used bank money, a unit that lived in the books of the city's bank. They were looking for stability in an unstable world: every city had its own coins, and every coin was debased now and then. The crypto world has the same problem with its decentralized currencies, which swing widely in value; the answer can be the same.

Lords of Finance separates the two jobs again, on Ethereum. The unit is the dollar, called here the **Scutus**: the amount of ETH worth one dollar at the price of the moment. The name is that of the écu de marc, *scutus marcharum* in the Latin of the treatises on exchange; its ending reads as US, the dollar. It is said "SKOO-tus". The means of payment is ETH, held as wstETH, staked with Lido, so that it earns the staking yield. A debt of 100 Scutus is paid with ETH worth $100 at that moment; if ETH has fallen, more ETH is paid. Nobody needs dollars, and nobody can issue the unit.

## Denarus, the dollar people hold

Denarus is a token worth one Scutus. Its name is that of the denarus, as Genoa called the denarius, the coin of Rome and the penny of medieval accounts; its ending, like the Scutus's, reads as US. It is said "deh-NAH-rus". Whoever holds one can always get, at the daily **fair**, one Scutus, i.e., ETH worth one dollar at the price of the fair. While he holds it, it earns interest, paid in ETH.

There is no company behind it, no bank account and no dollars anywhere. Nobody can freeze it, print more of it or change its rules. It is a set of contracts that run by themselves. It rests on Lido, which stakes its ETH and whose governance can change it, and on Chainlink, whose prices, published about every hour as **rounds**, settle every payment, checked against exchange pools.

## Who takes part

**Holders** want a dollar that earns interest. They hold Denarus, or **wDenarus**, which adds the interest to itself.

**Lords** own ETH and borrow dollars against it. Each keeps his ETH in his own **castle**, worth well above what he owes: at least $1.50 for each dollar to take any out, and part of his debt is taken from him at $1.25 or less.

**Knights** insure the system. They put ETH into the **Florin Fund**, which steps in when a fall leaves debt that no one else will take, and they are paid for it, in calm and in falls.

The **Stewards** keep the system running: its website, communication and audits.

## How it works on an ordinary day

Every Denarus holds a promise of one Scutus to be paid tomorrow, and earns the interest until then; the two together are worth one Scutus today. Every day, at 14:00 UTC, all those promises fall due and must be renewed. That happens at the fair, a short auction.

Each Lord says how much he wants to owe for the next day, and the highest interest rate he is willing to pay. Holders need do nothing: their Denarus are renewed and earn most of the rate on their own. Those who want to can name the least rate at which they lend. The fair finds the rate at which what Lords want to borrow meets what holders want to lend, and everyone pays that same rate. If dollars earn 4% a year elsewhere, in Treasury bills or lent on other platforms, the fair's rate does not stay below it while enough Lords borrow to lend outside. It does not stay above what Lords pay to borrow dollars against ETH elsewhere, since they would borrow there instead. While Lords who lend outside are needed to cover Denarus, it stays near 4%. Holders keep 85% of it, about 3.4%, less than outside. So holders with dollars leave: measured, about 2.5% of Denarus a month in calm, near a quarter a year. The rate rises toward 5% when Lords who borrow for their own reasons cover all of Denarus.

Nothing much moves. A Lord who renews pays only the day's interest, a few dollars in ETH. Holders receive 85% of it, a little every second; 10% goes to the Knights and 5% to the Stewards. The Denarus in their wallet stays at one.

## What happens when ETH falls

This is what the design is for. ETH can fall 40% in a day, as it did in March 2020.

**First, the mark.** If the ETH in a castle falls to 1.25 times what it owes, part of its debt is taken from it at once, together with ETH worth that debt plus 4%, which brings the castle back to 1.5.

Someone must take that debt. First come holders who commit Denarus to the **Bench**: their Denarus cancel the debt, all by the same fraction, and they receive the ETH, about 4% below the price of the round. It is a standing chance to buy ETH cheaply in a fall, open to anyone who holds Denarus. Next comes anyone who triggers the mark and cancels what the Bench does not. Then comes the Florin Fund, whose Knights hold ETH and agree to owe for a while, as far as it has room. Only beyond that do holders receive ETH, as below. Usually holders see nothing.

**Then, the fair.** The fair needs Lords willing to renew all the debt of Denarus. When fewer want to owe, as may happen in a fall, the rate drops toward zero.

If even at zero they will not renew all of it, the fair **falls short**: the price today of a Scutus to be paid tomorrow goes above one. The Lords who owe less, and those who enter that day, pay a small premium, the **agio**, of up to 3%. It goes to the Lords who owe more and to the holders who leave. The same scarcity price was paid for bank money in Amsterdam. Each Lord can say how much he would owe at each agio, so he leaves only if it is cheap enough for him.

Then the Florin Fund offers all its room at an agio of 1.25%, as a lender of last resort lends freely at a penalty rate; only when that room is full does the agio rise above it, up to 3%. **Lords in waiting**, who owe nothing in calm and keep ETH ready for these days, can offer too. They lower the agio only if they cover all that is missing; otherwise they take part of what the fund would take, at its 1.25%. Holders who stay see nothing.

**Only at the very end, ETH.** If even the Florin Fund cannot cover all of it, the part left over is paid to holders in ETH instead of being renewed, in proportion to what each holds: one Scutus, plus a premium, for each Denarus paid. If that part is 2% of all Denarus, a holder of 1,000 Denarus keeps 980 Denarus and receives about 20.60 Scutus in ETH. By default that ETH goes back into Denarus as soon as a fair can take it.

So, in a deep enough crash, a holder may hold part of his dollars as ETH for some days. In the worst night measured with today's market depth and rounds on time, that was 2% to 7% of Denarus. In an earlier measurement, it was held for at most 2.6 days. A second model, built to compare rules, also tested four hours with no round that night, while ETH fell 35%. Marks then paid up to 13.5% of Denarus in ETH, and fairs up to 8.8% that month. That model did not measure how long it was held.

**Why a Denarus is worth one.** Whoever holds one can leave at any fair and receive one Scutus, ETH worth one dollar at the round. If some of his Denarus are paid in ETH instead, he receives one Scutus, plus a premium, for each. Nothing is ever auctioned, so no crash can sell his dollar off for less. In a crash, when dollars are scarce, Denarus tends to trade slightly above one, since getting in costs the agio and leaving at the fair pays it.

A holder can receive less than one Scutus in only two extreme cases: if castles fall so fast that the Florin Fund cannot make them all good, or if Chainlink stops for two days and the system closes after ETH, or stETH against ETH, has fallen more than 10% with no exchange pool to show it.

## A closer look at each role

**Holders.** wDenarus is the default for savers. Those who want to buy ETH cheaply in falls can choose instead the **Bench vault**. It puts their Denarus in the Bench, so that when a castle is liquidated it buys that castle's ETH at about 4% below the price of the round, and it turns that ETH back into Denarus at the next fair that does not fall short. Savers enter and leave it at the daily fair, or sell its shares at any time. In an earlier measurement, it earned 7% to 22% a year more than wDenarus, about half from the 4% and half from ETH rising after it bought, much of it in a few months. In the worst crash, March 2020, it ended the month up to 21% below wDenarus with today's market depth, and up to 29% with a quarter of it, holding ETH for up to 5.3 days. It is a way to buy ETH in falls, not a dollar.

**Lords** borrow to buy more ETH, to earn on a hedge, or for any other reason. A Lord puts ETH in his castle and promises, against it, to deliver Scutus. He can take ETH out only while he keeps ETH worth $1.50 for each dollar he owes, and when he borrows more at a fair, the same must hold after it. If his castle falls too fast to be marked in time, the Florin Fund makes it good as far as it can, and its Knights bear the loss; beyond that, holders do, as described above. Between fairs, a Lord can also **strike** new Denarus in a castle that owes nothing, at the same $1.50, and sell them at once; for the next seven fairs he must keep offering to owe that debt, even at fairs that fall short. He must offer it at any rate up to that of the last fair before he struck that did not fall short. He can still pay it back with Denarus. So, if Lords come to strike, Denarus is struck and sold when dollars are scarce, at any hour except from the hour before the fair until it settles, and its price stays closer to one.

**Knights** absorb the losses of a crash before holders feel them. For their ETH in the Florin Fund they receive **florins**, its shares, a token they can sell. In calm they are paid the **Knights' tithe**, 10% of the interest, as a premium for that safety. In a fall, when the fund takes debt, they also earn the agio and 4% on the debt of castles that are liquidated.

**Stewards.** The **Stewards' twentieth**, 5% of the interest, goes to an address meant to keep the system running: its website, communication, audits, and rewards to those who find faults. The founder controls it at launch; the core does not know how it is spent.

## What is different about it

**No dollars and no sales.** Most dollar tokens keep real dollars in a bank, which can be frozen, or sell collateral in a crash, which needs buyers when there are none. The Fairs does neither. A debt in Scutus is paid by handing over ETH at the price of the moment, whatever the market.

**Interest is a price, not a decision.** The rate comes from the daily fair, not from a committee. In calm, it stays between what dollars earn outside and what Lords pay to borrow them, while enough Lords move money between the fair and the rest of the market.

**Losses go to those who chose risk.** Lords chose to owe dollars; Knights chose to be paid for absorbing crashes, and bear first what a castle that falls too fast cannot pay. Holders, who chose to hold a dollar, come last.

**It can be built on.** Denarus and its wrapped form, wDenarus, follow Ethereum's standards, so any other application can use them. A wallet could let you write "send 500 Denarus to Martin28" and have it arrive in his account on another platform.

## What may come later

The system described here is its core, The Fairs. On top of it, separate systems could be built without touching it: **The Bills**, for Scutus at a fixed term of up to two years, and **The Markets**, for other collateral, such as Bitcoin, and other currencies or commodities, such as the euro or gold. Each would carry its own risk, so that if one fails, Denarus does not notice.

## Measured against nine years of ETH

The system was simulated over every month from August 2017 to September 2026, with Binance's prices by the minute, and Chainlink's own rounds from 2021 to 2025, with a Bench of half of Denarus, no Lords in waiting, no Lords who strike, and a Florin Fund as large as Knights would make it: the size at which they earn 5% a year more than holding wstETH, 11.5% to 27.5% of Denarus with today's market depth, and up to 30% with a quarter of it.

- **No holder suffered a final loss** while rounds came on time, with today's market depth or a quarter of it, nor, in an earlier measurement, down to a tenth. In the second model, with no round for four hours on the night of 12 March 2020, while ETH fell 35%, holders lost 0.10% to 0.31% of Denarus. That month, with today's depth, fairs also paid up to 8.8% of Denarus in ETH, and marks up to 13.5%, against none and up to 1.4% in that model with rounds on time.
- **With today's market depth and rounds on time,** no fair paid Denarus in ETH in the 110 months measured. Only the marks of the night of 12 to 13 March 2020 did: 2% to 7% of Denarus. In an earlier measurement, that ETH was held for at most 2.6 days.
- **The Florin Fund was never marked** with today's market depth or a quarter of it. It takes debt only while it keeps a coverage of 3. In an earlier measurement, with an eighth or a tenth of the depth, it reached its own mark in November 2018.
- **Denarus stayed close to one.** About 22 to 25 of the 365 fairs a year fell short and charged an agio, most of them at the Florin Fund's 1.25%: on those days Denarus stood at about 1.0125. It stood more than 2% above one on less than one day a year, unless one Lord owns all the Florin Fund, as the founder may at launch (see below). That is with no one but the Florin Fund standing by for short fairs. With a vault of holders that stands by too, in the second model, it stood more than 1% above one on up to four days a year, against 12 to 23 in that model without the vault; with unhedged Lords in waiting who could take 5% of Denarus at 1.15%, most short fairs closed at about 1.0115; and in the second model, with hedged Lords who could strike 5% of Denarus between fairs, it stood more than 1% above one on fewer than four days a year, and on up to 14 with 2% (see below).
- **With a thinner market the strain grows.** In an earlier measurement with a tenth of today's depth, as for a Denarus ten times larger, some Denarus were paid in ETH in 6 to 11 of the 110 months: about a sixth each time, up to 37% in the worst, held up to five days and worth as little as about 0.92 dollars each at the market.

Those results rest on enough being ready to take debt in a fall: at marks, the Bench and the Florin Fund; at fairs, the Florin Fund, and Lords in waiting if they come.

- **The Bench.** In an earlier measurement, with today's depth, a Bench of a quarter of Denarus gave almost the same as one of half. With a Bench of a tenth of Denarus, or none, March 2020 paid 7% to 15% of Denarus in ETH, worth as little as 0.92 dollars each at the market. With a quarter of the depth, a Bench of a quarter already paid up to 33%.
- **Savers who never leave.** In an earlier measurement, over 2018 as a whole, with half of Denarus in a Bench vault that never left, 15 to 19 fairs closed at 3%, and ETH for 46% to 53% of the Denarus at the start of the year was paid at fairs. The promise was kept, but it bites when savers who stay are most of Denarus.
- **The size of the Florin Fund.** How many Knights will come is not known. In an earlier measurement, with a fund of 5% of Denarus, most months with a sharp fall brought a fair at 3% that paid a little ETH in kind, typically 0.3% to 2.1% of Denarus.
- **Others relieving short fairs more cheaply.** Lords in waiting, or holders who leave at short fairs and come back at the next, can relieve a fair for less than the Florin Fund. The fair then closes lower and Denarus stands closer to one: that is the market at work. Knights make a smaller fund, since less agio is left to it: with a vault of holders, about half to four fifths as large. The tithe keeps it standing. The risk is that this cheaper relief leaves at once, and leaves that smaller fund alone.
  - *A vault of holders* is a contract outside the core, not the Bench vault. At every short fair it leaves for its holders at a limit below the fund's agio, hedges the ETH it receives on an exchange, and comes back at the next covered fair. Competing vaults bring that limit down to almost nothing. Measured in that second model, most short fairs then closed at an agio of 0.11% or less, Denarus stood more than 1% above one on up to four days a year, against 12 to 23 without the vault, and Knights made a fund of about a tenth of Denarus with today's depth. Had the vault then vanished, 0 to 4 fairs in nine years would have paid ETH in kind in each run, up to about 4% of Denarus at a fair: no more than hedged Lords in waiting left in the same model.
  - *Hedged Lords in waiting* who could take 5% of Denarus, at an agio of 1.15%, left no fair paying ETH while they stayed. Had they left for good before the fund grew back, 100 to 167 fairs in nine years would have paid ETH in kind in each run with more levered castles, up to 3.1% of Denarus at a fair; with ordinary castles, 1 to 3. In the second model, which counts such fairs differently, up to about 5% of Denarus at a fair.
  - *Unhedged Lords in waiting* who could take 5% of Denarus, and stop taking in sharp falls, closed most short fairs at their 1.15%, with Denarus at about 1.0115, and left a little ETH in kind while they stayed: summed over twelve runs of nine years, 46 fairs, up to 1.8% of Denarus at a fair. With 2% of Denarus they earned more than Knights in most cases, so they would come.
  - *Holders worth 10% of Denarus who leave at every short fair at the least agio and come back at the next at any price, or Lords who shed one fair early, at no cost, half of what they would shed in a fall,* left Knights a fund a third to three quarters as large. Summed over all runs, 32 fairs in nine years paid a little ETH in kind, up to 1.07% of Denarus at a fair.
  - *Lords who strike between fairs,* measured in the second model, hedged and able to strike up to 5% of Denarus, cut short fairs from 22–27 a year to 5–7, and days with Denarus more than 1% above one from 12–23 a year to fewer than 4. In that model, strikers owed nothing in other castles. Lords who shed debt paid a third or less as much, counting what they paid strikers above par. In March 2020 no mark paid ETH in kind with today's depth, against up to 1.4% of Denarus. But Knights made a fund of 7.5% to 9.5% of Denarus with today's depth, against 12.5% to 28%. Had those strikers then been absent, up to 13 fairs in each run of nine years would have paid ETH in kind with more levered castles and today's depth, up to 5.2% of Denarus at a fair, against none: more than if a vault of holders left. With a quarter of the depth, up to 6.1% at a fair, and about as many fairs as if the vault left. With no round for four hours on the night of 12 March 2020 and today's depth, holders then lost up to 0.85% of Denarus under water. That month fairs paid up to 12.9% of Denarus in ETH, and marks up to 15.5%. With no strikers ever, and the larger fund Knights then make, holders lost up to 0.30% with that depth. Strikers of 5% who do not hedge stop striking after a sharp fall, and their own castles are marked: in March 2020 marks then paid up to 3.1% of Denarus in ETH with today's depth, against 1.4% without strikers, and up to 16.4% with no round for four hours, against 13.5%. Holders then lost up to 0.49% under water, against 0.30%.
- **A Lord who owns much of the Florin Fund** can shed more debt than he needs at a fair that falls short, until the fund's room is full. The fair then closes above 1.25%, up to 3%, and other Lords who shed debt pay it. It pays mainly a Knight who owns all of it, as the founder may at launch. Measured in the second model, he did it at up to 23 fairs a year, and on those days Denarus stood more than 2% above one. Other Lords who shed debt paid up to 2.4 times as much agio. He gained little: measured in ETH, his fund and castles gained at most about 1% of Denarus a year; most of what the others paid in excess went to holders who left and to Lords who took debt. No holder suffered a final loss, though in one run one fair paid 0.53% of Denarus in ETH. Holders who stayed lost at most about 0.01% of Denarus a year in interest. Other Knights make it pay less: anyone can enter the fund from the first fair and share its return, which is public. Owning two thirds of the fund and owing a tenth of the debt, he almost never did it.

## What it relies on

**Prices.** It depends on Chainlink for the price of ETH. Every round is checked against two exchange pools of ETH against dollar tokens. When they show it more than 3% stale, the fair waits for a fresh one, for up to two hours. A third pool checks stETH against ETH. A round that lags a fast fall by less than that still settles: measured with a round ten minutes late, the ETH paid was worth up to 7.9% less at the market, and 11.5% with Chainlink's own rounds on 13 June 2022. The same lag can make the ETH of a mark worth less than a dollar a Denarus to the Bench.

**The pools.** The three pools are fixed for good. A dollar pool that stops trading is skipped; with both skipped or broken upward, in any mix, the price rests on Chainlink alone, as in most systems that use Chainlink. A single dollar pool held or broken above the market, as by a dollar token below one, switches the check off too. A large player who holds the pools off can make the fair wait up to two hours at a time; those who gave a plain notice can still sell their Denarus meanwhile.

**Lido.** All the system holds is ETH staked with Lido, whose governance can change it.

**The launch.** At launch, with few Lords and an empty Florin Fund, it has the least room to take debt in a fall. With few Lords, the founder's offer may set the rate. Holders with dollars bound it: above about 5%, with dollars at 4%, they enter and the rate falls. If he also holds the Denarus his debt backs and is the only Knight, he gets back the interest he pays. What he earns as a Knight, anyone can share by becoming one; only the Stewards' twentieth is his. As other Lords and Knights come in, his offer weighs no more than any other of its size; from a higher rate, the Stewards' address he controls still gains as much as a holder of about 6% of Denarus.

The full design, with every rule and its reasons, is in the accompanying white paper.

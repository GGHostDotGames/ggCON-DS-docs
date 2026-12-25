# In-game money

Five pages in the panel move in-game money. All of it is money inside the game. ggCON-DS never handles real money.

| Page | What it does to your economy |
|---|---|
| Store | Takes money out: players pay you for items |
| Paycheck, Contracts, Hold the Zone | Add money: nobody else pays for it |
| Bounties | Mostly moves money between players |

!!! tip "Start small"
    Begin with low amounts and raise them later. Lowering a payout after players are used to it is much harder. The panel
    shows a suggested range for each payout, chosen so that playing the game stays the main way to earn.

    | Payout | Suggested range |
    |---|---|
    | Paycheck | 1,000 to 2,000 an hour |
    | Contract | 2,000 to 5,000 a job |
    | Hold the Zone | 100 to 250 a minute |

## Store

Choose what the in-game shop sells, up to 30 items at a time. Changes apply without a restart, and players see them the next
time they open the shop.

- **Price:** each item shows what the game's traders charge. If traders only buy it, you get an
  estimate, marked as one. For other items you set the price yourself.
- **Resale warning:** if your price is lower than what a trader pays for the item, players could buy it from you and sell it
  for a profit. The panel marks the item and asks you before it saves.
- **Quantity per purchase:** sell a full stack in one purchase, such as a box of ammo. The price is for the whole stack.
- **Shop stock:** limit how many the shop holds and how often it refills.
- **Per-player limit:** limit how many each player can buy per hour, day or week.
- **Daily deals:** add items to the deal pool with a discount, and set **Deals per server start** above 0. The server picks
  that many each time it starts.

This is how the resale warning looks. The price of 40 is below the 400 a trader pays:

![A box of 5.45x39 ammo marked "Below trader price", with its price, shop stock and per-player limit](img/store-resale-warning.png)

Items from other Workshop mods on your server can be sold too.

**After a game update**, an item whose number now belongs to a different item is taken off sale and marked, so nobody buys
the wrong thing at the old price. Remove that row, then add the item again.

## Paycheck

Pays players for time spent in the world, every 30 minutes. Time carries over if they leave and come back the same day.

- **Hourly wage and daily limit:** both must be above 0, or nothing is paid.
- **Quiet hours:** pay a bonus at times when you want more people online.
- **First-join money:** paid once to each player the server has not seen before.

The day starts at 00:00 UTC.

## Contracts

A board of daily jobs. Each player who finishes a job is paid once. You choose which jobs can appear, their targets and
their payouts:

- Stay in a map cell
- Visit map cells
- Time in the world
- Spend in the shop
- Player kills

Set **Jobs on the board each day** above 0, or the board stays empty. The board changes at 00:00 UTC. The two map cell jobs
only work on Mirny.

The **player kills** job has its own daily and weekly limits for all players together. Both must be at least one payout, or
the job stays off the board. There is also a wait before another kill on the same player counts. A kill on a squadmate does not count, and that still holds for 15 minutes after two players leave each
other's squad.

!!! note
    If the server cannot tell whether two players are squadmates, the kill counts. The Contracts page shows how often that
    has happened. During the beta we suggest leaving this job off until you have seen squads show correctly on your
    Players page.

## Bounties

Players hunt a target for a pot of money.

1. A player volunteers as a target and puts up a stake, an admin marks a player, or the server picks someone at random if
   you allow it.
2. Hunters pay a join fee and stake money on killing the target. The fee and a share of each stake go into the pot.
3. A hunter who kills the target wins. A target who is still alive when the time runs out wins. Winning can pay out other
   players' stakes as well as the pot, and a player who staked more can win more.

You control the fees, the stakes, how long a bounty lasts, how many players must be online, and whether hunters get
location hints. Cancelling a bounty returns everything that was paid into it. The same happens if too few hunters join.

## Hold the Zone

An event at a place and time you choose. Everyone inside the zone earns for each whole minute they hold it, and is paid
when the event ends.

- Draw the zone on the map, then set the start time, length and payout per minute. It can repeat every week.
- There is no limit on how many players are paid, so check the total the panel shows before you save.
- Squads make no difference: enemies who are both inside both earn.
- Switching it off during an event cancels the event, and nobody is paid for it.

## If a payment is "not confirmed"

Sometimes the server cannot tell whether a payment arrived. It does not pay again, because that could pay a player twice.
Check the **Activity log** to see who was affected.

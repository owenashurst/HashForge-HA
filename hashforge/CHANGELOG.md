# Changelog

## 0.1.18

- umbrelOS users can now set the notifications from the app's own settings screen. Nothing changes for
  Home Assistant: this release keeps the app on the same version as the pool.

## 0.1.17

- Notifications can now go to a **Webhook** as well as Discord, so a Home Assistant automation can send
  a message to your phone when a block is found or a best share is set. The message arrives as ready-made
  text and as separate fields. See "Notifications on your phone" in the documentation.
- Choose whose best shares are announced: list your addresses under **Announce best shares only for these
  addresses**. Blocks are always announced.
- New, and off by default: **Announce each worker's best shares**, to be told when any single machine beats
  its own record, with a setting for the smallest one worth a message.

## 0.1.16

- Home screen widgets for umbrelOS. Nothing changes for Home Assistant: this release keeps the app on
  the same version as the pool.

## 0.1.15

- An address you look up on a pool's page is now saved in your browser and listed under "Find a miner",
  so you do not have to enter it again. Each one has a Remove button. The list is kept in your browser
  only, per pool; the pool itself stores none of it.

## 0.1.14

- A miner's difficulty is now always a whole number once it is 1 or more. Some miners drop the fraction
  from the difficulty they are given, which had the odd share rejected as "low difficulty" (about one in
  several thousand). Difficulties below 1, for very small miners, are unchanged.

## 0.1.13

- The hashrate shown is now the average of the last 5 minutes (was 10), so it follows your miners more
  closely. To keep it steady over the shorter period, miners are asked for about 20 shares a minute
  (was 12); you will see each miner's difficulty settle a little lower than before.
- For apps that read the pool's API: hashrate over the last 1, 5 and 10 minutes for the pool, each
  address and each worker; the difficulty each worker is mining at and when it connected; and the
  HashForge version, at `/api/version`.
- The version is shown at the foot of every page.

## 0.1.12

- Coming back to a page is much quicker, above all on a phone. The page now retries several times a
  second for the first moments after you return, where it used to give up trying quickly and wait five
  seconds between attempts.
- "Reconnecting…" is now a small notice at the foot of the screen. The figures stay readable behind it,
  and it does not appear at all when the page gets straight back.
- A page left in the background is kept for 30 minutes (was 3), stops refreshing while nobody is
  looking, and shows fresh figures the moment you return.

## 0.1.11

- The hashrate chart is redrawn so it can be read on a phone: its labels no longer shrink with the
  screen, and tapping or hovering anywhere on it shows the nearest reading.
- The chart marks when each block was found and when the best share came in.
- New "Chance of a block" figures on every pool's and every miner's page, worked out from its live
  hashrate and the network's difficulty: per block, per day, per month, per year, and the average wait.
- New Calculator page that gives the same figures for any hashrate you type in.
- A tidier header on phones, and the figure tiles sit two to a row.

## 0.1.10

- Fixes the "duplicate share" rejections that 0.1.9 did not cure, found by recording what a Braiins OS
  miner really sends. A miner is never sent the same work twice: when its difficulty changes it gets a
  new job of its own, and every job now differs from every other, so repeated work is impossible.
- Fixes the same work being credited twice when two jobs between blocks happened to be identical.
- A share is judged by the difficulty its own job was sent with, so shares still on their way when the
  difficulty changes are accepted.
- A miner's difficulty is always sent together with a job. Some miners take no notice of it otherwise,
  which could push their difficulty far too high.

## 0.1.9

- Fixes "duplicate share" rejections that some miners (seen with Braiins OS) still had after each
  difficulty change. Work sent again after a change now carries a job number of its own, so the miner
  cannot mistake it for work it already has.
- Fixes "low difficulty" rejections in the first second after a fast miner connects. Shares still on
  their way from any difficulty replaced in the last 30 seconds are now accepted, not only from the one
  before the latest change.
- A miner's difficulty is steadier. It is no longer changed when the share rate is off target by no
  more than chance explains; a real change in the miner's speed is still followed.

## 0.1.8

- Every line in the app's log now starts with the service that wrote it: `[HashForge]`, `[Bitcoin]`,
  `[PostgreSQL]` or `[Redis]`.
- The pool's log says when work goes out to miners and why: when the node announces a block, when the
  pool's own check finds one, when the pool finds a block itself, and at each routine refresh between
  blocks (every 30 seconds).

## 0.1.7

- A pool you stop on the pool's admin page now stays stopped, through restarts and updates, until you
  press Start there. Before, a pool switched on in these options came back at the next restart, and a
  pool created on the admin page was deleted when stopped.
- The pool switches in these options decide which built-in pools exist; the admin page decides whether
  each one is running. Switch a pool off here to remove it. Switch it on again and it returns running.
- Pools created on the admin page can be deleted there once stopped.
- A stopped shared pool keeps the work its miners have handed in.

## 0.1.6

- New option, **Websites allowed to use the API**: list the address of a web page of your own so it can
  read the pool's JSON API from a browser without a "CORS" error. Nothing is allowed until you add one.

## 0.1.5

- Fixes "duplicate share" rejections after the pool changed a miner's difficulty. Some miners were
  made to repeat work they had already handed in; they are now given new work instead.

## 0.1.4

- Rejected shares are shown as a reject rate, such as 0.12%, with the count beside it. A count on
  its own only grows, so it looked worse the longer a pool had been running.

## 0.1.3

- A proper HashForge logo: on the app in Home Assistant, and in the pool's header and browser tab.

## 0.1.2

- Worker names can use letters and digits from any language, so a name like Gårdsrigg or 矿机一号 is
  accepted. The other characters allowed are still `.`, `_` and `-`.

## 0.1.1

- No longer marked experimental, after running on a real Home Assistant machine.

## 0.1.0

- First release: the HashForge pool, Bitcoin Core 32.1, Redis and PostgreSQL 17 in one app.
- Works with the bundled node or with a Bitcoin Core node you already run.
- The pool opens inside Home Assistant and can be added to the sidebar.
- The pool's records are included in Home Assistant backups; the blockchain is not.

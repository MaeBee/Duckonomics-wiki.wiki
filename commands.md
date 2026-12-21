# Commands

All commands are slash commands. Replies marked *private* can only be seen by you.

## Catching and your ducks

### `/catchduck`
Tries to catch a wild duck at the pond. Visible to the whole channel.

- Each attempt starts a **cooldown** (10 minutes by default, shorter with gear and buffs), win or lose. If you try
  again too early you get a private reminder with a countdown.
- The chance of catching a duck is **65%** by default (see [Catching](catching)).
- A new player's first 3 catches are guaranteed (see [Catching](catching#beginners-luck)).
- A successful catch earns **XP** (shown on the message). If it makes you level up, the message says so and lists what
  unlocked.
- A caught duck is stored as *pending*. The message has two buttons, only for you:
  - **Take it home** opens a pop-up to name the duck (leave it empty to name it after its breed). Needs a free
    place in your duck pens (20 to start, see [Shop](shop)).
  - **Let it go** releases the duck. It hands you peas as it leaves.

### `/ducks [page]` *(private)*
Your ducks at home, newest first, with their ID, size, weight and worth. The footer shows your page, how many ducks
you have out of how many your pens hold, and your pea balance.

- **◀ / ▶** turn the page.
- **🔎 Sort & filter** opens a pop-up with four drop-downs (your current choices are pre-selected):
  **breed** (any, hybrids of any mix, or one breed; a breed means ducks that are at least 85% that breed),
  **sex**, **genome** (sequenced or not) and **sort order** (newest, oldest, worth high to low, worth low to high, or
  name). The button turns green while a filter is on, and the list says what it's showing. Paging, renaming,
  releasing and inspecting all respect the filter. To reset, choose "Any" everywhere and the newest-first order.
- The **drop-down** inspects a duck on this page.
- **Rename** opens a pop-up with a drop-down of the ducks on this page and a name field.
- **Release** opens a pop-up with a drop-down of the ducks on this page (each shows the peas you'd get). Ducks that
  are nesting can't be released.
- **🧬 Sequence a genome** (only once you own the Genome Sequencer) opens a pop-up with a drop-down of the ducks on this
  page that haven't been sequenced. See [Sequencing](sequencing). Ducks also show whether they are sequenced or
  being sequenced.

### `/inspect [id]` *(private)* and `/show [id]` *(visible to the channel)*
A close look at any duck by ID. **The ID is optional:** leave it out and a pop-up lets you choose from your 25 newest
ducks at home (for older ones, use `/ducks` or type the ID). With an ID you can look at any duck, including ducks that have been released or belong to someone else: breed, sex,
colour, pattern, size, weight, worth, parents (by name), provenance (*Bred* or *Caught in the wild*), inbreeding if
any, and its status (at someone's home, released, nesting, undecided).

A duck's **genome** is only shown once it has been [sequenced](sequencing), and then only to its owner, or to
everyone once the duck has been released. If the owner uses `/show` on a sequenced duck, they are choosing to share the
genome with the channel.

### `/profile [player]` *(visible to the channel)*
A player's progress at a glance (yours, or the player you pick):

- **Level**, XP and a progress bar to the next level.
- **Ducks**: caught in the wild, bred, at home (out of what their pens hold) and released.
- **Best duck**: the most valuable duck they ever caught or bred (released ones count), with its ID, so anyone can
  look at it with `/show`.
- **Coming up**: the next couple of levels that unlock something in the shop, and what they unlock.

## Breeding

### `/breed [father] [mother]`
Pairs a drake and a hen. The two parameters are optional duck IDs (the IDs are shown in `/ducks`):

- **Both given:** the nest starts right away, no pop-up (so no feed can be added this way).
- **One given:** the pop-up opens with that parent **fixed** (shown as text) and a drop-down only for the other one,
  plus the feed choice.
- **Neither:** the pop-up has a drop-down for each parent, plus the feed choice.

The pop-up lets you choose a **drake**, a **hen** and, if you own any, a **breeding feed** (optional).

- Both ducks must be at home and not already nesting. You can only have **one pair nesting at a time**, and there
  must be room at home for the duckling.
- The pair nests until the egg hatches (30 minutes by default, faster with the incubator). The nest is announced in
  the channel. Nesting ducks can't be released or bred again.
- The hatched duckling is announced in the same channel, mentioning you, with **Keep it** (name it) and **Let it go**
  buttons, just like a catch. Hatching earns **XP**, and a level-up is announced there too.
- If the two ducks are related, the announcement warns you. See [Breeding](breeding).

## Shop

### `/shop` *(private)*
Three pages: **Buildings**, **Gear**, **Supplies** (consumables and, once you have the Feed Station, breeding feeds).
Pick something from the drop-down to buy or upgrade it.

### `/inventory` *(private)*
Your level and XP bar, what you're wearing, your total bonuses (catch chance, cooldown, mutation, peas, hatch time, luck, XP), active buffs, and
what's in storage. Drop-downs let you **wear** gear, **use** a consumable, or **take off** a piece.

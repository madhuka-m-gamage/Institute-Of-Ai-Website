# Gold example

A reader asked: "Explain what a nightly backup job is and what it changes, in a simple way, with a practical example, diagrams, graphs and GIFs." The topic and every number here are made up. Match the tone, order and length; don't copy the topic or the figures.

---

A nightly backup job is a helper that copies your shop's records somewhere safe while you sleep. Think of photocopying the day's order book and locking the copy in another building.

**What is it?**
It is a small program on a timer. Each night it gathers your records, packs them into one file and sends that file to a second place.

**What it does for you**
1. **Orders:** every order and its status is copied.
2. **Customers:** contact details are copied, locked with a password.
3. **Photos:** product pictures are copied only when they change.
4. **Report:** a short note says whether last night's copy worked.

The first picture shows how the data moves. The dots play on a loop, like a GIF.

`[Visual 1: animated flow, recipe 1: three sources → backup job → safe storage → report]`

In short, the job gathers your records and puts a spare copy somewhere else.

**A practical example**
Say someone deletes last week's orders by mistake on Thursday afternoon. Click through the story below.

`[Visual 2: stepper, recipe 2: Wednesday night copy → Thursday mistake → you restore → orders are back]`

The point is that you lose at most one day of work, not the whole week.

**How big is each part?**

`[Visual 3: bar list, recipe 3: three file sizes against the storage limit]`

Photos take up most of the room, so that is the part to watch.

**What it affects, and what it doesn't**
- **Your shop website:** nothing changes for customers.
- **Cost:** a little storage space each month.
- **Privacy:** customer details leave the shop computer, so they are locked first.
- **Day to day:** you do nothing unless the report says a copy failed.

To run a copy by hand, type:
```bash
./backup.sh --now
```

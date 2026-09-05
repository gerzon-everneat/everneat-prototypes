# R1, explained very simply

*Everything below is a true story about the cleaning app. Told with small words.*

---

## First, who is in the story

- **The cleaners.** They go to houses and clean them.
- **Vero.** She sits in the office. She tells the cleaners where to go.
- **The app.** A little helper on the cleaner's phone.
- **The customer.** The person whose house gets cleaned.

---

## What R1 wanted to do

R1 is a to-do list with **five wishes** on it.

Right now, when something goes wrong, a cleaner **sends Vero a text message**. Vero reads it. Vero types to somebody else. Vero is a **messenger pigeon**, all day long.

R1 says: *let the app know these things, so Vero can stop being a pigeon.*

The five wishes:

1. **"I can't come today."** The app should hear this and find another cleaner by itself.
2. **"I'm running late."** The app should know, and tell the customer when you'll get there.
3. **"Yes, I'll take that job."** The app should know if a cleaner said yes. And poke someone if nobody says anything.
4. **The supplies form.** A page where a cleaner asks for a new shirt, or more soap.
5. **The money page.** Show a cleaner what they earned, clearly.

Good wishes! So we went and looked at the real app to see how much was already built.

---

## What we found when we looked

### Problem 1: The ladder that isn't there

The plan said the "find another cleaner" part was **already designed**. Like saying *"don't worry, the stairs are already built, just walk up."*

We looked. **There are no stairs.**

There is nothing in the app that picks a next cleaner, asks them, waits, and then asks someone else. Not a single piece.

*Why this matters:* this was supposed to be the easy part. It is actually the biggest part.

**Good news:** we did find some helpful bricks lying nearby. One of them already knows **which cleaners are free right now** (it even knows about days off and work hours). So we are not starting from nothing. We just have to build the stairs ourselves, using those bricks.

---

### Problem 2: "I'm running late" is just a sticker

The plan said this was a real thing the app understands.

It is not. When a cleaner taps "running late," the app sends **one sentence** to the customer:

> "Heads-up from your cleaner: running a little late."

That's it. That's the whole thing.

The app **never asks "late by how much?"** So nobody knows if you're 5 minutes late or 2 hours late. The app doesn't write it down anywhere. It's a sticker that says "oops," not a real fact the app remembers.

---

### Problem 3: "Yes I'll take it" doesn't exist at all

We searched everywhere for it.

There is **nothing**. No button. No place to write down that a cleaner said yes. Not even an empty box waiting to be filled.

Right now Vero picks a cleaner, and that's that. The cleaner never gets to say yes or no.

Out of all five wishes, this is the one with **the least already built**.

---

### Problem 4: The supplies form is missing

The plan said, with confidence: *"We found it! It's already designed. Just copy it over."*

We looked in every single folder. Both projects. All the old drawings. Every saved document.

**It is not there.** Not one trace of it.

*It's like a treasure map that says "the treasure is right here" — and you dig, and there's just dirt.*

Somebody definitely made it once. But nobody can find it now. So "just copy it over" is not a plan, because there is nothing to copy.

---

### Problem 5: The money page shows the wrong number

This is the biggest one. Take your time with this bit.

When someone books a cleaning, the app **guesses** how long it will take. Let's say it guesses **6 hours**.

The money page then says: *"You earned 6 hours of pay."*

But it never looks at **the clock**. It never checks how long the cleaner **actually** worked. It only ever looks at the guess.

**And now the really bad part.**

Sometimes **three cleaners** go to one big house together. The app says the job is "6 hours of work" — meaning 6 hours of work *shared between them*. Three people, so about **2 hours each**.

But the money page gives **each one of them** the full 6 hours.

So three people each get paid 6 hours, for a job where each worked 2.

*Imagine you and two friends share one pizza. Then someone hands each of you a whole pizza and says "here's your share."*

You confirmed this one is a **real mistake**, not on purpose. It is about money, and it is happening on every group job. That's why the money page can't proudly show its arithmetic yet — it would be showing everyone a number that is wrong.

---

### Problem 6: Two broken things hiding each other

This one is sneaky, and it's the best story here.

There is a page in the office that shows **everybody's pay**. Every cleaner. All their money. All in one list.

**Broken thing number one: the door had no lock.**

The office pages normally have a little guard who checks: *"Are you the boss? No? Then you can't come in."*

For this pay page, **somebody forgot to put the guard there.** Four doors right next to it all had guards. This one didn't.

That means a *cleaner* could open it. Or a *customer*. And see **everyone's** pay.

**Broken thing number two: the door was jammed shut anyway.**

Here's the funny part. The page was also broken in a completely different way, so it just fell over whenever *anyone* opened it. Even the boss.

Two languages inside the app were counting differently — like one friend counting "one, two, three" and the other counting "uno, dos, tres" — and when they tried to work together, they crashed.

**So put those together:**

Nobody actually got in — because the door was jammed. It looked fine.

But if someone had come along and simply **unjammed the door** (a totally normal thing to fix!), they would have opened a door **with no guard behind it**. And then everyone's pay would have been visible to everyone.

*Two broken things were quietly covering for each other.* Fix only one, and you get a real problem. That's why we fixed **both**.

---

## What we fixed

We fixed the sneaky one, because it was about people's private pay.

1. **We put a guard on the door.** Now only the boss and the office can see the pay list.
2. **We put the guard in the right place.** Not on that one door — on the **hallway** all five doors open onto. So if someone adds a sixth door tomorrow, the guard is already standing there. (Putting it on each door is how the first one got forgotten.)
3. **We unjammed the door.** We made both sides count the same way. The pay page works again now — which also means the **office's own pay page was broken this whole time, and now it isn't.**
4. **We wrote a little test that checks it.** It pretends to be a cleaner, a customer, and the boss, and knocks on the door three times.

The test says:

```
PASS  Provider  want 403, got 403   (a cleaner is turned away)
PASS  Customer  want 403, got 403   (a customer is turned away)
PASS  Owner     want 200, got 200   (the boss still gets in)
```

All three good. The test stays in the project, so if someone ever removes the guard again, the test will shout.

---

## What we still need you to decide

Four things. Nobody can build these until you say.

1. **The group-pizza problem.** Should each cleaner on a group job be paid their *own* hours? (You said it's a mistake — so now: what's the right number instead?)
2. **Where did the supplies form go?** Is it in a drawing program, or an old chat? Or should we just draw a new one?
3. **When we ask a cleaner "do you want this job?" — who do we ask first?** The closest one? The one with the best stars? Whoever's turn it is? The plan never said.
4. **How long do we wait for an answer** before asking the next person? Five minutes? An hour?

---

## The short version

- The plan said the hard part was already built. **It wasn't.**
- The plan said the supplies form existed. **It doesn't.**
- The money page pays people for **guessed** hours, not real ones — and gives every person in a group the **whole group's** hours.
- The pay list had **no lock**, and was **also broken**, and the broken part was hiding the missing lock.
- **We fixed the lock and the broken part.** Both. And left a test watching them.
- Everything else needs **your answers** first.

---

*The grown-up version of all this, with the exact file names and line numbers, is in `R1-PLAN.md` right next to this file.*

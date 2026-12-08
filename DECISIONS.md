# Decisions

Running notes on why things are the way they are, so we can answer "why did
you do it that way" without trying to remember six weeks later. Oldest first.

---

**2026-09-20: TypeScript, not JavaScript**

The README said JavaScript and our presentation said TypeScript. We went with
TypeScript, because that is what we presented, and because having our row
shapes written down catches mistakes before the code runs.

---

**2026-09-20: Vercel only, dropped GitHub Pages**

GitHub Pages only serves static files, and our scoring endpoint is a Python
function, so it cannot run there. Vercel serves the React app and the Python
function out of the same repo.

---

**2026-09-20: No router**

> Reversed on 9 October. There is a router now, in the URL hash.

Five screens and one user. One piece of state for the active view does the
same job. A real router would also need a catch all rule on Vercel so a
refresh does not 404, and that rule can swallow requests meant for our Python
endpoint.

---

**2026-09-20: One ranking engine, three configurations**

Parking, study spots and events looked like three features. They are the same
thing: drop the impossible candidates, score the rest on a few factors, sort,
explain the top few. So we wrote one `rank()` function and gave it different
filters, factors and weights per feature. The distance math only gets written
once.

---

**2026-09-20: Rule based scoring, not machine learning**

We have no real usage data, so a model would be learning from numbers we made
up, and it could not explain its own output. Every card in this app has to say
why it was picked, so a weighted average of factors we chose is the better
answer.

---

**2026-09-20: Every factor scaled to 0 to 1 before weighting**

Walking minutes go up to 20 and fullness goes up to 100, so adding the raw
numbers lets fullness decide everything. We scale first, against fixed anchors
we picked rather than against the best and worst in that day's list. Scaling
against the list makes the top result read as 100% every time.

---

**2026-09-20: Permit type is a filter, not a scoring factor**

As a factor, an empty employee lot could outrank every lot we are allowed to
use, and the app would send a student somewhere they get ticketed. Impossible
options come out before anything is scored.

---

**2026-09-20: The scoring service does not touch the database**

The browser already read the rows as the signed in student, so it sends those
rows to the Python function instead of the function fetching them itself. If
Python queried the database it would need its own credentials, and a server key
ignores all of our access rules. The downside is that we trust the browser to
send real rows, which is fine here, because the service writes nothing.

---

**2026-09-20: Two TypeScript checks turned off**

`noUnusedLocals` and `noUnusedParameters` are off in tsconfig.app.json. They
fail the build on half finished code that runs fine. Everything else in strict
mode stays on.

**Reversed on 30 October, see below.**

---

**2026-09-20: Replaced the .gitignore**

The repo had the Unity template, presumably whatever GitHub suggested when it
was created. It ignored Blender files and did not ignore `node_modules`, `dist`
or `.env`. A key committed once stays in the history forever, so I fixed this
before we connected anything.

---

**2026-09-20: All data is seeded, and the UI has to say so**

We are writing a typical fullness pattern by day and hour ourselves. That is
fine as long as we never imply it is live. Wording rule: always "typically" or
"usually" with the hour named, never "currently", "live", or a bare count like
"23 spaces left".

---

**2026-09-20: CSUF does publish live counts, and we are still seeding**

I found the campus parking availability board, which shows free spaces for the
four structures and S8/S10 with a timestamp. So "there is no data source" was
wrong and we fixed the README.

We are still seeding. It is a web page and not an API, so we would be parsing
HTML that changes whenever they redesign it, and it would fail in front of the
class. Instead we took the real lot names and capacities off the board and
started recording readings at different times to shape the seeded curve. Live
integration is the obvious next version.

---

**2026-09-20: How we are using AI**

The professor allows it. Our rule is that nobody merges code they cannot
explain. Write the first version of anything new by hand, then let AI help with
the repeats. The scoring engine, the database design and the access rules are
ours.

---

**2026-10-01: Clubs come from TitanLink, not from us**

> Partly superseded later the same day. Keeping only the Active ones was the
> wrong call. See the entry on the registration roster.

I replaced the eight made up clubs with real ones pulled by hand from CSUF's
student organization directory. Names, summaries and categories are theirs,
stored word for word. Nothing fetches it at runtime, so there is nothing to
break later.

One trap worth writing down: the paging endpoint needs a stable sort, or the
pages drift between requests and some orgs come back twice while others never
come back at all. The total still looked about right, which is why it took a
while to notice.

---

**2026-10-01: The club list comes from the registration roster**

We shipped 66 clubs and that was wrong. Student Life and Leadership say there
are over 300, and Bhavy spotted straight away that most of his were missing.

The mistake was curating. "Active" in the directory only means the page is
still live, not that the org is registered this year, so I filtered to Active
and then hand picked 66 across a spread of interests. That is a judgement
nobody asked us to make and it quietly cut four fifths of the campus.

Student Life and Leadership publish the list that does answer it: 320 orgs, all
re-registered as of 22 September. So the roster decides who is in and TitanLink
supplies the detail. Three names had to be matched by hand because the two
systems write them differently, which matters more than it looks, because the
event seed joins clubs by name.

---

**2026-10-01: Their categories and our tags are separate columns**

TitanLink's categories are broad, like "Technology", and our matching needs
narrower things like ai or cybersecurity. So clubs has both: their categories
exactly as published, and our own tags.

Keyword matching needed more care than I expected. "Collegiate Program" matched
software-engineering and "we aim to provide" matched ai, so I dropped
"programming" as a keyword entirely, since in student org writing it nearly
always means events.

---

**2026-10-01: Parking occupancy is calibrated against real readings**

The occupancy curve used to be one time of day shape with a per lot offset
derived from the length of the lot's name, which is no information at all. I
took readings off the campus board and set the per lot numbers from those.

The useful surprise was that the weekday and weekend shapes are not the same
curve scaled down. On a Thursday afternoon Eastside South was nearly full
because it is closest to the academic buildings, while State College sat at
43%. On the Sunday reading every structure was almost empty except S8 and S10,
which are beside the stadium and the gym. My first attempt applied the Thursday
numbers to the weekend and had Eastside more than half full on a Sunday.

Six readings is not much, and only Sunday was sampled on the weekend side, so
Saturday is an assumption. The employee, resident and hourly lots are not on
that board at all and their numbers are guesses. The parking screen says so.

> This entry originally covered the Sunday and the Thursday only. The Friday
> reading came later, on 30 October, and gave Friday its own shape, and weekday
> evenings got their own on 3 November. The seed carries four columns because of
> those two.

> Superseded on 5 November, after a refit. Both 1 October readings are excluded
> now rather than fitted, because the Eastside South closure moved the campus
> they describe.

---

**2026-10-01: The scorer reads the day of the class, not today**

The occupancy lookup matched on hour alone, so asking on a Friday evening about
a Monday class read Friday's row, and whichever day came first in the list won.
It matches on day as well now, worked out from today plus how many days ahead
the class is, so nothing new has to be passed in from the front end.

The same blindness was in two other places. The arrive by time returned nothing
for a class whose time had already passed today, and the countdown rendered a
Monday class as "2100 min". There are tests for the Friday to Monday case now,
because it is the one a teammate is most likely to click on a weekend.

---

**2026-10-01: Seed files run in a fixed order, and events check themselves**

Four seed files now instead of one, so the order matters, and it is written at
the bottom of seed.sql.

Removing the made up clubs broke the events seed and we nearly missed it. The
events join clubs by name to pick a host, so when the names changed, eleven of
the twelve events were silently dropped and the insert still reported success.
There is a check at the end of the file now that fails if the count is wrong. A
seed that can lose rows without saying anything is worse than one that fails.

---

**2026-10-09: Rebuilt the parking lots after finding the data was stale**

Someone asked whether the Directions button goes to the right place. Checking
it turned up something worse than a bad link: CSUF renamed every lot in summer
2025 and numbered them against the campus entrances, and the campus map's
locations.json has not caught up. That file is where we built the lots from.

Three things were actually wrong. The two Eastside structures were swapped, so
the app sent you north when it said south. S8 and S10 were listed both as
themselves and under their old names, so the same parking was offered twice.
And the Visitor Lot does not exist: visitors buy an hourly permit and use an
hourly zone, so that row was one we invented.

The lots come from the parking map now, and capacity is null wherever CSUF does
not publish one. The permit column became an array in the same pass, because
the structures take student, employee and visitor permits at once and one value
per lot cannot say that.

---

**2026-10-09: We have a router after all, in the URL hash**

Reversing the 20 September decision, which was right at the time. Three things
changed: there are six screens now, Back was doing nothing, and we want to send
each other links to the screen we are looking at.

The old objection was that real routes need a rewrite rule on the host. Hash
routes do not, because everything after the # never reaches the server.
`useHashRoute.ts` is about sixty lines and no dependency. A hash that is not one
of the six leaves the screen alone rather than bouncing to the dashboard, which
is what kept catching us out while testing.

---

**2026-10-09: CSUF's own colors, and one font**

The interface was stock Tailwind grays and looked like every other project. It
uses the campus navy and orange now, read off fullerton.edu. Two oranges,
because the bright one only manages 2.9:1 on white, so it is for fills and
anything orange carrying a word uses a darker shade.

The stock Tailwind palettes are switched off in the `@theme` block. The trap
there: a leftover class like `bg-gray-100` then generates nothing at all and
fails silently rather than erroring, so it has to be caught by reading the
built CSS.

IBM Plex Sans comes from Google Fonts and falls back to the system sans, so a
slow campus network costs a font swap and not a broken page.

---

**2026-10-11: Walks are measured from the right day now**

Every distance was measured from the building of your next class. That is right
for parking, because the next class is the whole reason you are parking, and
wrong for everything else.

On a Friday afternoon your next class is Monday morning, so a study spot across
the road was scored on how far it is from Monday's lecture hall. The arithmetic
was fine. It was answering a question nobody asked.

Each day is looked at on its own now. The anchor is the class nearest in time
that day, and only if it is within three hours. Spots use today, events use the
day the event is on, parking still uses the next class.

When nothing anchors a day, the walk does not get a vote. My first version
picked the middle of campus instead, which was worse than it sounds: it is a
real coordinate, so it produced a confident ranking of whatever sits nearest
the arithmetic center of campus. On a Sunday that put the library top at 100%
for no defensible reason. Now the walk scores a flat half and the card says
nothing about it at all.

---

**2026-10-23: Sign in is Supabase, not Firebase**

> Superseded the same day. The reasoning below is sound and the conclusion was
> still reversed. See "Firebase after all". Left in, because a decisions file
> that quietly rewrites itself is worth nothing.

The plan said Firebase Authentication. I changed it after reading our own
schema.

The whole access model is twelve row level security policies, and they turn on
claims out of the token Supabase issues. A Firebase login produces a Firebase
token, which Postgres has never heard of, so a signed in student would read
nothing from any of the eight tables. Making it work means taking Supabase's
JWT secret, minting our own tokens with it, and hosting that somewhere the
browser cannot reach. That is a service we would have to write, for a login
button.

What it costs: Bhavy was going to wire Firebase up, so his task becomes
configuring the Supabase side, which is a dashboard job rather than a coding
one.

---

**2026-10-23: Two sources, one set of function names**

`campusData.ts` used to be the sample campus and nothing else, with a comment
promising that swapping in real queries later would only change that file. It
mostly held. Every read and write asks who is signed in now: a student with an
account gets their own rows, and the demo gets the arrays in the file.

Eleven files read campus data through it and three needed nothing at all. The
honest exceptions are about timing rather than shape. `recommend.ts` was
restructured because it fetched in two rounds and a sign in could land between
them, which is a problem only a real query has, and three screens had to start
reloading when the session changes. So the promise held for the shape of the
data and not quite for when it arrives.

It is all or nothing, which matters. Building ids tie the tables together, and
the sample rows use readable ones like `b-cs` while the database generates
uuids, so a screen holding half of each would join nothing to anything.

Keeping the sample rows rather than deleting them is deliberate. The deployed
demo has no account behind it and still has to work for a marker, and anyone who
clones the repo without a project of their own gets a working app instead of a
stack trace.

One thing genuinely changed for callers: a write can fail now. Saving a profile
used to assign a variable, and it is a round trip today, so saving, adding a
class and removing one all report what happened on screen.

---

**2026-10-23: A new account is half empty, and we leave it that way**

Signing up gets us an email, a password and maybe a name. It does not get us a
parking permit or a noise preference, and both of those are nullable for
exactly that reason.

The easy thing would have been to default the permit to student and the noise
preference to the middle. We did not, because both would be the app making up
an answer and then ranking somebody's whole day against it. A student permit
would send an employee to a lot they get ticketed in.

So not knowing stays not knowing. With no permit the parking screen comes back
empty and says the permit is why. With no noise preference every spot scores
the same on noise and the other factors decide. Same rule as the walk anchor:
returning nothing beats returning a confident number built on nothing.

---

**2026-10-23: The map draws circles, and it arrives late**

Leaflet's default marker is a PNG it fetches by a relative path, which a
bundler moves, so the usual fix is importing the image files and rebuilding the
icon by hand. We draw circles instead. They are SVG, there is no file to go
missing in a build, and the colour can carry which marker is the recommendation
and which is your class.

Leaflet is only wanted by the parking screen, so it is fetched when somebody
opens it. That took a useful chunk off the first load.

The map is hidden from screen readers and is not a tab stop, because everything
on it is already in the list above it in words. Getting that true took more than
it looked: switching the keyboard option off drops the container out of the tab
order, but Leaflet's zoom buttons are real links and stayed focusable inside a
region marked hidden, which is the worse version of the problem. The buttons
are off now and the map fits itself to the markers anyway.

---

**2026-10-23: Proved the access rules with two accounts**

> About the Postgres design, which the project no longer uses. The work stands.
> The findings are about `db/schema.sql` now.

The README claimed that row level security meant a student can only ever read
their own profile and schedule, and nothing had tested it, because testing it
needs a database and two accounts.

I ran it against a throwaway Postgres instead of waiting. Supabase's `auth`
schema is not something you can install, so I stubbed it. One thing had to be
added that is not in the repo: Supabase grants permissions to its roles for
you, and a bare Postgres does not, so without the grants every query fails
before a policy is ever consulted.

Twenty two checks, all of which hold. The ones worth keeping: a fresh profile
really does come out with no permit and no noise preference. Alex sees one
profile and one schedule, both his. Jordan's profile is not merely unwritable,
it is invisible, so the update reports success and changes nothing. A logged out
visitor sees zero of everything, and the campus tables are readable and not
writable.

The limit is worth being plain about. This proves the policies, not the sign in.
`auth.uid()` was mine rather than Supabase's, so the path from a real token to a
real query stays untested.

---

**2026-10-23: Row level security goes beside each table, and the file checks itself**

> Also about the Postgres design. The Firestore equivalent is in the Firebase
> entries below.

Running only the first half of schema.sql against a real Postgres and then
reading the tables as the anonymous role returned every student's name, major,
interests and whole week of whereabouts, all of it rewritable, with the key
that ships inside the JavaScript bundle.

The file had all eight `enable row level security` lines together in a block at
the end. Stop before that block and you have eight working tables with no
security on any of them. What makes it worse than an ordinary half finished job
is that there is no symptom: every query succeeds, every screen fills in, and
the one guard the app has looks for an empty table, which is what a missing
policy looks like rather than a missing `enable`.

Two changes. Each table switches it on in the line directly under its own
`create`, so the two cannot be separated by stopping early. And the file ends
with a block that counts the unprotected tables and the policies and fails if
any of it is wrong. I checked both ways: a full run passes, and a run cut off
early refuses with a message naming the section that did not finish.

---

**2026-10-23: The app starts again when the person does**

Firebase keeps auth state in step across every open tab, so a tab sitting on
the dashboard can be handed a different account without anybody touching it,
and the loaders keep showing the last answer until the next one arrives.

In that window the screens blended two people. The account menu, which exists
to say which account you are in, showed one student's name above another's
email. The hero card paired one student's next class with the other's parking
time. Worst of the three, the profile form still held the previous person's
details with Save enabled, and pressing it wrote them into the new account's
row, which that account's own policies naturally allow.

Fixed in one place rather than nine: the whole signed in app is keyed on who is
using it, so a change of person remounts it and every stale answer goes with
it. It also cannot be forgotten by a screen added later.

---

**2026-10-23: Firebase after all**

Reversing the Supabase decision above. The argument against Firebase was not
wrong so much as narrower than it sounded.

The argument was that the access rules depend on a token Supabase issues. That
is true, and it is a fact about Firebase plus Supabase, not about Firebase.
Firebase Auth with Firestore behind it is a coherent stack, it is free for the
two ways we sign people in, and it is what we agreed to in the first place. The
better reason is the second one: Supabase puts a free project to sleep after
about a week of nobody touching it, and for something we demo every few weeks
that means a dead database at exactly the wrong moment.

Three things it costs. Eight tables, twelve policies and five seed files stop
being what the app talks to, though they stay in `db/` because that is where the
campus data was written down with its sources. Occupancy had to change shape,
because Firestore charges per document read and the grid as rows would have been
over a thousand reads for one look at the parking screen. And joins do not
exist, so a building's name is copied onto every spot, which means the seed is
the only place those names can drift.

Two things are better. Firestore denies anything the rules do not allow, the
opposite default from Postgres, so the half-run schema bug above cannot happen
here. And Google sign in is a popup rather than a redirect, so it never touches
the address bar.

One thing is worse on the free plan. Postgres created a profile row with a
trigger the moment the account existed. Firebase's equivalent needs a paid plan,
so the app writes that document itself the first time somebody signs in.

---

**2026-10-23: The sample campus moved into a file of its own**

`src/lib/campusRows.ts` holds every sample row, with no imports except types.
Three things read it: the demo, anyone running this without a project, and the
seed script that loads a real one.

That last one is why it had to move. The seed runs under Node, and the file it
used to live in reaches for Vite's `import.meta.env`, which Node cannot load.
Copying the rows into the seed script would have meant two copies of 320 clubs
and a week of occupancy figures, drifting apart quietly.

---

**2026-10-23: Nothing fetches on the clock any more**

Firestore charges per document read, which turned a habit that cost nothing on
Postgres into a bill, and then into an outage.

Three things on the dashboard passed the minute tick into their loaders, so
each went and fetched the same documents once a minute whether or not anything
had changed. The worst was the Coming up rail, which reads the scored events,
so every minute it was a whole round of recommendations and a request to the
scoring service, to notice that an event starting at half past had started.

One tab left open would have eaten the day's free read allowance in about four
and a half hours, and on the free plan Firestore does not bill you when you run
out, it stops answering until midnight. The app would have died partway through
a demo for no reason anybody in the room could see.

What those three actually depend on is the hour, not the minute, so they key on
the hour now. The schedule table does need the minute, because it says whether
you are in a class, so it fetches once and works the statuses out again on the
tick. The general shape of it: the clock changing is a reason to recompute, not
a reason to refetch.

---

**2026-10-23: A place can be shut on a day, not just at an hour**

The spots filter only ever looked at the clock. It read one opening time and one
closing time, and those held the Monday to Thursday hours, so every day of the
week looked like a Monday.

In practice: nearly every food place on this campus publishes no weekend hours
at all. On a Saturday the app offered all sixteen, each with a match score and a
walk, while the opening hours printed on the same card said they were shut. The
one screen that answers "where can I go right now" was confidently wrong every
weekend.

Hours are stored by day now, and a day that is not listed is a day the place is
shut, which is the point of the shape. One row has no day information at all:
the library's group study rooms, whose note gives a time and nothing else. My
first attempt handed them all seven days at that time, which had the app
offering a room on a Sunday evening inside a building that shut at five. Same
mistake, same screen, in the one row filled in by hand rather than derived. A
reviewer caught it.

The scorer still takes one pair of times, because which day it is is a question
the caller has already answered. What it gained is a flag for shut today, which
has to be separate from having no hours on file: the first is a reason to hide a
place and the second is not.

---

**2026-10-23: What reading the Firebase work again turned up**

I read the migration through three times the day it was written. Two of these
are things no amount of clicking the app would have shown.

**The deploy command did not work.** Everything said
`firebase deploy --only firestore:rules`, and there was no firebase.json, which
is what points that command at a file, so it deployed nothing and the whole
security model was a file in a folder. The failure is silent either way: the app
behaves identically whether the live rules are this file, an older paste, or the
console's test mode, which is open to the world.

**Signing up lost the name.** Firebase tells every listener about a new account
before the create call returns, and at that moment it has no name, because the
name is a second call. Four screens ask for the profile the instant a session
appears, so the document was created in that gap with nothing on it, and because
it then existed, it stayed nameless forever.

**Leaving the demo ended somebody else's session.** Sign out called Firebase,
which clears the session for the whole browser, so leaving a demo in one tab
dropped a signed in student out of another.

**The validators checked values, not shape.** A document has whatever you put in
it, so six field checks said nothing about a seventh, and a browser could park a
megabyte on a profile.

**And a profile could not be deleted**, on the reasoning that removing an
account is an account thing. It is, and Firebase cascades nothing, so a
withdrawn student's week of whereabouts sat at a path nobody could reach.

There is a test suite for the rules now, and I broke them on purpose five times
to check each break was caught, because a suite that cannot fail is worth
nothing.

---

**2026-10-27: Events stopped having dates**

An event was a row with a `starts_at` on it, which is the obvious shape and the
wrong one for made up rows. The timestamp was right on the day the seed ran and
wrong two weeks later, so the Events screen came up empty unless somebody had
remembered to re-run the seed, with the admin key on the laptop, before the demo
started.

Nothing caught it, and that is the part worth remembering. The demo that needs
no account builds its own dates at page load, so it always looked right. The
half that was broken was the half you only see after signing in, which is not
the half you check when you are in a hurry.

Firestore holds a day offset, a time of day and a length now, and
`eventDates.ts` turns those into a start and an end when the row is read. The
sample rows and the Firestore rows go through the same function, so the two
halves can no longer disagree, which is the thing that hid the bug. There is a
suite that reads the dates at fixed points, two of them in the past, and either
side of the November clock change.

---

**2026-10-28: Reading the whole thing before the demo**

With the demo coming I read the whole codebase again rather than only the parts
we had just changed. Five things came out of it.

One event document left in the old shape took out four screens at once with a
raw error, because one bad row threw for the whole collection. The distance
function returned a 500 for two points on opposite sides of the planet, where a
rounding error made the argument to a square root negative. The arrive by time
wrapped past midnight, so a long walk answered a nine o'clock lecture with
"leave at 16:05". The profile rules capped how many interests you could have and
said nothing about what was inside them. And one of the rules tests cleared the
database halfway through its own run, which left every test after it checking an
empty database and passing for the wrong reason.

That last one is the one to remember. We had been treating that suite as proof
the rules worked, and for the back half of it we were proving nothing.

Each of the five has a test on it now, and I put the bugs back to check the
tests failed. Two did not fail on the first attempt: one assertion worked out
its expected value with the same arithmetic as the code it was checking, so
changing the code moved both sides.

---

**2026-10-30: Friday gets its own parking curve**

The occupancy model had one weekday shape, fitted to the Thursday readings. A
Friday reading off the board showed it was badly wrong: it said Eastside North
was nearly full at midday when the board said 18%, and the order of the lots
inverts, since Eastside North is the busiest structure on the Thursday and the
emptiest on the Friday. Far fewer classes run here on a Friday.

So Friday carries its own shape. Honest limit: that rests on one reading at one
hour, so its midday level is measured and the rest of its day is not.

This is also why `campusRows.ts` no longer mirrors `db/seed.sql`. That file is
the previous Postgres design, nothing runs it, and it has no Friday branch.

---

**2026-10-30: Those two checks turned back on**

The reasoning above was about writing the thing. It is written now, so the cost
it was avoiding has gone, and what is left is the part it was wrong about: they
do catch things we care about.

Turned on, `noUnusedLocals` immediately found a dead `useCampusHour()` call in
Dashboard.tsx. Worse than the dead line was the nine line comment above it
explaining why there were two clocks, which there no longer were. That is
exactly the kind of comment a reader trusts, and it would have had somebody
explain the screen wrongly. A parameter that genuinely has to stay unused gets
an underscore, which both checks ignore.

---

**2026-11-03: Weekday evenings get their own parking curve**

The same thing happened again, at the other end of the day. Every reading the
model was fitted to is a midday one, and nothing measured an evening.

A Tuesday reading at 18:14 showed the weekday curve treats six in the evening as
the tail of the midday hump and has the campus nearly emptied by then. It was
out by about 35 points on average. Eastside South is the part that matters: it
is the fullest structure of the weekday afternoon, and the curve carried that
forward and called it the fullest in the evening too, when the board had it at
1.5%. A base that is low can be shifted. An ordering that inverts cannot.

**Eastside South is deliberately left out of the evening, and that is the part
worth reading.** It is the only facility that did not change at all between the
two evening readings: around 190 cars left campus in those 32 minutes and none
of them left Eastside South, while a thousand drivers sat next door in Eastside
North, a shorter walk to the academic core. Nobody queues for the fuller one. So
the board was not recording low evening demand, it was recording a structure
that was not taking cars.

Writing that in as a demand offset is what my first version did, and it made the
app rank Eastside South the best evening parking on campus four days a week.
That is advice to drive to a gate that may be shut. There is no evening row for
it now, so the card says "no typical reading for that hour".

Honest limit: both evening readings are the same hour, so 18:00 is the only
measured level, and only a Tuesday was sampled.

> Superseded by the 5 November refit, which moved Monday to Thursday onto a
> measured level per lot and left the 1 October pair out of the fit.

---

**2026-11-03: App Check, and why it is reCAPTCHA Enterprise**

The scoring endpoint has no sign in of its own, and the rules let any signed in
account read the whole campus, so what neither of those stops is a script with a
free account hammering either one. App Check is the answer: the database can
tell which requests actually came from this app.

I chose reCAPTCHA Enterprise over the classic provider. Classic works and went
in first, but the console marks it deprecated, and a project nobody is going to
maintain after this term should not be built on something with an end date. I
also rejected doing nothing, which was tempting because the free plan stops
serving rather than billing, so the worst case is a dead app rather than a bill.
Dead on the morning it is being marked is bad enough.

It is optional on purpose. `firebase.ts` returns early when there is no site
key, so a clone with no key of its own still runs, which is the difference
between a grader being able to start the app and not.

I sequenced monitoring before enforcement deliberately. Turning enforcement on
first would have locked out the demo account and every clone at once, with no way
to see which requests were failing. Enforcement is on now, and both the live
site and a local dev server were checked with it on, because they use different
keys.

Registered debug tokens are the sharp edge: one is a permanent bypass for anyone
holding the UUID, and it gets printed to the browser console. Now that
enforcement is on they have no job left, so taking them off the project is a
console errand still outstanding.

---

**2026-11-03: Three changes to the scorer out of the review round**

The walk plausibility filter now runs on spots and events, not just parking. The
old comment argued they did not need it because their coordinates come from a
building the browser looked up. True of our own screens, and not true of the
endpoint, which anything on the internet can post to. My first attempt measured
the candidate against the parking destination for all three, and spots and
events print a walk measured from the class instead, so it let a bad spot
through and dropped a good one.

An event with no tags is scored at a stand in rather than having its tag weight
shared out. Redistributing meant a tagless event was judged only on walk and how
soon it starts, which are near maximal for almost every event, so it beat events
that actually matched the student.

Reads and writes now say when the network is gone. A Firestore query resolves
from an empty cache offline instead of rejecting, so a dropped connection used to
render an empty week as a fact, and a write never settles at all, so Save sat on
"Saving..." forever.

---

**2026-11-04: Eastside South is closed, and the curve is behind because of it**

A midday Wednesday reading settled two things the evening pair had only hinted
at.

Eastside South read exactly 1321 free for the third time, on a different day and
at a different time of day, with the other three structures all over 90% full.
Nobody leaves 1321 spaces empty next to a structure that full. It was the
fullest thing on campus on 1 October, and it closed somewhere between the end of
October and the start of November.

Yesterday it lost its evening rows, and that was not enough. With no rows at all
it fell back on the unknown stand in of 50%, and at a busy hour that beats every
structure that is genuinely almost full, so the closed structure came back as
the top recommendation at midday. Exactly the card the evening change was
written to stop printing, reintroduced by the fix for it. It is marked as not
taking cars and filtered out of the candidate list now, the way a lot the permit
does not admit is. It stays in the lot data, and on the map only when the
ranking is unavailable, because it exists and may reopen. I
rejected deleting the lot outright, which would be a claim about the future I
cannot support, and rejected leaving it scored, which is the thing that was
actively wrong.

The same reading says the weekday curve is about 21 points low at midday for
everything else, in the direction the closure predicts. I have not refitted for
that, deliberately: one reading at one hour is exactly what produced the first
evening curve, which the review round then showed was overfitted. The debt is
recorded in a NOT_FITTED list instead, with a test that fails if the curve ever
starts matching it.

> Settled the next day. The second reading arrived, the curve was refitted to
> both middays, and this reading became a fitted input.

---

**2026-11-05: Phillip's readings, and what was taken from them**

Phillip collected thirteen readings covering September to November, several at
hours this project has never measured. Most of it is not in the seed, and the
reason is a judgement rather than a rule.

Twelve of the thirteen are recovered from indexed captures of the parking counts
page. The project is not allowed to scrape, and while there is a real difference
between an app fetching a page at runtime and a teammate reading historical
captures, that difference is not one I can settle on the team's behalf. Every
reading in `data/parking_samples.csv` is a photograph of the public board, and
keeping that true is worth more than four extra rows.

Two of his rows also fail a check, which matters for how much weight the rest
carries. His September readings put Nutwood nearly full for most of a weekday
afternoon, and our photograph from 1 October has it at about half at a similar
hour. Both are ordinary mid semester weekdays and they cannot both be describing
normal operation.

Two things were taken. The first is the Eastside South closure, which his sheet
confirms from a source that is not our camera. A finding that survives two
independent sources is worth more than one resting on photographs from one
person. The second is an out of sample check, which is the most useful thing in
the file: the curve was fitted to our readings and not to his, so his November
rows are a free test of it. The morning ramp, the part I was least sure of,
comes out close. The late afternoon and evening come out worse.

So the curve has a known bias, in the two places it already said were
assumptions, and I have not corrected it. Fitting to data the project is not
allowed to use, to quietly improve a number, would trade something that matters
for something that does not.

---

**2026-11-05: Monday to Thursday is measured per lot now**

Yesterday's entry ended by saying a second weekday midday reading would settle
whether to refit. It arrived, at a different hour from the Wednesday one, so the
two together give a shape rather than a point.

They also showed the old arrangement could not hold the answer. A shared base
with a per lot offset forces every lot onto the same curve at different heights,
and the readings are not that. Between one and six in the evening the three
structures nearest the academic buildings drain steeply while S8 and S10 barely
moves, because it sits by the stadium and the gym, which stay open. The model had
no way to say so.

So Monday to Thursday carries a measured level per lot at three hours, with the
hours between interpolated. I rejected keeping the shared base and adding a
fourth offset column, which would have been a fifth variation on a shape the
data had already refused twice. The two readings from 1 October are forty odd points
out, and they are supposed to be: Eastside South was the fullest structure on
campus that afternoon, it closed a month later, and its thirteen hundred spaces
of demand are in the other three now. A curve that still matched both Octobers
and both Novembers would be describing two different campuses at once.

Honest limits, three of them. Only three hours are real. The morning ramp and the
last hours of the evening are fractions of each lot's own measured level. Friday
and the weekend still rest on readings taken before the closure. And Monday was
not sampled, so it inherits the other three.

---

**2026-11-08: The profile screen's rules came out of the component**

Everything testable without a browser had been moved into `src/lib` or `api/`
already, and our notes said so in a sentence that was not quite true: "what is
left in the components is layout and wiring". ProfileView.tsx is the largest
file here and the only one with no test of its own, and three pieces of real
logic were still in it.

Two of those had to agree with `db/firestore.rules`, and the only thing holding
them in step was a comment saying "kept in step by hand". That is the kind of
promise that holds right up until it does not, and the failure is not subtle:
change the cap in the rules and a student typing a thirteenth interest reads a
security rules error instead of a sentence.

So the interest slug, the two tag ceilings and the class time validation are in
`src/lib/profileEdits.ts` now, the same move `clubRanking.ts` made out of
ClubsView.tsx and for the same reason, which is that `node --test` can import a
.ts from src/lib but not a .tsx component. Two of the new cases read
firestore.rules and parse the numbers out of it rather than repeating them, so
the client and the database drift apart in a test run instead of in front of
somebody using the app.

I rejected adding a component harness to test the screen as a screen. It is the
more complete answer and probably right eventually, but it is a new dependency
and a new runner for logic that did not need to be in a component in the first
place.

---

**2026-11-08: The weekend was read a second time, and mostly held**

The weekend curve rested on one Sunday reading at midday in September. A second
one, late on a Sunday evening in November, is the first time any day in this
model has been read again at a different hour after being fitted, so it is the
closest thing the project has to a proper held out test.

Three of the four open lots came back without needing anything. Nine hours apart
and seven weeks apart, all three were within about a point of what the model
predicted. A weekend genuinely is flat for the structures.

S8 and S10 was eleven points out, so the weekend now carries a measured level for
that pair at the two hours that were read, with a straight line between them, and
nothing else about the weekend changed. I rejected sliding the whole weekend base
down in the evening, because that would have dragged three lots that were
measured flat in order to fix one that was not.

One thing worth noticing across both tables. Roughly a thousand cars sit in S8
and S10 whatever the time, which is the residence halls, and it is the same fact
that makes that pair barely move on a weekday evening while the others empty. The
model now says that in two places instead of fighting it in one.

---

**2026-11-14: What the review of the account work found**

Password reset and account deletion came in as one commit of 445 lines, and it
was read afterwards in four passes. Most of it stood. Four things did not, and
three were comments describing something the code did not do, which is the
failure this project is most likely to repeat.

**The profile could come back after it was deleted.** `deleteMyAccount`
deliberately does not signal a reload between its steps, and the comment
explaining that was right about why. What it missed is that not calling it is
not the same as nobody calling it: Save changes and Add class stay live while
the delete runs, and both call it themselves. The end state was a profile owned
by an account that can never sign in again, which nothing could read or delete.

**The schedule had the same hole from the other direction.** `eraseStudent`
listed it once and deleted what the listing held, so a class added in between
outlived the profile above it. It loops until the listing comes back empty now.

**The reset card was an account oracle** whenever Firebase's email enumeration
protection was off. The comment said it reports the same thing either way
"because Firebase does", and Firebase only does that when a console setting says
so, which is not code and is not in the setup steps.

The sentence for picking the wrong Google account was written, was reachable,
and was being swallowed, because it never went on the list of sentences allowed
through to a panel. Those two lists are in different files and were agreed by
hand. A suite reads both now and fails if a sentence cannot reach the screen,
and it found a second one nobody had classified.

---

**2026-11-15: The second review found the first review's own mistakes**

I read the account work again, three passes, each starting from what the first
round had already fixed. What came back was mostly about the fixes themselves,
which is the useful answer.

The confirmation on the login card never appeared. The flag it reads was
written after `deleteMyAccount` returned, and by then there was nobody left to
read it: `deleteUser` signs the client out itself, so the login card had already
mounted and read the flag. Worse than silence, the flag stayed in session
storage, waiting to tell whoever next landed on that card in the same tab that
their account had been deleted. The irony is the point: the same ordering bug
had been fixed three functions away, with a comment explaining it, in the same
commit.

Then `eraseStudent` turned out to be able to abandon rows. It paged the schedule until the listing
came back empty, bounded at twenty passes, and running out of passes fell
through to the profile delete. That is the exact outcome the paging exists to
prevent, reached by running out of road.

Worst of them, the rules suite had eight tests that could not fail. They update Alex's
profile, the only thing creating it was the first test in the block, and the
last test deletes it, so run alone or reordered, every refusal was for the
document being missing rather than for the rule under test. I proved it by
deleting the permit rule and running one on its own: it passed before and fails
now.

Nothing of Bhavy's was changed. Every replaced line was mine, from the previous
round's fixes, which is where the defects were.

---

**2026-11-16: What driving the app in a browser found**

The rounds before this read the code. This one ran it, with a fake clock and the
scorer slowed down on purpose, and found three things reading could not.

At a class boundary the parking screen printed the previous class's answer under
the new class's heading: a different lot, a different fullness, and a leave time
for a class that had already started. Two loaders on one screen, and they do not
arrive together, because the next class comes out of memoised reads while the
ranking has to POST. The ranking is stamped with the class it was built for now,
and a screen holding rows for a different class shows them as still loading.

Removing a class dropped keyboard focus on the body. The handler puts focus on
the day heading, which is right, but the dialog's cleanup puts it back on
whatever opened it, which here is the x button of the row being deleted, and
that button goes a moment later.

Two more where the screen said nothing. Pressing Remove on a second class while
the first was still going returned without a word. And editing a field while a
save was in flight ended with "Saved" over the newer edit and the draft
protecting it deleted.

Not changed, because it is a decision rather than a defect: a place counts as
open at the exact minute it closes, and there is a test named for that boundary.

---

**2026-11-16: The last round, and what running it found again**

Four more passes over the frozen tree, including a clone followed literally from
the top of the README and then driven in Chrome. The browser pass found the
thing worth holding the submission for, which is the second time in two days
that running it beat reading it.

**The campus map lived inside the ranking's panel.** With the scorer not
running, which is what the README's quickstart leaves you with until you read
the next sentence, the parking screen was one orange error box and nothing else.
The map is lot coordinates and a building and has nothing to do with the scorer,
and it went with it. The most finished looking thing in the project was
invisible in the state a reader is most likely to see it in.

**The focus handback, on its third shape.** I measured it in real Chrome rather
than reasoning about it. A press on the backdrop handed focus back and then lost
it again, because mousedown's default action runs after the handler. A click on
the dialog's heading focused the panel, and the trap asked whether the panel
contained the focused element, which it did, so Shift+Tab walked out of the
dialog. The production build was always fine, which is why checking it in
`npm run dev` would have sent somebody after a fourth wrong fix.

**The fact check is the part worth being embarrassed about.** The entry below
has a paragraph about three numbers that were never measured, and the sentence I
wrote to replace them had a number in it that was never measured either. It
waved away eight seconds somebody else had measured by claiming two here. Timed
properly: six and a half.

---

**2026-11-16: A read of the whole project before handing it in**

I read the whole thing again before handing it in, in seven passes, and wrote
every finding down before fixing anything, so each fix is one thing decided in
one place rather than seven sets of edits meeting in the middle. Most of what
came back is not bugs.

Two of the fixes from the browser round were half fixes. Holding the rows back
until they match the class on the heading is right, but `useAsync` keeps the old
rows when a refetch fails and puts no error up, so a scorer that goes down at a
class boundary left a spinner with nothing behind it for as long as the tab
stayed open. The other was the focus on removing a class, which took three
tries: a prop saying which dialogs restore focus was wrong, because the same
dialog wants the handback when it is cancelled and not when it is confirmed, and
a flag for which way it was left was wrong too.

The seed had one guard missing. A club is matched to an event by name, and a
name matching nothing writes an empty id, which is what dropped eleven of twelve
events once. The building id had no lookup at all, so a renamed building is the
same silent disappearance from the other side. I reproduced it: one letter
changed, both existing guards pass, eleven of twelve events never reach the
scorer.

Three tests went in, each checked by breaking the thing it watches. Swapping lat
and lng in the response builder passed every existing test, and those two fields
are what the Directions link and the map marker are built from, so a swap sends
somebody into the Indian Ocean and nothing turns red.

The scorer's row cap came down, and how that went is worth keeping. My first
draft of this said the cap was being left alone, because the app sends about
four hundred rows and four tests were pinned to the boundary. Every number in
that sentence was wrong, and counting rather than reasoning is what caught it:
the widest body the app can build is a hundred rows, because the clubs never go
to the scorer at all, and the one test that touches the cap reads the constant
rather than the number. The cap is 400 now, four times the real campus, on an
endpoint with no sign in in front of it.

Then the sentence I wrote to replace that got a number wrong in the same way.
It waved away the eight seconds somebody else had measured for a maxed request
by saying this machine got two. Nobody had timed it. Timed properly, a maxed
request is six and a half seconds here, and three to four on a quieter machine,
so the figure being waved away was close to right and the figure waving it away
was invented. At 400 rows the same request is a quarter of a second. A number
that argues for doing nothing has to be measured before it is allowed to win.

One thing is left alone on purpose. The occupancy grid covers six in the
morning to nine at night, so a class starting before about twenty past six has
no row for any lot and falls back to the stand-in figure of fifty, with every
card saying "no typical reading for that hour" rather than a number. The
earliest class in any schedule this app carries is at eight, so it is a hole in
the data rather than one anybody reaches.

---

**2026-11-18: One read me in the root, and it is the text one**

We were asked for the read me as plain text and we had both, README.md and
README.txt, with the same 800-odd lines in them. Two read me files is the thing
that was asked against, so the markdown one had to go.

Deleting it was not an option at the time. README.txt was generated from the
markdown, so deleting the source would have left the generated file pointing at
a file that is not there and thrown away the 161 lines of the read me that are
Bhavy's. It moved instead, with `git mv`, so `git blame` still credits his
lines.

I corrected it three times the same day. The first move put it at
`docs/readme_source.md`, which was wrong for the one thing this entry is about,
since a grader searching for a read me would still find two files. It became
`docs/project_notes.md`. The second correction was bigger: the read me was asked
to be how to run the program, and what we had was an 839 line project report
with run instructions at either end. Then the markdown source went too, because
a file carrying the same title, byline and instructions is a read me whatever it
is called.

Three passes over the first draft of those instructions turned up six things
wrong, which is the argument for writing a read me against the code rather than
from memory. It said press **Add** when the button says **Add class**. It said
the Spots screen ranks, when it filters. And it never mentioned **Save
changes**, so anybody following it would have set a permit, walked to Parking
and found nothing saved.

---

**2026-12-04: Published the rules, after checking what was actually live**

Committing `db/firestore.rules` does not put it on the project. `firebase deploy
--only firestore:rules` does, and those are two separate steps that are easy to
treat as one.

At the end of the semester I opened the console and compared the live rules
against the file in the repository instead of assuming they matched. They did
not. What was published was the 30 October version, so the document id cap added
on 16 November had never gone up, and neither had the comment rewrite from
Bhavy's pull request on 11 November. Everything protecting a profile or a
schedule was live and had been since the move to Firebase, so nothing was
exposed, but the rules the tests run against were not the rules doing the work.

Published it and read the live copy back rather than trusting the deploy
message. `id.size() <= 64` is there now and the two copies match.

The lesson is the one in the first line. A rule change is not done when it is
committed, and the only way to know is to look at the live copy.

---

## What each file does

Short notes so any of us can answer if we get asked about a file we did not
write. Worth reading before a presentation.

**Screens**

* `src/App.tsx` reads the screen from the URL hash, draws the sidebar and top
  bar around the content, and holds the gate: you are in if you are signed in
  or picked View demo. The one line worth pointing at is the key on the
  wrapper, which is whoever is using the app, so a change of person throws the
  tree away and starts again. That is what stops two accounts being blended.
* `Sidebar.tsx` six nav buttons in four groups, real buttons so keyboard
  works, a bottom bar on a phone. `TopBar.tsx` the date, the signed in name,
  and a two item menu written as a disclosure rather than a menu, because two
  buttons do not need arrow keys.
* `LoginView.tsx` the login card and the only way in. View demo, Google,
  create account, log in and reset are one form in modes. Every failure
  becomes a sentence somebody can act on rather than a Firebase code.
* `Dashboard.tsx` greeting, next class card, two recommendation cards and
  today's classes. `NextClassCard.tsx` course, time, building, countdown and
  the top lot. `TodaySchedule.tsx` today's rows with a status each, fetched
  once and recomputed on the clock.
* `ParkingView.tsx` every lot the permit allows, ranked, with an arrive by
  time and a directions link. `CampusMap.tsx` is loaded only here.
  `SpotsView.tsx`, `ClubsView.tsx`, `EventsView.tsx` are the browse screens.
  Clubs is the only one that searches.
* `RecCard.tsx` the one card used for parking, spots and events. What changes
  between them is the label, the tint, the footer link and which rows are
  worth showing.
* `ProfileView.tsx` the only screen that writes, and the longest file here.
  `DeleteAccount.tsx` is the way out for good, in its own file, and asks for
  the proof before the dialog.
* `RightRail.tsx` with `StructureFill.tsx` and `UpcomingEvents.tsx` is the
  column beside the dashboard and parking. `Panel.tsx`, `Pill.tsx`,
  `PageHeader.tsx`, `SectionHeader.tsx`, `icons.tsx` are the shared pieces.
  Panel is the one to know, since every screen hands it a loading state and it
  decides between loading, an error box and the content.
* `ConfirmDialog.tsx` the only modal, used in three places for the four
  things worth interrupting somebody for. `ErrorBoundary.tsx` catches a
  render that throws so the page does not go white.
* `src/main.tsx` sixteen lines, mounts the app. `src/index.css` the whole
  theme in Tailwind's `@theme` block. There is no tailwind config file, and the
  stock palettes are switched off on purpose, so a colour we have not declared
  emits no CSS rather than quietly rendering grey.

**Data and logic**

* `src/types.ts` the shape of everything the dashboard renders. Field names
  match the database columns, so nothing is renamed between the sample rows
  and the real ones.
* `src/lib/campusData.ts` the one way in to any data, and what chooses between
  the sample campus and Firestore. `campusRows.ts` holds every sample row with
  no imports but types, so the seed script can read it under Node.
  `firestoreData.ts` is the real reads and writes.
* `src/lib/recommend.ts` works out the next class, gathers what the scorer
  needs and posts it. It reads campus local time through Intl rather than the
  laptop's own, because the arrival hour decides which occupancy row is read.
* `src/lib/session.ts` signed in, signed out, or the demo, as a module store
  rather than a React context so `campusData` can ask without being a
  component. `firebase.ts` the app, auth and database, or null, which is the
  ordinary state for anyone without a project of their own.
* `src/lib/clubRanking.ts` how the club list is ordered, including the rarity
  weighting. `profileEdits.ts` the decisions the profile screen makes before it
  writes. `eventDates.ts` the one place an event gets a date.
* `src/lib/dataVersion.ts` a counter meaning load that again, in its own file
  because both the data layer and the session need to ring it.
  `useAsync.ts`, `useHashRoute.ts`, `useMinuteTick.ts`, `useDataVersion.ts`,
  `useWideScreen.ts` are the hooks. `time.ts`, `labels.ts`, `maps.ts` are the
  small shared ones, each existing because two screens had drifted apart.
* `src/vite-env.d.ts` the types for `import.meta.env`, so the Firebase config
  reads are checked rather than any.

**The scorer**

* `api/scoring.py` the ranking engine: one rank function configured three
  ways. Nothing in it touches the database or the network, which is why it has
  the most tests. `api/recommend.py` the request and response shapes and the
  three calls into it, with Pydantic bounding the numbers, because an occupancy
  of 150 used to sail through and score as an empty lot.
  `api/requirements.txt` pins what it needs.

**Database**

* `db/firestore.rules` the access rules, and the whole security model. The
  config ships in the bundle, so anyone can read it out and talk to the
  database directly. These run on Google's side and are the only thing that
  stops them.
* `db/seed_firestore.mjs` loads the campus, reading `campusRows.ts` and writing
  in batches. `db/delete_account.mjs` erases one student with a service account
  key, which is the path for erasing somebody else.
* `db/schema.sql`, `seed.sql`, `seed_clubs.sql`, `seed_spots.sql`,
  `seed_events.sql`, `seed_demo_account.sql` are the previous Postgres design,
  kept because they are where the campus data was written down with its
  sources. Nothing runs them now. `db/data_layer.md` covers the move.
* `data/parking_samples.csv` the nine readings off the campus board. Seven of
  them are what the occupancy curve is fitted to. The 1 October pair is
  deliberately excluded, and a test holds them out.

**Tests**

* `tests/test_scoring.py` and `tests/test_api.py` are the ranking engine and
  the endpoint in front of it. The second exists because the endpoint once
  returned an empty body rather than a reason while every unit test stayed
  green.
* `tests/firestore_rules.test.mjs` asks what the access rules actually allow,
  against Firebase's emulator. `event_dates.test.mjs` reads the same event at
  fixed points, two of them in the past. `club_ranking.test.mjs`,
  `parking_curve.test.mjs`, `profile_edits.test.mjs`, `clock_text.test.mjs`
  and `auth_messages.test.mjs` cover the rest. Three of the parking cases read
  the board readings straight out of the csv, so adding a reading there tests
  the model without touching the test.

**Everything else**

* `README.txt` the read me, and the only read me: how to open the app, make an
  account, what to fill in first, what each screen does, and how to run it
  locally. Nothing else, on purpose.
* `docs/project_notes.md` everything the read me used to carry and no longer
  does. `docs/architecture.mmd` the three recommenders drawn from the student's
  side, which GitHub renders. `DECISIONS.md` is this file.
* `package.json` the dependencies and the scripts, including a plain
  `npm test` for the cases that need nothing but `npm install`.
  `package-lock.json` is committed so Vercel and the three of us build the same
  tree.
* `vite.config.ts` and the three tsconfigs are the build. The app config turns
  on `allowImportingTsExtensions` with `noEmit`, which is what lets a test
  import `../src/lib/time.ts` by its real name and still satisfy tsc, Vite and
  bare Node at once.
* `vercel.json` the Python function settings and the response headers. No
  routes and no rewrites: Vercel's own `api/` convention serves
  `/api/recommend`, and our routes are hash routes, so nothing after the #
  reaches the server.
* `index.html` the page Vite builds from. `.env.example` the five Firebase
  values with no real ones in it. All five are public by design, and the rules
  are what keeps the data safe. `firebase.json` points the deploy command at
  the rules file and sets the emulator port. `.gitignore` keeps
  `node_modules`, `dist`, `.venv`, `.env` and `*.local.md` off the repo, which
  is how our own working notes stay out of a graded submission.

# Tuffy Flow

Tuffy Flow was built by Sufiyan Rauf, Bhavy Patel and Phillip Bryan for
CPSC 362, Fall 2026.

It's a web app for CSUF students. You give it your class schedule and a few
preferences, and it tells you where to park, where to study, which clubs match
your interests and what events are coming up.

## Open it

Visit <https://tuffyflow.vercel.app> in any browser. There's nothing to install.
If you want to run it from the code instead, that's at the
[bottom of this file](#running-it-on-your-own-machine).

## Make an account

There are two ways to sign up, both on the first card.

- Click **Continue with Google** and pick an account in the popup. Your Google
  name becomes your profile name, so that's one box you don't have to fill in.
- Or click **Create account** and enter a name, an email and a password of at
  least six characters. Any email works. The csu.fullerton.edu address in the
  box is only a placeholder. If you forget the password later, the
  **Forgot password?** link on the **Log in** card emails you a reset link.

If you'd rather not sign up at all, click **View demo**. It opens the app as a
sample student who already has a schedule and interests. Anything you change
in the demo goes back to the sample student when you reload.

## Start with Profile

Everything the app recommends comes from your profile. Open **Profile** from the
sidebar, or from the bar along the bottom on a phone. A **Finish setting up**
panel at the top lists what's still missing.

### Add your classes first

The app measures everything from your next class, so with an empty schedule the
Dashboard, Parking and Events screens come up blank. Under **Weekly schedule**,
fill in Course, Day, Starts, Ends and Building, then click **Add class**. The
class is saved right away. There's no save button for the schedule. A lecture
that meets Monday and Wednesday needs two rows, one for each day.

### Then fill in your details

**Your details** is the box above the schedule.

- Pick your parking permit. Lots only show up if they take the permit you
  picked, so leave this blank and the Parking screen stays empty.
- Drag the noise slider to the loudest you can work in. Quieter places count
  just as well, and louder ones rank lower.
- Add a few interests and career goals, one at a time. They're matched exactly
  against the tags on the club and event cards, so copy a tag you've seen on a
  card instead of making up your own word.

Nothing in that box is saved until you click **Save changes** at the bottom.
Once you do, go back to the Dashboard, and the recommendations fill in.

## What each screen does

| Screen | What it shows |
|---|---|
| Dashboard | Your next class, today's schedule, and the top lot, spot and event |
| Parking | The lots your permit covers, in order, with a campus map |
| Spots | Somewhere to work, eat or meet, filtered by type, noise and outlets |
| Clubs | All 320 clubs, 20 to a page, best matches first, then alphabetical |
| Events | Upcoming events ranked for you, minus anything that overlaps a class |

On a wide screen the sidebar groups these. Dashboard sits on its own at the
top. Parking and Spots go under "Around class", Clubs and Events go under
"Campus life", and Profile goes under "You".

## Running it on your own machine

You need Node 22.18 or newer and Python 3.10 or newer. Run `python3 -V` first.
Some Macs still come with Python 3.9. If that's what you have, install a newer
Python and use its name in place of `python3` in the second block below. For
example, `python3.12 -m venv .venv`.

Unzip or clone the project, open a terminal in that folder, and run:

```bash
npm install
npm run dev
```

That runs the app at <http://localhost:5173>. If that port is taken, the dev
server uses the next free one and prints the address when it starts.

The rankings come from a small Python scoring service. Without it, the
Dashboard, Parking and Events screens say it isn't answering. Start it in a
second terminal in the same folder:

```bash
python3 -m venv .venv && .venv/bin/pip install -r api/requirements.txt
.venv/bin/python -m uvicorn api.recommend:app --port 8000
```

On Windows the command is `python` instead of `python3`, and those two paths are
`.venv\Scripts\pip` and `.venv\Scripts\python`.

With both of those running, **View demo** works the same as it does online.

### Signing in on your own copy

To sign in and save your own data, you need a Firebase project, and there's
more to it than the keys. Make a project, switch on Email/Password and Google
under Authentication, and create a Firestore database. Copy `.env.example` to
`.env`, fill in the four keys and restart the dev server. After that you still
have to publish the rules and load the campus rows. The "Setting it up"
section in [docs/project_notes.md](docs/project_notes.md) has all of that
written out. Until then, use the demo to look around.

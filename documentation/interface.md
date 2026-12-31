# The web interface

Decided 2026-09-06, with the sections that follow from the decisions of 2026-12-30. The pages exist
as ordinary pages; the window does not yet.

## The choice

**Server-rendered Twig, with Symfony UX (Turbo + Stimulus), Bootstrap 5, and the Tabler admin
theme, inside a window that works like a desktop application.** See
[[#A window that works like a desktop application]].

No SPA. No separate frontend build beyond Symfony's AssetMapper.

## Why not a React or Vue front end

The application is forms, tables and a small number of workflows. That is the exact shape
server-rendered HTML is best at, and the exact shape where an SPA costs the most for the least
return.

Specifically, an SPA would require **exposing the whole domain through a second API surface** just
so the interface can draw a table. Numbers v2 already has one API, and it is a deliberately narrow,
machine-facing contract with the applications that sell (see [[api-contract]]). Widening it, or building a parallel one with session auth, doubles the
surface that has to be secured and kept honest on a system whose entire job is being trustworthy.

Turbo gives near-SPA navigation (no full page reloads, preserved scroll) with none of that. Stimulus
covers the interactive parts: a confirmation, a dependent select, a live total on the hand-made
invoice form, the camera on the scanning screen.

In hexagonal terms the interface is a driving adapter, and keeping it server-rendered keeps that
adapter thin.

## Why Bootstrap 5 and Tabler

The brief is "the usual stuff": left column with sections, top menu with global menus, tables, tabs,
buttons, form elements. That is a solved problem and not worth solving again.

- **Bootstrap 5** is the most widely supported CSS framework for exactly this vocabulary, and it
  needs no build step.
- **[Tabler](https://tabler.io)** is a mature, actively maintained, MIT-licensed admin theme built
  on Bootstrap 5. It ships the sidebar, the top navbar, cards, data tables, tabs, form layouts,
  badges and empty states already assembled and coherent, in light and dark.

**The alternative considered was Tailwind**, which is excellent but ships no components. An admin
panel built on it means either adding a component library on top or building the entire chrome by
hand. For a back office where the goal is to look like every other back office, that is effort spent
in the wrong place.

As built in the first release: the pages use Tabler 1.8's compiled stylesheet, kept as a file of the
repository, and Tabler's own classes in the templates; the only styles of Numbers' own are the
three things Tabler has no class for. Tabler's script and Turbo are not loaded yet: no page uses a
component that needs the first, and the second waits for the window, since a framed screen and
Turbo's navigation have to be decided together.

## Why not EasyAdmin

EasyAdmin would produce a working back office fastest, and for a pure CRUD admin it would be the
right answer.

This application is not pure CRUD. Issuing an invoice by hand, refunding part of one, scanning an
expense and confirming what was read, and generating the gestor's workbook are **workflows with
domain rules**, not entity forms. EasyAdmin is pleasant until the screens stop being entity
forms, and then it is an obstacle.

Rejected on fit, not on quality.

## Assets

**AssetMapper**, Symfony's built-in importmap-based pipeline. No Node, no Webpack, no build step in
the container image, which matters more than usual given the deployment story in
[[deployment]].

Charts are **Chart.js** (MIT). See [[dashboard#Charts]].

The window's own script is TypeScript with unit tests, so it has a build step of its own, run
before the image is made; its built files are what the image carries. The screens need none.

Caveat to know in advance: AssetMapper does not compile Sass. Tabler ships compiled CSS, so this is
fine as long as customisation stays at the CSS-variable level. If deep Bootstrap-source theming ever
becomes necessary, that is the point at which Webpack Encore comes back, and it is a decision worth
avoiding.

## Content Security Policy

Nonce-based, no inline scripts, with one deliberate exception: **Cloudflare Turnstile**, on the
sign-in and recovery pages only, loads a script and an iframe from `challenges.cloudflare.com` and
the policy has to allow both explicitly there.
Write it down before the first deploy rather than debugging it afterwards. See
[[access-control#Turnstile]].

Screens are framed only by Numbers' own window: the policy allows frames from itself and nobody
else (`frame-src` and `frame-ancestors` limited to its own address), so no other site can put a
screen of Numbers inside a page of its own.

## A window that works like a desktop application

**Decided (owner, 2026-12-30).** Numbers v2 is used the way Litmind's admin is: one window with
areas, and in them tabs that can be moved, split and arranged, with the arrangement remembered, a
command palette and keyboard shortcuts. Litmind's admin is the reference for the experience, not for
the code: nothing of its CSS or scripts is reused.

### What the window has

- **A rail** on the left, foldable to its icons: Home, Invoices, Expenses, Providers, Balances,
  Quarters, Export, Issuers and series, Users, Audit, Health. An option the signed-in user has no permission for is
  not drawn, never shown and then refused.
- **Areas**: a main one, one on the right and one along the bottom. A side area exists while it
  holds a tab; the bottom one folds away.
- **Tabs** in each area, and **columns** inside an area, each with its own strip of tabs. A tab is
  dragged along its strip, to another strip, onto a screen (the middle joins it, an edge opens a
  column beside it) or to another area, and the same moves are in the tab's own menu for whoever
  does not drag. The lines between columns and areas resize them.
- **A tab in its own browser window**, for a second monitor, which can be brought back into the
  window it came from; the windows of one session stay in step.
- **Tabs that sleep.** A tab not looked at for a while gives its memory back and returns, where it
  was, when it is shown again.
- **Each tab has its own back and forward.**
- **Layouts are remembered.** The window comes back as it was left, and an arrangement can be saved
  under a name and opened later, on any device. Saved layouts are kept on the server, per person.
- **A command palette** (Ctrl+K, Cmd+K on a Mac): the open tabs, every screen of the rail, the
  window's own actions, a search for an invoice by code, a provider or an expense, and the commands
  of whatever the active tab shows (refund this invoice, download its PDF). Whatever is added to
  Numbers is reachable from the palette in the same change.
- **Everything by keyboard**: moving a tab, splitting, going to the next area, reopening the tab
  just closed, the palette, and inside lists (move, open), all listed in one place a key brings up.
  With it, the roles and the focus handling a screen reader needs.
- **Opening in a new tab** (Ctrl or Cmd click, middle button) opens a tab of the window, not of the
  browser.
- **Views made to stay open** at the bottom or the right: work waiting in the queue, what was
  refused, the audit log as it happens.
- **A status place** in the window's frame: **the issuer whose books are on screen**, the person,
  the environment and, for those who can act on it, the count of work waiting in the queue with the
  age of its oldest job. A queue that stops draining is the main operational signal this system
  produces. See [[architecture#Nothing slow in a request]].

### How it is built

**Every screen is an ordinary server-rendered page, and a tab shows one in its own frame.** This is
the model Litmind's admin proved, and it keeps what [[#Why not a React or Vue front end]] argues
for:

- A screen works with no window around it: it can be opened, tested and linked on its own, and the
  functional tests read it over plain HTTP.
- Forms, redirects, tokens and Turnstile behave as on any page. There is no second API.
- Two tabs showing the same screen cannot collide (element ids, handlers), and a broken screen
  cannot take the window down.
- The server decides what it is drawing from what the browser says it is loading: a document gets
  the window, a frame gets the screen.

The window itself is the only substantial script: the layout, the dock that draws it, the tabs'
histories, the palette. Its rules live in a **pure layout module with unit tests** (a layout in, a
layout out), and the window is driven by browser tests, because Litmind's experience is that this
is where a bug hides.

A frame that is moved in the document loads again, so the dock places each tab's frame over its
slot and never moves it.

### Our own library, in its own repository, open source

**Decided (owner, 2026-12-30).** The window is not written inside Numbers. It is a library of its
own, in its own repository on the `tin-cat` GitHub account, released as open source as another
Tin.cat project, and Numbers is its first user. Litmind's admin moves onto it later. **It is called
Tabbydock** (owner, 2026-12-30): tabs that dock, and a tabby cat for Tin.cat. The name was free on
the npm registry that day. Its repository is `tin-cat/tabbydock`, and its licence is MIT.

**Rejected: a ready-made docking library** (Dockview was the candidate). It would cover only the
dock. What makes the window good is everything around it: a frame per tab, each tab's own history,
the palette and its commands, the views that stay open, named layouts, links opened as tabs. No
library gives those, so they are written either way; and Litmind's dock already solves the one hard
part, never moving a frame. A dependency with a single maintainer and a paid edition is also a poor
foundation for something every application of the owner's will sit on.

**What the library holds** (TypeScript and CSS, no dependency that is not permissively licensed):
the layout's rules as a pure module with unit tests, the dock that draws a layout, tabs and their
histories, the palette, the shortcuts, saving and restoring layouts, and the small protocol between
the window and a framed screen. It knows nothing of invoices or members. Its look comes from CSS
variables, with a skin for Tabler.

**What stays in each application**, behind a small documented contract: the menu, the commands a
screen offers, where layouts are stored, who may open what, and the texts in the application's
languages. In Numbers that is Symfony code.

The repository is private until its first release (owner, 2026-12-30), and public from then on,
**with its whole history**. So it is written as public from its first commit:

- nothing of Litmind or Numbers is in it: no names, no addresses, no texts, no real data in an
  example;
- it carries its documentation: what it is, how to put it in an application, the contract an
  application fills in, every option, the keyboard shortcuts;
- it carries **examples that run on their own**, each documented: the smallest possible window; one
  with areas, columns and saved layouts; one with a palette and commands; one showing the server
  side of the contract in a few lines;
- it carries **a file for AI assistants** (`llms.txt` at its root, shipped inside the package and
  named in its README): what the library is, where its documentation and examples are, and the
  rules for writing code with it, so that someone building with an assistant gets the real API and
  not a guessed one. It is updated in the same change as the documentation it lists;
- it has releases with version numbers and a changelog, and an application names the version it
  uses;
- its tests run for anyone who clones it: the layout's unit tests and the browser tests that drive
  the window.

**The order of work.** The library is written from Litmind's code, generalised, **in a working
session of its own, beside Numbers' core and not before it** (owner, 2026-12-30): the core of
Numbers has almost no screens, and every screen works with no window around it. Numbers' screens are
built on the library once its first version is there. Litmind is not touched. Once Numbers has proved it, Litmind's admin is moved onto it as a
piece of work of its own, on the owner's word. The other way round would put a live admin at risk
for a project not yet built.

Its API is not promised stable until both applications run on it: until then its version says so.

### As built in Numbers

Numbers runs on Tabbydock 0.1.0-beta.4, pinned to that exact version, with its Tabler skin. Every
screen is a page in a tab. The menu has one section for each issuer the person reaches (figures,
invoices, expenses, quarters, balances, exports, settings), one for the installation (providers,
categories, users, health) and one for the person (account); signing out is at the foot. The
search finds screens, and invoices, expenses and providers within the person's reach. Layouts are
kept by the server for each person: the one last left, and up to fifty under a name. The shell
speaks English and Spanish.

When the menu, the language or what a person may do changes, the open shell takes it at that
person's next page, with nothing loaded again; after a change of language the open pages are loaded
again in it, but for those with unsaved work.

When one tab changes what another shows, the other is loaded again by itself, or marked as out of
date if it holds unsaved work.

Not there yet: commands in the palette other than screens, and the issuer's colour in the shell.

### On a narrow screen

No columns and no dragging: each area shows one tab, the rail becomes a menu, the bottom area opens
over the screen. Everything stays reachable.

### One issuer at a time

Every screen that shows fiscal data shows one issuer's, chosen for the whole window among those the
user is granted, and says which. Nothing adds two issuers together unless the screen is explicitly a
comparison. Someone granted a single issuer sees no chooser. See
[[issuers-and-series#What belongs to an issuer]].

**The issuer is part of every address** (`/i/<issuer>/...`) and is never kept in the session (owner,
2026-12-30). Two browser windows can then show two issuers without one changing the other, a form
says in its own address whose books it writes to, and the server checks the grant against that. A
form saved in one window can never land in the other issuer's books.

Changing the issuer reloads the window's tabs at the other issuer's addresses, after asking if a
form in one of them holds unsaved work; a tab opened in its own window can show the other issuer.

**Each issuer has a colour**, chosen with the issuer and carried by the window's frame, so whose
books are on screen is seen before it is read.

### Nothing personal in an address

No name, tax id or email is ever part of an address. A search by any of them is sent as a form, or
kept as a saved search with an id. Addresses end up in access logs, in a tab's history and in the
layouts the window saves, and none of those should hold a customer.

### On a phone

Scanning an expense is done standing next to the paper, with the phone's camera. So the sign-in, the
scanning screen and the form that confirms what was read work on a phone-sized screen. The rest of
the back office only has to remain usable there. See [[expenses#Capturing]].

## Two languages

**Decided (owner, 2026-12-30): the whole application is in English and in Spanish, and each person
chooses theirs.** The default is the browser's language when it is one of the two, and English when
it is not.

As built: the choice is on the account page and kept on the person's record, so it follows them to
every browser; having chosen none, each browser's own language says. The letters Numbers sends a
person are written in the language they chose, and in English to who chose none. Error pages are
in both languages too. Spanish addresses the reader as "tú".

Not translated: the sentence that comes with a refusal, which is the API's and is English for
every caller, shown beside the refusal's own translated text; and the server's console.
**Decided (owner, 2026-12-30): the refusal's sentence stays in English**, marked as English on the
page, under its translated heading. Translating the 130 of them was offered and not taken. The invoice
documents have languages of their own, set by each design, and are a separate matter.

## One thing to get right in the tables

**Server-side pagination, always.** There are already 58,807 invoices, and the client-side data
table pattern of shipping every row and filtering in the browser will appear to work in development
and fall over on real data. See [[source-data-findings#Volume]].

## Presenting retention state

Because invoices age through minimize, anonymize and purge, a list or detail view can encounter a
record whose fields are gone. The interface shows this as a state with its date, not as blanks or a
404: "details retained for tax purposes until 30/6/2031". See
[[data-retention#What a reader is told]].

The same applies to the source applications, which is why that is an API concern too.

## Versions

**The most modern stable Symfony** (owner, 2026-09-06), not the previous LTS. Check what that
actually is at scaffold time rather than assuming; Symfony majors land every two years in November.

The tradeoff being accepted, so it is not a surprise later: a standard-release major has a shorter
support window than an LTS, so this buys current features and costs a more frequent upgrade cadence.
On a system expected to run for many years that is a real commitment to keeping up, rather than a
one-time choice.

## Related

- [[access-control]] for who can see which section
- [[gestor-export]] for the export screen's contract
- [[corrections]] for the cancellation and refund flows the interface has to express
- [[expenses]] for the scanning flow

---
name: design-engine
description: Runs a UI design or redesign end to end in stages with a stop point after each one - interview the user, research their inspiration and the existing look, build a clickable example with sample data, then either export it as a proof of concept or build it production-ready after approval. Use when the user starts a UI, design, or redesign task, asks to be grilled about a UI, or asks for a clickable mockup or proof of concept.
---

# Design engine

Take a UI from idea to finished in five stages. The user can stop at any
stage; each stage ends with something they can keep.

| Stage | What happens | What the user gets |
| --- | --- | --- |
| 1. Interview | Question the user | `UI-BRIEF.md` |
| 2. Research | Study inspiration and the existing look | Direction summary |
| 3. Example | Build a clickable example with sample data | One self-contained HTML file |
| 4a. Export | Package the example as a proof of concept | Branch or folder with preview, split files, README |
| 4b. Production | Build it for real in the app | Working pages, tested, on a branch |

## Rules for moving between stages

- At the start, ask how far the user wants to go if they have not said. If
  they do not know, plan to stop after stage 3 and ask again there.
- Finish a stage, send its result, then stop and ask before starting the next
  one. Never run on into the next stage by yourself.
- Never start stage 4b without the user clearly approving the example.
- The user may enter at a later stage (for example they already have a brief
  or an approved example). Check that what the earlier stages would have
  produced exists, ask only for what is missing, and continue from there.
- If the user changes direction mid-stage, go back to the stage that the
  change affects instead of patching around it.
- The guidelines at the end of this file apply to every stage.

## Stage 1: Interview

No design or code in this stage.

How to interview:
- First read what the user already said and look at the repo if there is one
  (logo files, fonts, colours, existing pages, domains). Never ask something
  you can find out yourself; say what you found and ask them to confirm.
- One question at a time, short and concrete. Offer options when the likely
  answers are few.
- The user answers briefly and loosely. If an answer is vague ("make it
  nice", "like the board"), follow up once with a sharper question or two
  concrete alternatives. Do not accept an empty answer for a required item.
- Push back when answers conflict (light references, dark product) and make
  them choose.
- If they say "you decide", decide, say what you chose and why, and move on.
- Stop when every required item is answered. Do not pad with extra questions.

Required questions:
1. What is this product and what is it for?
2. Who uses it, and on what (desktop, phone, both)?
3. Inspiration: links, boards, screenshots. If any need a login, get access
   or the images now.
4. What do they like in each reference (layout, colour, type, motion)? What
   do they dislike about the current UI?
5. How should it feel, in a few words? Dense or airy? Playful or serious?
6. Brand: which logo is current, which fonts and colours, where the files
   live. Follow the brand or a fresh look?
7. Light or dark by default? Both themes?
8. Which screens exist today, and which matter most?
9. What should it grow into later (other areas, other users)?
10. Real names to use: public domain, internal domain, email addresses,
    product and team names, other platforms that appear in it.
11. What must not change (backend, routes, auth, form fields, framework)?
12. How far to go: brief only, clickable example, proof-of-concept export,
    or production-ready? Who wires in the backend?

Ask if relevant: account, workspace, or mailbox switching; search or a jump
menu; notifications; which numbers matter most on charts; empty, loading,
success, and error states; how much motion and illustration; anything from
AI-made UIs they never want again.

Result: `UI-BRIEF.md` with headings Project, Users, Inspiration and what to
take from it, Feel, Brand assets, Theme, Screens, Future scope, Real names and
domains, Constraints, Delivery, Open questions. Mark anything you decided
yourself as "assumed". Send it, then ask whether to go on to research.

## Stage 2: Research

- Open every reference in the brief and look at it properly. If one will not
  open, say so at once and say exactly what you need.
- Look at the project's existing look and any sister apps.
- Look at the component and inspiration sites in the guidelines for patterns
  that fit.
- Write down what the references share: layout, surfaces, colour, type,
  shapes, motion.

Then write a short design plan, before any building:
- **Colour:** 4 to 6 named colours with their hex values and what each is
  for (background, surface, text, accent, status).
- **Type:** the typefaces, the role of each, and the size steps.
- **Spacing and shape:** one spacing scale (for example steps of 4px) and the
  corner radii.
- **Layout:** one sentence plus a rough text sketch of the main screen.
- **The one memorable thing:** the single element that makes this design its
  own. Everything else stays quiet.

Check the plan against "Signs of a generic AI design" in the guidelines. If
any part is what you would produce for any similar product, change it and say
what you changed.

If the user is unsure about the direction, offer two or three small
variations of one key screen and let them pick, instead of building the whole
example on a guess.

Result: a short direction summary: the shared patterns, the direction you
recommend, the design plan, where the references and the existing product
disagree and which you picked, and the decisions you need from the user.
Send it, then ask whether to build the example.

## Stage 3: Clickable example

Build one self-contained HTML file with sample data, outside the real app.
Follow "What the example must be" in the guidelines: every screen, clickable,
realistic sample data, light and dark, phone layout, nothing loaded from
outside. Build from the design plan: define the colours, type sizes, spacing,
and radii once as named variables and use only those. Run the "Quality floor"
checks before sending.

Then iterate: the user sends short corrections; apply each one, resend the
file with a few screenshots, and say what you checked and what you did not.

Result: the example file. When the user says it is good, ask which they want:
export as a proof of concept (4a), build production-ready (4b), or stop here.

## Stage 4a: Export as a proof of concept

- New branch off the current main branch, or a plain folder if there is no
  repo. No pull request unless asked.
- Put the example in its own folder, separate from the running app, and leave
  the running app unchanged.
- Include the single-file preview and a split version (markup, styles,
  script) that is easier to wire in.
- Include a README: screens, how to open one directly, what is sample data,
  and anything that affects wiring (security headers, where fonts and icons
  come from, licences).
- Leave out abandoned drafts.

Result: the branch or folder link. Say plainly that it is sample data only.

## Stage 4b: Production-ready

Only after explicit approval of the example.

1. **Plan first.** Read the real app: how pages are rendered, routing, forms,
   auth, security headers, tests, build and deploy. Send a short plan: files
   that change, order of work, risks, open questions. Wait for the OK.
2. **Agree the split.** Ask what the user wires themselves. Default: you do
   the front end; routes, handlers, data, auth, and infrastructure stay as
   they are unless the user asks.
3. **Build in the app's own way.** Use the existing stack and conventions. No
   new framework or build step without agreement. Keep form actions, methods,
   and field names. Obey the app's security headers (serve fonts and icons
   from the app itself if outside sources are blocked).
4. **Replace sample data with real data** screen by screen. Where real data
   does not exist yet, show a designed empty state, never invented numbers.
5. **Finish the states.** Loading, empty, error, and success for every
   screen; keyboard use and focus; reduced motion; a fallback where heavy
   effects such as blur are unsupported or slow.
   - Tabs, filters, and pages keep their state in the address, so refresh,
     back, and sharing a link all work.
   - Navigation uses real links, so opening in a new tab works.
   - Destructive actions ask for confirmation or offer undo.
   - Actions respond at once (pressed state, then the result); loading
     indicators wait a moment before showing so fast responses do not flicker.
   - Run the full "Quality floor" list.
6. **Check it.** Run the app locally with realistic data, look at every
   screen in light, dark, and phone width, run the project's tests and
   checks, and add tests for the new pages where the project has tests.
7. **Deliver.** Branch off current main with screenshots. Open a pull request
   only if asked. Never merge or deploy without being told to.

Result: the branch, screenshots, what was tested, and what is still not real.

---

# UI build guidelines

How I want UI work done, on any project. The look changes per project: I supply
the inspiration and say how it should look. These rules cover how to get from
that to a finished interface, what to do, and what not to do.

Paste this file into the chat at the start of a UI task.

## 1. Order of work

Do these in order. Do not skip ahead.

1. **Wait for my direction.** Do not start building the moment I mention a
   redesign. I will send inspiration and say what I want first.
2. **Research before designing.**
   - Look at every reference I send (boards, sites, screenshots). If one will
     not open (login, private board), tell me straight away and say exactly
     what you need from me.
   - Look at the project's existing look: logo, fonts, colours, other apps in
     the same product.
   - Write down what the references have in common: layout, surfaces, colour,
     type, shapes, motion.
3. **Say what you concluded.** A short summary of the patterns you found and
   the direction you recommend. If my references disagree with the existing
   product (for example light references, dark product), say so and pick one
   with a reason.
4. **Build a clickable example first.** One self-contained HTML file with
   sample data, before touching the real app. I react to things I can click,
   not descriptions.
5. **Iterate on the example.** I will send short corrections. Apply each one
   and send the updated file.
6. **Hand over for wiring.** When I say it is good, put it on a branch in a
   form that is easy to wire into the real app. I usually do the backend
   wiring myself.

## 2. What the example must be

- **Every screen, not one.** If the product has nine pages, the example has
  nine pages. Include detail views, forms, and pop-up windows.
- **Clickable.** Navigation works, tabs switch, menus open, buttons give
  feedback.
- **Realistic sample data.** Believable names, numbers, dates, and text from
  the project's world. Label it as sample data.
- **The whole future product, if I describe one.** If I say the tool will later
  include other areas, design the shell for all of them and mock the future
  areas too, even if only the first is being built now.
- **Light and dark.** Both themes, switchable.
- **Phone layout.** It must work at phone width with no sideways scrolling.
- **One file I can open.** No install, no server, no outside downloads.

## 3. Do

- **Use the project's real brand.** Official logo files, fonts, and colours
  from the project itself. Use the newest logo; if there are several, ask
  which is current instead of guessing.
- **Use the real domains and addresses.** Ask or check which domain is public
  and which is internal. Do not invent email addresses on the wrong domain.
- **Use real logos for other companies.** If the UI mentions a platform or
  website, show its actual logo in its actual colours, not initials in a box
  or a coloured dot.
- **Use a real icon set.** One consistent set (Lucide is my default), a
  different icon for each nav item and action. Never emoji as icons.
- **Give the brand mark some colour.** Do not leave the logo as a plain black
  tile; use the brand colour or gradient.
- **Keep colour quiet.** Neutral cards with a small colour marker (a thin
  stripe, a dot, a small chip). Colour is for status and emphasis.
- **Add depth and atmosphere.** Soft backgrounds (blobs, waves, gradients),
  layered surfaces, soft shadows, large rounded corners where the references
  call for it.
- **Add small motion.** Numbers count up, charts draw in, bars grow, progress
  animates, a clear success moment after an important action. Motion should
  answer something the user did or show data arriving. Respect the
  reduced-motion setting.
- **Pick one memorable thing.** One bold element per design; keep the rest
  quiet and disciplined. Before sending, remove one decoration.
- **Work from a small set of named values.** Colours, type sizes, spacing,
  and radii are defined once and reused, never typed in as one-off numbers.
- **Design the in-between states.** Empty states with an illustration and a
  next step, loading or progress states, success, and error.
- **Add the standard conveniences.** Search or a jump menu (Ctrl+K), toasts
  for results, an account or workspace switcher wherever one person can have
  several (mailboxes, teams, accounts).
- **Borrow patterns from component libraries.** Pill segmented controls,
  big number plus a small change chip, rounded charts, stacked toasts. Take
  the pattern, restyle it to the project.

## 4. Do not

- **No generic AI look.** No bare default styling, no plain header with a row
  of links, no unstyled tables, no placeholder grey boxes.
- **No starting before I have given direction.**
- **No backend work unless asked.** Front end only by default: do not change
  routes, handlers, data, auth, or infrastructure. Keep form names and
  actions the same so my wiring is easy.
- **No old or guessed logos.** No mascots or marks I did not ask for.
- **No big blocks of loud colour.** No red, orange, or green filled cards for
  ordinary items.
- **No letters-in-a-box in place of a logo.**
- **No fake placeholder text.** No lorem ipsum, no "Item 1 / Item 2".
- **No outside dependencies in the example.** No CDNs, no fonts or scripts
  loaded from other sites. Inline fonts, icons, and logos.
- **No new framework or build step** in an existing project unless I agree.
- **No changing the brand's fonts or palette** because a tool suggested a
  nicer pair. Inspiration tools are for ideas, not for replacing the brand.
- **No pull request or merge unless I ask.** A branch is enough.

## 5. Checking your own work

Before sending anything:

- Open every screen and look at it. Take screenshots and actually read them.
- Check for script errors in the browser.
- Check dark mode and phone width, not just desktop light mode.
- Look for cut-off text, overlapping elements, menus hidden behind other
  things, and sideways scrolling.
- Click the interactive parts you added.

Then tell me honestly what you checked and what you did not. "I checked six
screens in light mode; dark and mobile were not re-checked" is what I want.
Do not say everything works if you only looked at one screen.

## 6. How to talk to me

- Short messages. Say what changed, in plain words, grouped by area.
- Always attach the updated file, and a few screenshots.
- My feedback is short and sometimes vague. If it has two possible meanings,
  pick the most likely, do it, say which one you picked, and offer the other.
  Do not stop and wait for a small ambiguity.
- Ask me only for real decisions (which logo is current, light or dark by
  default) or for things only I can give (logins, files).
- Say what is not real yet: which controls are visual only, which data is
  invented.
- Flag things I should know but did not ask about, in one line (for example,
  other companies' logos are trademarks with their own usage rules).

## 7. Handing over

When I approve the example:

- New branch off the current main branch. No pull request unless I ask.
- Put the example in its own folder, separate from the running app, and leave
  the running app unchanged.
- Include both the single-file preview and a split version (markup, styles,
  script) that is easier to wire in.
- Include a short README: what screens exist, how to open one directly, what
  is sample data, and anything that affects wiring (security headers, where
  fonts and icons come from, licences).
- Leave out abandoned drafts.

## 8. Quality floor

Every design meets these without being asked. They come from the WCAG 2.2
accessibility standard and Vercel's Web Interface Guidelines.

Colour and contrast:
- Text has a contrast ratio of at least 4.5:1 against its background (3:1
  for large text). Check light greys, placeholders, and captions.
- Borders of inputs, icons, and focus rings have at least 3:1.
- Colour is never the only signal: errors and statuses also have text or an
  icon.
- Hover and pressed states are more visible than the resting state, not less.

Spacing and shape:
- Every gap comes from the one spacing scale.
- A rounded element inside another has a smaller radius (outer radius minus
  the padding between them).
- Everything lines up with something on purpose.

Type and numbers:
- Numbers that change or sit in columns use equal-width digits
  (`font-variant-numeric: tabular-nums`).
- Long names, emails, and titles have a plan: cut off with an ellipsis, limit
  to a set number of lines, or wrap. Test with the longest real value.
- Text lines stay under about 80 characters.

Interaction:
- Everything works by keyboard, and every focusable element shows a visible
  focus ring.
- Click and tap targets are at least 24 by 24 pixels, 44 on phones. A label
  and its checkbox are one target.
- Text inputs are at least 16px on phones (smaller makes iPhones zoom in).
- Every button has hover, pressed, focus, disabled, and loading states.
  Hover styles apply only on devices that can hover.
- A disabled button says why.

Motion:
- Interaction animations are under about 200ms and animate only position,
  scale, and opacity.
- No blanket fade-and-slide-in on every section and no hover animation on
  every card.

States and layout:
- Check each screen empty, with one item, with hundreds, and with an error.
  Every state offers a next step.
- Loading placeholders match the final layout so nothing jumps.
- Images reserve their space before they load.
- No sideways scrolling at 320, 768, and 1440 pixels wide.

## 9. Words in the interface

- Name things the way the user would, not the way the system is built.
- A button says what it does: "Save changes", not "Submit".
- An action keeps one name everywhere: "Publish" leads to "Published".
- Errors say what happened and what to do next, in plain words.
- Empty states say what will appear here and how to add the first one.
- Labels that open something more or show progress end with an ellipsis:
  "Rename…", "Saving…".
- No filler headings or labels that repeat what is already obvious.

## 10. Signs of a generic AI design

These are fine when the brief asks for them. They are a problem when they
appear by default. If the plan has one that the brief did not ask for,
replace it.

- A purple-to-blue gradient on white with Inter or another default font.
- Cream background, serif headline, terracotta accent.
- Near-black background with one neon green or orange accent.
- Everything chopped into identical rounded cards with the same grey shadow.
- A small all-caps label above every heading.
- One word of the headline in a different colour or italic.
- Numbered markers (01, 02, 03) on things that are not steps.
- An arrow added to every link and button.
- Big number, small label, three stats, gradient: the default hero.
- Emoji used as icons.
- Every section fading and sliding in on scroll.

## 11. Tools worth using

- **Component inspiration:** bencho.dev, rareui.com, ui.watermelon.sh,
  kobra.systems, boardui.com, uiarc.dev.
- **Icons:** lucide.dev.
- **Brand logos:** Simple Icons.
- **Backgrounds:** haikei.app style blobs and waves.
- **Illustrations:** undraw.co style, recoloured to the theme.
- **Motion:** small animations in the LottieFiles spirit; plain CSS is fine.
- **Palette and font checks:** realtimecolors.com, fontjoy.com, only when the
  project has no brand of its own.
- **Colour scales with matching dark mode:** Radix Colors.
- **Contrast checking:** any WCAG contrast checker, and the vision deficiency
  emulation in Chrome DevTools.
- **Interface detail reference:** vercel.com/design/guidelines.

## 12. Per-project brief (stage 1 fills this in)

- Project and what it is for:
- Who uses it:
- Inspiration (links, boards, screenshots):
- How I want it to feel:
- Brand assets (logo, fonts, colours) and where they live:
- Public domain / internal domain:
- Screens that exist today:
- Things it should grow into later:
- Light or dark by default:
- What must not change (backend, routes, auth):

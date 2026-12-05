# Panton Scheduling Assistant

Kit version 1.0.0

An AI scheduling co-pilot for the Pantons (35th Fighter Squadron) weekly flying schedule. It runs in **one weekly conversation** in GenAI.mil using ordinary file uploads. People build, approve and publish the schedule; the assistant answers questions, checks drafts and flags conflicts concisely.

Everything you need is in this one folder. There is nothing to install.

## Get it

1. Click the green **Code** button near the top of this page, then **Download ZIP**.
2. Right-click the downloaded file and choose **Extract All**.
3. Put the extracted folder in your approved scheduling location. Rename it **Panton Scheduling Assistant** if you like.
4. Open **START HERE.docx**.

## What is in the folder

| File or folder | What it is for |
| --- | --- |
| START HERE.docx | One page: how to start your weekly chat, helpful inputs, example questions, and how to update. |
| Scheduling Assistant.txt | The single instruction file you drag into GenAI.mil at the start of the week. |
| Squadron Rules.docx | The squadron's own rules, one per line. Yours to keep and edit; the DO approves every rule. |
| REFERENCE | The squadron Scheduling SOP and weekly QC and Buy-Sell checklist, for people to read. |

The REFERENCE documents are dated 17 Sept 2026. In a few places they still mention older working records that this kit no longer uses.

## How a week works

1. Open **one** GenAI.mil chat for the week and turn on **DoW Publications**.
2. Drag in **Scheduling Assistant.txt**, **Squadron Rules.docx**, and the weekly inputs you have so far.
3. Use that **same conversation all week**:
   - **Tuesday planning:** ask about checkrides, upgrades, priorities and constraints, or test placement ideas.
   - **Wednesday drafting:** drop in draft schedules to flag conflicts or prep the integration meeting.
   - **Thursday QC & Buy/Sell:** drop in the candidate schedule for Full QC, ask for the **Buy/Sell brief**, and tell the chat what the DO decided.
   - **Friday publish & execution week:** check directed edits before publishing, and ask for clean swaps when execution changes happen.
   - **Handoff (optional):** if another scheduler takes over mid-week, ask for a **handoff summary** and pass it along with the latest schedule.

## Squadron rules

**Squadron Rules.docx** holds one rule per line, each with an ID and how strict it is, grouped by category:

- Edit or add a line directly in Word, or ask the assistant in chat to format a rule line ready to paste.
- When someone corrects the assistant during the week, it uses the correction right away and offers a one-line proposed rule for the DO.
- Proposed rules sit in Part 2 of **Squadron Rules.docx** and are not applied until the DO approves them and moves them to Part 1. The assistant never edits **Squadron Rules.docx** and never invents rule content.

## Updating

1. Download and extract the kit again, **somewhere else**. Never extract it on top of your working folder.
2. Copy the new **Scheduling Assistant.txt** and **START HERE.docx** into your working folder.
3. Keep your own **Squadron Rules.docx** (check "What changed" below in case Squadron Rules has an update).

## What changed in 1.0.0

- **One weekly conversation, one prompt file.** **Scheduling Assistant.txt** replaces all 9 files in **TASK FILES**. Open one chat in GenAI.mil for the week and ask questions or drop in schedules naturally—no more opening a new chat for every step.
- **No more WEEK FILEs or WEEKS template folder.** The weekly chat remembers the week. Ask for a short plain-English handoff summary only if another person takes over. The helpful inputs list now lives right on **START HERE.docx**.
- **Shorter, ops-room answers.** Quick questions get 1–4 line answers; draft and QC checks list only real conflicts and approvals needed (one line per item, no bracketed system codes, no `Step X of Y` gates or `YOUR NEXT STEP` boxes). Heavy extras—30-day upgrade forecasts, downside what-ifs, optional optimizations and rule formatting—run only when you ask.
- **DoW Publications.** Connector references now use **DoW Publications** (replacing the old GAMECHANGER label). Confirmed regulation conflicts are listed individually, while unverified checks collapse into one short summary line.
- **Validated Squadron Rules (40 rules across 8 categories).** Every rule in **Squadron Rules.docx** was validated for 1.0.0: explicit `IPOR` and upgrade `IP` requirements (including `IPUG` `IPOR` restrictions, `LAO` with `IP`, `#2` `IP` when leading above LOX qual, `SQ/CC` & `DO` same-go check, and DV/senior-leader pairings), Monday/Wednesday pit preference, `IPOR`-to-`IPOR` double-turn prohibition, `GONK` `MEETING` vs. immovable conflict handling, 12-hr crew rest/FDP with default 3-hr pre-takeoff / 2-hr post-land buffers, `Top 3`/`SOF`/`VDO` coverage, `SCL` and `F-16D` tail checks, booked airspace/`RNET`/`FCF`/Kunsan checks, unified CAF priority order, and `DO`-signed `AFIMT 2407` routing to Maintenance.

**If you are updating from 0.8.0 or earlier:**

- Download and extract the new kit **somewhere else**.
- In your working folder, delete **TASK FILES** (and **WEEKS/_COPY ME - New week**, keeping any real schedules or inputs you saved).
- Copy in the new **Scheduling Assistant.txt** and **START HERE.docx**.
- Replace your old **Squadron Rules.docx** with the newly validated 1.0.0 **Squadron Rules.docx** (save a backup of your old file first, and copy over any extra custom rules your DO added that are not already in Part 1).

## Approval and evidence

Humans create and edit schedules, coordinate, approve and publish.

- **Thursday Buy/Sell is the formal DO buy, and only when the DO explicitly approves.** The exact presented schedule plus the recorded directions is the approved version.
- **Carrying out those directions faithfully needs no routine second buy.** A materially different solution goes back to the DO.
- **Publication is a separate human action.** Every waiver needs the DO and the applicable waiver authority.

Regulation checks (currency, qualification, crew rest and duty, evaluations, syllabus and others) must come from official **DoW Publications** lookups in GenAI.mil when not already answered by Squadron Rules or your trackers. When a regulation cannot be confirmed there, the assistant flags it briefly for a person to check rather than guessing from memory or web search.

No assistant output certifies full compliance or grants approval.

## Use it responsibly

Use only systems and locations authorized for your material. Keep real schedules and personnel data in your approved scheduling location, never on GitHub.

## For maintainers

Every file here is generated. Do not edit files in this repository by hand: change the sources in the private maintainer repository and rebuild.

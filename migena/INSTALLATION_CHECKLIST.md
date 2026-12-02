# Till Installation To-Do List — Client Migena

A single-visit, turn-key Electronic Point of Sale (EPOS) installation
checklist for the cafe and brunch job described on the client portal
page (`migena/index.html`).

> **How to use this document:** work top to bottom. Start with the
> open questions for the client at the top and chase every answer
> before the visit. Tick every box in Sections 1 and 2 before
> leaving home. Section 5 is the system design and the safe order
> to bring the devices up; follow the numbered phases in Section 6
> on the day. Section 7 holds the health and safety rules, Section 8
> lists the work an Artificial Intelligence (AI) agent can complete
> through the SumUp web interface before you arrive, and Section 9
> is the staff training plan.

## Status on 19 November 2026

**Done off-site:** the new menu is imported (189 items, 22 categories,
Section 8.4), 21 modifier sets are built and attached, the "Green's
Ambassador" role exists, POS Plus shows as active (a monthly trial until
25 November 2026 on 19 November, and paid for as the operator confirmed
on 23 November 2026), and order sync, ticket printing and parked
orders have been tested on the live devices. The customer-facing SumUp
business profile now reads EGGI'S and carries the landline and a
statement descriptor (Section 8.5).

**Open:** the registered-name chain. The client must change the
official registered business name from "Greens Kitchen" to "EGGI'S"
herself, with HMRC, the council, the insurer and the bank, before
SumUp Support will change the account record (Section 8.5). Also
open: the drawer-capable printer (the client is ordering it), six
staff e-mail addresses, the remaining branding details (the VAT
number, the logo and the receipt footer wording), the annual versus
monthly POS Plus question, the empty "19 Drink Extras" category, and
the wine and spirits tile names.

**Not started:** the on-site visit itself.

---

## Open Questions for the Client

Every question below is still open in the job file, apart from the
ones already ticked. Chase the rest by telephone or e-mail the day
before the visit: each one can cost an hour of on-site time, and the
first two groups can stop the job outright if they are still open on
arrival.

### A. Answers needed before you travel

- [ ] Cash drawer and its printer: the client will order the
      drawer-capable printer themselves and have it delivered after
      the visit (agreed 18 November 2026), so the drawer stays
      packed on the day and the till takes cash into a lockable
      tray until the printer arrives. Chase two answers: the date
      the printer is expected, and which printer was ordered. The
      recommended unit is the Epson TM-m30III, UK model
      C31CK50112A0, £226.80 including VAT from pos-hardware.co.uk
      (Rule U1). If the client has not ordered by the visit, record
      that the drawer cannot be tested and leave the interim cash
      routine with the manager (Section 5.8).
- [ ] What are the exact model numbers of the Solo counter
      printer, the kitchen Terminal, and the receipt printer that
      ships with the POS Lite register?
- [ ] Does the register's receipt printer have a cash-drawer port
      (the socket marked "DK"), and is it 24 volts? (Rule U1 —
      without one the drawer cannot open.)
- [x] Written menu and price list: the new menu arrived as seven
      photographs on 18 November 2026 and is already in the
      catalogue (Section 8.4). Confirm that this menu is the one
      going live, and ask whether the wine, spirits and beer pages
      are being served from opening day.
- [ ] Rename to EGGI'S and receipt branding: the menu cover
      (photograph ending 639) shows "EGGI'S", the line "COFFEE ·
      BRUNCH · PRIVATE EVENTS", the Instagram handle @eggis.london
      and the telephone number 020 8882 88 55, and the receipt
      carries the same landline (confirmed 19 November 2026). The
      slogan is "Coffee, Brunch, Private Event" (confirmed 19
      November 2026), although the menu cover prints it as "PRIVATE
      EVENTS" in the plural — confirm which form goes on the
      receipts, the portal and the Uber Eats listing, and have the
      menu artwork corrected if the singular is right.
      **Done 19 November 2026:** the customer-facing SumUp business
      profile now reads EGGI'S, with the landline and the statement
      descriptor EGGIS (Section 8.5). The dashboard header still
      says "Greens Kitchen", because that is the registered name,
      which only SumUp Support can change. That request is drafted in
      Section 8.5, but it cannot succeed until the client changes
      the official registered business name herself; Section 8.5
      lists where.
      **Still needed:** the VAT number (or confirmation that the
      business is not VAT registered), a logo of at least 128 by
      128 pixels, and the receipt footer wording. Change the portal
      copy, the Uber Eats store name and the Google Business Profile
      on the same day, so no customer meets two names.
- [ ] The staff role is called "Green's Ambassador", after the old
      brand. Confirm that it becomes "Eggi's Ambassador", and rename
      it before the staff are briefed, so the till does not
      contradict the signage.
- [ ] Staff for PIN logins: six names received on 18 November
      2026 — Egi, Zina, Laura, Yian, Luan and Yusuf — to carry the
      "Green's Ambassador" role created in the account. SumUp adds
      a team member by e-mail address, so one address is needed
      per person, which is probably beyond what this business is
      prepared to do; without separate addresses, separate
      profiles cannot be created and sales cannot be attributed to
      an operator. Decide one: obtain six addresses, share one
      address, or accept a single shared till login. The manager is
      Migena Lika (named 18 November 2026), who holds refund
      permission and runs the training session.
- [ ] Has the cafe layout plan been sent, showing the counter,
      kitchen Terminal position, router location and nearby power
      sockets?
- [ ] Are the SumUp merchant login details ready, with the account
      holder's mobile phone to hand for the two-factor
      authentication (2FA) verification code?
- [ ] Are the thermal paper rolls on site in the right sizes —
      57 mm, 58 mm and 80 mm?
- [ ] POS Plus: paid for, as the operator confirmed on 23 November
      2026. Still to confirm: whether it is an annual commitment or
      monthly, and the renewal date. The client said on 18 November
      2026 that they hold a year's plan. On that day the Plans page
      read "POS Plus, £46.80 per month, free trial until 25 November
      2026" on a card ending 4669, and Invoice history showed no
      invoices. The shop opens on 22 November 2026, and order
      synchronisation and multi-printer roles depend on this plan
      staying active. (Rule U2.)
- [ ] Should the till track stock levels, or is inventory tracking
      not wanted?
- [ ] Catalogue tidy-up before go-live: the live catalogue holds
      189 items in 22 categories, and the category "19 Drink
      Extras" imported with no items in it, because the extras
      (oat milk, syrups, extra shot, whipped cream) are better
      offered as modifiers. Confirm that the Milk, Coffee Extras
      and Syrups modifier sets are still wanted, and delete or fill
      the empty category (Section 8.4).
- [ ] The client wants Uber Eats integrated into the system, and
      asks whether one kitchen printer can serve both the cafe
      orders and the Uber Eats orders. Confirm the client wants the
      integration, that the Uber Eats for Restaurants tablet is on
      site, and who supplies the Uber Eats store URL. (Rule U6.)
- [ ] What gratuity percentages should the till suggest, and can
      the customer skip the tip?
- [ ] Who meets the engineer on arrival, and is the owner
      available to agree the cable routes before anything is fixed
      to the skirting?

### B. Answers needed on arrival, before configuration

- [ ] Which physical printer sits between the register and the
      cash drawer, and does it pass the "Open cash drawer" test?
      (Rule U1 — the one open item that can stop the job.)
- [ ] Re-check on arrival that POS Plus still shows as active on
      the Plans page. It was active on 18 November 2026, and the
      operator confirmed on 23 November 2026 that it has been paid
      for. If the plan has been cancelled since, order synchronisation
      and multi-printer roles will be missing. (Rule U2.)
- [ ] Which existing wall socket feeds the register, which feeds
      the Solo counter printer, and which feeds the kitchen
      Terminal's USB-C charger? (No new socket work on this job.)
- [ ] Is the guest Wi-Fi on a separate network from the till?
- [ ] Do the POS Lite, the Solo and the Terminal all report the
      same app version before synchronisation is enabled? (Rule
      U5.)
- [ ] Is the manager present and available for the 90-minute
      training session in Section 9.3?
- [ ] Is opening-day shadowing agreed for Sunday 22nd November
      2026, and does it sit inside or outside the fixed £450
      package? (Section 9.5.)
- [ ] If the window overruns, is the overtime at £50 per hour
      agreed verbally before it is incurred? (Section 1.)

---

## 1. Destination, Job and Contacts

| Item | Detail |
|---|---|
| Job | SumUp cafe till installation, single visit |
| Destination | **345 Green Lanes, London N13 4JG** |
| Area | Palmers Green, North London (satnav postcode: N13 4JG) |
| Client | Migena Lika (primary contact) and Egzon Qelia |
| Trading name | **EGGI'S** (was Greens Kitchen, renamed 19 Nov 2026) |
| Slogan | Coffee, Brunch, Private Event |
| Target go-live | Sunday 22nd November 2026 |
| On-site window | Up to 5.5 hours (fixed £450 package) |
| Overtime rate | £50 per hour, billed in 30-minute increments of £25 |
| Engineer | Neville Bryce, IToldYouSo Computing |
| Engineer phone | 020 4520 9114 |
| Engineer base | Corringham Court, Corringham Road, London NW11 7BY |

### 1.1 Equipment being installed

The client has confirmed three devices plus the cash drawer:

1. **SumUp POS Lite register with cash drawer:** the SumUp Point
   of Sale (POS) system on the 13-inch Full High Definition (Full
   HD) touchscreen countertop — the central hub for the catalogue,
   staff Personal Identification Number (PIN) logins, orders,
   payments and reports — plus the SumUp Cash Drawer (330A), a
   24-volt drawer that can only be triggered through a
   drawer-capable receipt printer (Section 5.3, rule U1).
2. **SumUp Solo and Printer All-In-One:** the Solo and counter
   printer bundle at the front counter. The Solo card reader docks
   into the counter printer, takes contactless, chip and mobile
   wallet payments, and prints the customer receipt; it also runs
   standalone over built-in 4G data and Wi-Fi.
3. **SumUp Terminal All-In-One (kitchen):** a standalone
   touchscreen device with a built-in 58 mm thermal printer,
   mounted in the kitchen as the order device — it shows the team
   what to prepare next through order synchronisation (Section
   5.3, rule U2) and can print order tickets itself.
4. **Network:** the premises already has a working on-site Wi-Fi
   network; the Solo and the Terminal also carry built-in 4G as a
   failover path.

**Not installed on the day (client-supplied, ordered later):** the
drawer-capable receipt printer for the counter till. The client is
ordering it themselves and it arrives after the visit (agreed 18
November 2026). The Epson TM-m30III, UK model C31CK50112A0, is the
recommended unit and is on SumUp's list of drawer-capable printers
(Rule U1). Until it arrives, the cash drawer stays in its box and
cash is handled from a lockable tray with a fixed float (Section
5.8). Do not buy or pre-order a printer on the client's behalf
without written agreement.

### 1.2 Confirm these client items before travelling

The client agreed to provide the following ahead of the visit. Check
each one by telephone or e-mail the day before, because each one can
cost an hour of on-site time if missing.

- [ ] SumUp Cash Drawer (330A) delivered and stored, with its key
      and its RJ11 lead. It is not wired up on this visit, because
      its printer arrives later (Section 1.1).
- [ ] Exact model numbers for the Solo counter printer and the
      kitchen Terminal, plus the make and model of the receipt
      printer that ships with the POS Lite register.
- [x] Written menu and price list: new menu received as seven
      photographs on 18 November 2026 and imported as 189 items in
      22 categories (Section 8.4).
- [ ] Names of the staff needing Personal Identification Number
      (PIN) logins: Egi, Zina, Laura, Yian, Luan and Yusuf, with
      one e-mail address per SumUp profile if separate profiles
      are wanted (Section A).
- [ ] Cafe layout plan showing counter, kitchen Terminal position,
      router location and nearby power sockets.
- [ ] SumUp merchant login details ready, with the account holder's
      mobile phone nearby for the two-factor authentication (2FA)
      verification code.
- [ ] Thermal paper rolls on site in the right sizes: 57 mm for the
      Solo counter printer, 58 mm for the Terminal and 80 mm for
      the register's receipt printer if it is an Epson-style unit.
- [x] SumUp subscription plan: POS Plus, confirmed by the client
      and verified active in the account on 18 November 2026
      (free trial until 25 November 2026, then £46.80 per month).
      Re-check it before the kitchen flow is configured (Section
      5.3, rule U2).
- [ ] Confirmation of whether the register's receipt printer has
      a cash-drawer port (the socket marked "DK") — rule U1.

---

## 2. Tools, Parts and Cables to Bring

Print this section and tick each line into the van. Everything here
fits in one toolbox plus a cable bag. Quantities assume one counter
till, a kitchen device that needs mains power, and any network run
of up to about 15 metres.

### 2.1 Hand tools

- [ ] Cross-head and flat-head screwdrivers (precision set plus one
      medium size).
- [ ] Four-way screwdriver or bit set with Pozi and flat bits.
- [ ] Cordless drill/driver with a charged spare battery, plus
      masonry and wood bits (6 mm and 8 mm) for any brackets.
- [ ] Small claw hammer for nail-in cable clips.
- [ ] Side cutters / diagonal snips (also used to trim cable ties).
- [ ] Needle-nose pliers and combination pliers.
- [ ] Cable stripper and a Registered Jack 45 (RJ45) crimping tool
      that also crimps Registered Jack 11 and Registered Jack 12
      (RJ11/RJ12).
- [ ] Punch-down tool, only if terminating a wall socket.
- [ ] Electrician's safety cable knife or a hooked cable stripper.
- [ ] Tape measure (3 metres) and a small spirit level (300 mm).
- [ ] Cable puller / draw tape for fishing a run behind skirting or
      under a counter.
- [ ] Multi-detector (cable, pipe and metal) — mandatory before any
      drilling or nailing into a wall or skirting board.
- [ ] Torch or head torch; phone torch as backup.
- [ ] Two-step or three-step ladder with rubber feet (do not stand on
      chairs, crates or the counter).
- [ ] Cable tie tensioning tool, or use the side cutters flush.

### 2.2 Cables and connectors

- [ ] Category 5e (Cat5e) or Category 6 (Cat6) Ethernet patch leads in
      mixed lengths: 0.5 m, 1 m, 2 m, 3 m, 5 m and one 10 m.
- [ ] Bulk Ethernet cable (one 30 m box or a 10 m pre-made run) plus
      a spare pack of RJ45 plugs and boot strain reliefs, in case the
      kitchen run must be made to length on site.
- [ ] RJ45 couplers (two) and a spare RJ45 plug pack.
- [ ] Universal Serial Bus (USB) printer cables: one USB Type-B at
      1 m and one at 2 m, plus one USB Type-C cable for the register.
- [ ] RJ11 cable for the cash drawer (normally supplied with the
      drawer; bring a spare 2 m lead anyway).
- [ ] Mains leads: a spare International Electrotechnical Commission
      (IEC) C13 "kettle" lead at 1 m, plus confirm which leads the
      register and printers shipped with.
- [ ] 4-gang extension lead, 5 metres, fused and Portable Appliance
      Testing (PAT) tested, plus a 2-gang lead at 3 metres.
- [ ] Socket tester (two-pole, GS388 style) to prove the chosen wall
      socket is earthed and wired correctly.
- [ ] One spare USB-C charging plug and cable (both the Terminal
      and the Solo charge over USB-C).
- [ ] A 5 m Ethernet patch lead for the register's receipt printer
      if it connects to the network by cable.

### 2.3 Fixing cables to the skirting board and counters

This is the part most often forgotten. Bring enough to run the whole
job tidily without a mid-job shopping trip.

- [ ] Self-adhesive cable clips, assorted sizes (4 mm, 6 mm, 8 mm),
      white to match painted skirting.
- [ ] Nail-in cable clips, small and medium, for sound painted timber.
- [ ] Mini polyvinyl chloride (PVC) trunking, 16 × 16 mm or
      25 × 16 mm, in white, roughly 10 metres, plus accessories:
      internal corners, external corners, joiners and end caps.
- [ ] Adhesive-backed trunking or raceway for runs where drilling is
      not permitted (tenant rules, tiled walls, hidden services).
- [ ] Self-adhesive cable-tie mounts (square bases with a loop) —
      ideal for under-counter tidying where nails cannot go.
- [ ] Self-locking cable ties: two packs of 4 × 100 mm, one pack of
      5 × 200 mm, one pack of 7 × 300 mm (black and natural).
- [ ] Reusable hook-and-loop (Velcro) cable ties, a pack of 20 — use
      these on data cables so they are never crushed by tension.
- [ ] Hook-and-loop cable wrap roll (3 m) for bundling the counter
      loom without cutting anything to length.
- [ ] Spiral wrap or braided sleeving, 10–20 mm diameter, 2 metres,
      for grouping power and data where they must travel together.
- [ ] Low-profile adhesive floor cord cover for any unavoidable
      cross-aisle run, plus a short rubber cable ramp (about 1 m) as
      a last resort.
- [ ] Black cloth gaffer tape, double-sided tape, masking tape and
      white marker labels for labelling both ends of every cable.
- [ ] Blutack or reusable adhesive putty for a temporary route that
      must be removed cleanly at the end of the day.
- [ ] Small cable staples — use with caution and only on power
      cables; never staple a data cable, as it damages the pairs.

### 2.4 Network and test equipment

- [ ] Laptop with a modern web browser and the SumUp dashboard
      session ready (see Section 8), plus this checklist printed.
- [ ] Wi-Fi analyser app on a phone, to measure 5 GHz signal
      strength (Service Set Identifier (SSID)) at the counter.
- [ ] RJ45/RJ11 continuity tester to prove a crimped lead before it
      is concealed behind skirting.
- [ ] Mobile phone with a 4G/5G hotspot available as a temporary
      internet failover while testing.
- [ ] Notebook and pen for the survey notes and cable schedule.

### 2.5 Consumables and sundries

- [ ] Thermal paper rolls in three sizes — 57 mm (Solo counter
      printer), 58 mm (Terminal) and 80 mm (register receipt
      printer, if fitted) — with at least two spare rolls of every
      size the devices actually take, even though the client was
      asked to supply them.
- [ ] Screen-safe electronic wipes and one microfibre cloth — never
      kitchen cleaner or a spray bottle near the screen.
- [ ] Isopropyl alcohol wipes for degreasing skirting before adhesive
      clips are stuck on.
- [ ] Small paintbrush or compressed-air puffer for paper dust.
- [ ] Hand sanitiser and a clean cloth (this is a food premises).
- [ ] AA and AAA batteries (spare, for clocks and accessories).
- [ ] Marker pen, label tape, small notebook.
- [ ] Empty boxes, bin bags and a fold-up crate for taking packaging
      and waste electrical equipment away at the end.
- [ ] Phone charger and power bank.
- [ ] Water bottle and a snack — the 5.5-hour window is continuous.

### 2.6 Documents and data

- [ ] This checklist, printed.
- [ ] The written menu and price list with staff names.
- [ ] The client's cafe layout plan.
- [ ] The service contract terms already accepted on the portal.
- [ ] Business cards and a printed copy of the handover cheat sheet
      to leave with the manager.

---

## 3. Nearest Hardware Shops to the Job

345 Green Lanes sits on the Palmers Green high street, so ordinary
hardware is within walking distance. Distances below are approximate
walking distances by road; check opening hours before travelling.

### 3.1 Walking distance (under 1 km)

1. **Home Fix Store** — 357 Green Lanes, N13 4JG (about 100 m
   from the job, effectively next door).
   - Hours: Mon–Sat 9:00–19:00, Sun 10:00–18:00.
   - Phone: 07340 962755.
   - Best for: cable clips, cable ties, trunking, electrical tape
     and small tools when something is missing from the kit.
2. **Pound plus store** — 327 Green Lanes, N13 4TY (about 150 m).
   - Hours: daily 9:00–20:00.
   - Best for: cheap sundries — tape, batteries, cleaning cloths.
3. **B&Q Local Palmers Green** — 284 Green Lanes, N13 5TU
   (about 0.5 km south, next to McDonald's).
   - Hours: Mon–Sat 9:00–19:00, Sun 11:00–17:00.
   - Phone: 0204 515 6181.
   - Best for: PVC mini trunking and accessories, cable clips,
     hand tools, extension leads and floor cord covers.
4. **Travis Perkins** — Bridge Drive, Broomfield Lane, N13 4EU
   (about 0.6 km east).
   - Hours: Mon–Fri 6:30–17:00, Sat 8:00–12:00, Sun closed.
   - Phone: 020 8886 6585.
   - Best for: bulk cable, trunking and a proper trade counter.
5. **Chris & Sons** — 152 Green Lanes, N13 5UN (about 1 km south).
   - Hours: Mon 9:00–20:00, Tue–Thu 9:00–18:00, Fri 9:00–17:00,
     Sat closed, Sun 10:00–14:00.
   - Phone: 020 8882 6862.
   - Best for: electrical and hardware sundries.

### 3.2 Short drive (under 5 km)

1. **Toolstation Wood Green** — Unit 5b, 550 White Hart Lane,
   N17 7BF (about 1.7 km south-east; the best cable specialist
   nearby).
   - Hours: Mon–Fri 7:00–20:00, Sat 7:00–18:00, Sun 9:00–16:00.
   - Phone: 0330 333 3303.
   - Best for: Cat5e and Cat6 patch leads, RJ45 crimping tools,
     cable ties, trunking and punch-down tools.
2. **Screwfix Enfield (Southbury)** — Unit 18 Lumina Park,
   Enfield EN1 1FS (about 4 km north-east).
   - Hours: Mon–Fri 6:00–20:00, Sat 7:00–18:00, Sun 9:00–16:00.
   - Phone: 0333 011 2112.
   - Best for: Ethernet cable, trunking, tools and extension
     leads; very early opening for a pre-job run.
3. **Toolstation Brunswick** — Unit 1, Brunswick Industrial Park,
   Brunswick Way (about 3 km east).
   - Hours: Mon–Fri 7:00–20:00, Sat 7:00–18:00.
   - Phone: 0330 333 3303.
   - Best for: an alternative Toolstation branch if Wood Green
     is out of stock.
4. **B&Q Local Wood Green** — 48–50 High Road, N22 6BX
   (about 2.5 km south).
   - Hours: Mon–Sat 8:00–20:00, Sun 11:00–17:00.
   - Best for: an alternative B&Q branch with a larger range.

**Priority order if supplies run out mid-job:** Home Fix Store (walk,
about 2 minutes) → B&Q Local Palmers Green (walk, about 6 minutes) →
Toolstation Wood Green (drive, about 5 minutes).

---

## 4. Off-Site Preparation (Day Before)

1. [ ] Charge the laptop, phone, drill batteries and the SumUp Solo
       reader (bring the reader's charger).
2. [ ] Complete the Artificial Intelligence (AI) web-interface work in
       Section 8: catalogue import, categories, modifiers, receipt
       branding and staff profiles — and confirm the account is on
       the POS Plus plan (Section 5.3, rule U2).
3. [ ] Export a backup copy of the item catalogue as a Comma
       Separated Values (CSV) file and keep it with the job notes.
4. [ ] Confirm by telephone that every item in Section 1.2 is ready.
5. [ ] Print this checklist, the menu, the layout plan and the cheat
       sheet.
6. [ ] Pack the van against Section 2, then re-read Section 2 once
       more — a missing cable tie pack means a wasted morning.
7. [ ] Check the weather and the parking situation on Green Lanes
       (the high street has metered bays and bus lanes).
8. [ ] Send the client a short "see you tomorrow" message with your
       arrival time and a reminder to keep the mobile phone used for
       SumUp verification codes to hand.

---

## 5. System Design and Integration Method

This section is the engineering plan: what each device does, how
the three devices work together, the facts that decide the design,
and the safe order in which to bring everything up. Read it before
Phase 0 and follow it during Phases 3 to 5.

### 5.1 Device roles

1. **POS Lite register (front counter, the hub).** Runs the SumUp
   Point of Sale app: the item catalogue, staff PIN logins, open
   orders, payment handoff, printer roles and end-of-day reports.
   Every other device hangs off this one.
2. **SumUp Cash Drawer 330A (under the counter).** A 24-volt
   solenoid drawer that opens only when a compatible receipt
   printer sends the kick signal over its Registered Jack 11
   (RJ11) lead. It has no network connection of its own.
3. **Solo and counter printer bundle (front counter, payments).**
   The Solo docks into the counter printer to charge and print.
   It takes the card payment and prints the receipt, and works
   standalone on its built-in 4G or Wi-Fi if the till network
   fails.
4. **SumUp Terminal (kitchen, the order device).** A standalone
   touchscreen with a built-in 58 mm printer. It shows the kitchen
   the live open-order list through order synchronisation, prints
   order tickets, and can take over as the till if the POS Lite
   fails (Section 5.6).

### 5.2 How the pieces connect

```text
                        sumup.me cloud (catalogue, staff, reports)
                                 |
                          cafe broadband router
                                 |
                 +---------------+----------------+
                 |                                |
         [POS Lite register]              [Solo + counter printer]
        front counter, the hub           payments + receipts, 4G
                 |
        +--------+-------------------------+
        |                                  |
  USB / Ethernet                 == order synchronisation ==>
        |                           (POS Plus plan, Wi-Fi)
  [Receipt printer, "Till"]              |
        |                         [SumUp Terminal]
      RJ11                         kitchen order device
        |                          own 58 mm printer
  [Cash Drawer 330A]
```

One part of that diagram is an open question on arrival: which
physical printer sits between the register and the cash drawer.
That is rule U1 below, and it is the one item that can stop the
job, so resolve it first.

### 5.3 Open questions and the rules that decide them

Resolve each rule on arrival, before configuration. Each rule
names the fact SumUp documents, the decision that follows from it,
and the test that proves it.

**Rule U1 — the cash drawer needs a drawer-capable printer.**
Fact: SumUp's list of printers compatible with cash drawers covers
the Epson TM-m30 (ii, ii-NT and iii), the Star mPOP and the Star
TSP100 and TSP143 models that include a DK port. The Solo counter
printer is not on that list, and the Terminal has no drawer port at
all. The drawer connects to the printer's DK socket with its RJ11
lead; Epson labels that socket RJ12, the same six-position
connector, so the lead fits. The drawer takes +24 volts on pin 4 and
needs a load of at least 24 ohms, which the SumUp 330A provides.
Decision: the client orders the Epson TM-m30III, UK model
C31CK50112A0 (USB, Ethernet, 80 mm, £226.80 including VAT from
pos-hardware.co.uk, next-working-day delivery), and it arrives after
this visit. Until then the drawer stays boxed and cash is handled
from a lockable tray (Section 5.8). No printer is bought by the
engineer without written agreement. If a printer is already on site,
check for the DK socket and plug the drawer into it on the day.
Test, once the printer arrives or if one is present: Settings →
Printing → "Open cash drawer"; the drawer must pop with its key in
the unlock position. Record the result and the date in the job
file, because a drawer that has never been tested is not a
finished item.

**Rule U2 — kitchen visibility needs the POS Plus plan.**
Fact: SumUp documents order synchronisation — open orders updating
in real time across the POS Lite and the Terminal — as an
exclusive feature of the paid POS Plus plan, and multi-printer
roles with category routing as POS Plus features. Decision:
confirm POS Plus is active on the client's account before Phase 4.
If it is not, the client must either activate it (a monthly fee,
which is the client's decision) or accept the paper fallback: a
ticket printed at the till and walked to the kitchen, with the
Terminal used only for orders taken on it directly. Test: park a
food order on the POS Lite and watch it appear on the Terminal
within seconds.
Observed on 18 November 2026, on the live account: a parked POS
order appeared on the Terminals, so sync works with the current
plan. The sync toggles are per device, so a Terminal with them
switched off shows nothing, and turning them on needs no orders in
progress. Showing an order and printing it are separate: one
Terminal showed the parked order but printed nothing, because its
"Print order tickets" setting was off. Decide which Terminal is the
kitchen one and leave ticket printing on only there, otherwise both
Terminals print the same order twice.

**Rule U3 — every payment path needs a known receipt printer.**
Fact: a sale completed on the POS Lite prints on the printer
assigned the "Till" role; a standalone sale completed on the Solo
prints on the Solo's counter printer. Decision: test both paths
and write the result on the cheat sheet, so staff know which
printer to check when a receipt is missing. Test: one sale through
each path, both receipts in hand.

**Rule U4 — the Terminal prints its own tickets.**
Client request, 19 November 2026: one Terminal is to be placed in
"kitchen mode", where it prints every parked order. SumUp does not
name a mode of that name; the client's request is met by the
settings below on the one Terminal, with the other Terminal left
with ticket printing off. Which Terminal is the kitchen one, and
what the second Terminal is for, is still to be confirmed.
Fact: the Terminal's built-in printer prints order tickets when
enabled under More → Settings → Printer settings → "Print order
tickets". SumUp's help says tickets print at checkout or when an
order is parked, so a parked order should produce one ticket. The
setting is per device: a Terminal can show every open order and
still print nothing. Decision: enable it for the food categories on
the kitchen Terminal only, matching the categories on the POS Lite.
If a synced order will not print from the Terminal, the Terminal
screen is the kitchen's source of truth and staff tap the order to
read it. Test: print one ticket for a synced test order, then park a
second order and confirm exactly one ticket appears, on one printer.

**Rule U5 — versions must match before synchronising.**
Fact: mismatched app versions across synced devices cause
inconsistent order statuses, warned for by SumUp with an update
prompt. Decision: update the POS Lite, the Solo and the Terminal
to the latest version and restart all three before enabling
synchronisation, and check for updates again on the morning of
go-live. Test: all three devices report the same app version.

**Rule U6 — Uber Eats can share one kitchen printer.**
Note (client, 18 November 2026): the existing Epson kitchen printer
in the back works, so no new kitchen printer is to be bought. Confirm
on site that it is on SumUp's supported list for kitchen tickets.
Fact: SumUp POS includes a built-in Uber Eats integration, set out
on SumUp's point-of-sale support site. It lets staff view, accept
and deny Uber Eats orders on the POS, prints tickets for accepted
orders according to the product settings defined in SumUp POS,
records the sales in reports and adjusts stock. Setup needs three
things: products matched by SKU (the SumUp SKU in the Uber item's
"External Data" field in Uber's Menu Maker), an e-mail to SumUp
point-of-sale support with the Uber Eats store URL, and "Show Web
Module" switched on under Setup → Registers → Advanced Options for
the register that takes the orders. The Uber Eats for Restaurants
tablet is still required, and menu or availability changes are not
synced — the Uber menu is built by hand.
Decision: yes, one kitchen printer can serve both streams, because
cafe orders and Uber Eats tickets are both printed from the product
settings in SumUp POS. Three cautions: two printers (the counter
receipt printer plus the kitchen printer) exceed the Free plan's
single-printer limit, so this needs POS Plus (rule U2); route Uber
Eats to the register that is connected to the kitchen printer; and
one printer interleaves both order streams and is a single point of
failure, so agree with the client that tickets are labelled and
that the fallback is a second printer or the Terminal screen.
Test: place a test Uber Eats order and confirm its ticket prints on
the same kitchen printer as a cafe order ticket.

**Rule U7 — the Wi-Fi is the weak point, not the Wi-Fi standard.**
Note: the manager reports unreliable Wi-Fi and asked on 18 November
2026 whether moving to Wi-Fi 6E (the 802.11ax extension that adds the
6 GHz band) would help. The question was parked, not answered, so no
router purchase is authorised by this job.
Fact: the Epson TM-m30III wireless variant lists 802.11a/b/g/n/ac,
which is 2.4 GHz and 5 GHz only, with no 6 GHz radio. SumUp does not
publish a 6 GHz claim for the Terminal, the Solo or the POS Lite that
could be found on 18 November 2026, so 6E support is unconfirmed.
Decision: do not change the router for this job. Measure first: run a
Wi-Fi analyser at the counter and in the kitchen to separate
interference, distance and channel congestion. Wire anything that
stays still, because the register, the printers and the Terminal can
all use Ethernet, and a cable removes the risk entirely. Test: with
the fixed kit on cable, confirm a card payment, a printed receipt and
a synced order while the Wi-Fi is switched off (Phase 5, step 12).
A 6 GHz router is a client decision taken after that test, not part
of the installation.

**Rule U8 — there is no practice mode on the till.**
Fact: SumUp's test environment (the sandbox) is a developer tool for
online payments; it does not run the POS app or the card reader, so
it cannot be used to rehearse a sale. Decision: rehearse with small
real amounts and clean up afterwards, using the method in Phase 5.
Test: the test item is deleted, the day's figures are back to zero,
and every refund receipt is filed before the shop opens.

**Rule U9 — print groups send each category to one printer.**
Fact: SumUp gives each printer a role (Till, Kitchen or Bar) in
Settings → Printers, and the ticket categories for each printer are
chosen on the device the printer is connected to. Roles and categories
are not synchronised between devices; SumUp says these configurations
are "not synced automatically". Decision: two print groups, set the
same way on every device. The SumUp app is not modified; the groups use
its own roles and category selection.
Gate: this rule applies only when the till shows "Select categories"
under a printer's settings. SumUp's help pages describe that option, but
on version 2.193.0 only the general "Print order tickets" setting was
seen (23 November 2026). Update every device to the same latest version
(rule U5), restart them, and check again. If the option is still
missing, use one ticket printer for all orders instead, with each
station reading its own items from that ticket.

1. **Kitchen group:** categories 01 to 11 (food). Printer: the network
   kitchen printer (Epson TM-T20III), role Kitchen. Tickets on, receipts
   off.
2. **Bar group:** categories 12 to 18 and 20 to 22 (drinks). Printer:
   the bar printer on USB, connected to the POS, roles Till and Bar.
   Tickets on, and it keeps the receipts and the cash drawer.
3. **Counter group:** no categories. The Solo's counter printer prints
   card receipts, with order tickets off.

19 Drink Extras holds no items, so it belongs to neither group. Each
category must be ticked on exactly one printer.

Warning: a printer added to a second device that syncs orders prints
those orders too, so food would print twice. Add each printer on one
device only, and never add the kitchen printer to the local app copy
while that copy is logged in to the live account.

Open: which device holds the kitchen printer; whether the TM-T20III is on
SumUp's supported list for kitchen tickets (rule U6); whether the bar
printer's model is on SumUp's drawer list (rule U1); and whether one
printer can hold both the Till and Bar roles.

Test: park a mixed order (one food item, one drink with oat milk). The
kitchen ticket shows only food, the bar ticket only drinks, and both
show the order code. The cash drawer must not open when a ticket prints,
but must still open on a cash sale.

### 5.4 Configuration order (safe sequence)

Do these in order; each step assumes the previous one passed.

1. **Account level (off-site, Section 8):** catalogue, categories,
   modifiers, VAT, receipt branding, staff profiles and roles, and
   confirmation of the POS Plus plan.
2. **Updates first:** install the latest app version on all three
   devices, then restart them (rule U5).
3. **Network:** POS Lite on the 5 GHz Wi-Fi with strong signal;
   note the network name and confirm guest Wi-Fi is separate.
4. **Printers:** Profile → Printer settings — connect, rename
   ("Till"), assign the role, print a test, and enable automatic
   receipt printing.
5. **Cash drawer:** if a drawer-capable printer is present, plug
   in the drawer lead, run the "Open cash drawer" test, enable
   "Open cash drawer automatically", and leave the key in the
   unlock position. If the printer has not arrived, leave the
   drawer boxed and brief the manager on the interim cash routine
   (Section 5.8, rule U1).
6. **Payments:** pair the Solo to the POS Lite as its card reader;
   confirm tipping is on and set the Solo's receipt print mode.
7. **Kitchen synchronisation:** on each Terminal — Profile →
   Orders → "Accept open orders" on → "Synchronize multiple
   devices" → "Sync this device" on; then repeat the same two
   toggles on the POS Lite. Both toggles can only be changed while
   no orders are in progress (rule U2).
8. **Kitchen tickets:** on the device that holds the kitchen printer
   (rule U9), Printer settings → the kitchen printer → "Print order
   tickets" on, then select the Kitchen group categories. Switch
   ticket printing off on every other device, so a parked order does
   not print twice.
9. **Staff:** sign in each staff profile on the POS Lite, confirm
   the PINs, and restrict refunds to the manager profile.
10. **Security:** administrator PIN, automatic updates on, no
    installs from unknown sources, remote diagnostics installed.

### 5.5 Staged bring-up with gates

Every stage has a gate. Do not start the next stage until the gate
passes, and do not let the shop open until Stage 6 passes.

1. **Stage 0 — bench checks before mounting:** visual inspection,
   batteries charged, paper loaded, drawer key present, firmware
   current. Gate: all three devices boot to their home screens.
2. **Stage 1 — power and network:** every device joins the Wi-Fi
   and the signal is measured at the counter. Gate: strong signal
   and a successful sign-in on each device.
3. **Stage 2 — hub configuration:** catalogue sync, printers and
   drawer (steps 2 to 5 of Section 5.4). Gate: a test receipt
   prints and the drawer pops on command.
4. **Stage 3 — payments:** Solo pairing, test amounts, refunds
   (Phase 5, steps 1 to 9). Gate: every payment path passes.
5. **Stage 4 — kitchen synchronisation:** enable sync and push a
   test order (Phase 5, steps 10 and 11). Gate: the order appears
   on the Terminal and the ticket prints.
6. **Stage 5 — resilience drills:** failover and offline tests
   (Phase 5, step 12), then restore normal service. Gate: payments
   still work with the Wi-Fi off, and every banner clears when it
   returns.
7. **Stage 6 — sign-off:** Z-report, queue-busting drill and the
   training session. Gate: the manager signs the competency sheet
   (Section 9).

### 5.6 Failure modes and what to do

1. **POS Lite frozen or rebooting.** Hold the power button for
   ten seconds, wait five, restart; no sales are lost. Meanwhile
   the kitchen Terminal can take over as the till — it carries the
   catalogue, payments and its own printer.
2. **Cafe Wi-Fi down.** The Solo and the Terminal fall back to
   their built-in 4G data, so card payments continue and the
   Terminal keeps showing orders already synced. Ring the
   broadband supplier (numbers in Section 11).
3. **Order synchronisation down.** A banner reads "Your changes
   aren't online. Last synced at …". The kitchen works from the
   orders already on screen and the front counter calls out
   anything new until the "Back online" banner appears. Do not
   take payment on a device that reports it is out of sync until
   the banner clears.
4. **Drawer will not open.** Check the RJ11 lead clicks into the
   "DK" port, the key is in the unlock position, and the printer
   shows as connected with its role assigned under Settings →
   Devices; then run "Open cash drawer" again.
5. **Receipt not printing.** Check the paper size and orientation,
   that the printer shows as online in Printer settings, and that
   the Till role is assigned.
6. **Solo battery low.** Dock it in the counter printer — the
   printer charges it and doubles as a power bank.
7. **Terminal battery low.** Keep it on USB-C mains power in the
   kitchen; away from the charger it runs for a full trading day.
8. **Version mismatch warning.** Stop, update every device, then
   re-check synchronisation before the next sale (rule U5).
9. **Order shows on one Terminal but not another.** The toggles
   are per device. Turn on "Accept open orders", "Synchronize
   multiple devices" and "Sync this device" on that Terminal, with
   no orders in progress, then park another test order (rule U2).
10. **Order shows but no ticket prints.** That device's "Print
    order tickets" is off, or its category list is wrong. Enable
    it on the kitchen Terminal only, so one order makes one ticket
    (rule U4).

### 5.7 Data, security and records

1. Never store client passwords or verification codes in this
   repository; the client types their own two-factor authentication
   (2FA) code. The SumUp login for this job is held in the private
   client repository (`wazzuck/itoldyouso_client`), beside the client
   portal, and never here.
2. Keep client personal data out of this repository under the
   United Kingdom General Data Protection Regulation (UK GDPR);
   menu items and prices are fine, nothing else.
3. Keep a job record: device serial numbers, app versions, the
   printer that triggers the drawer, the receipt path for each
   payment type, the date POS Plus was confirmed, and which
   catalogue version is live (the checksums in Section 8.4).
4. Refunds and discounts are restricted to the manager profile;
   every other profile can sell only.
5. Take the catalogue backup (Section 8, item 13) after the final
   configuration change.

### 5.8 Interim cash handling (no drawer on site yet)

The till records cash payments whether or not a drawer is connected,
so trading can start before the printer arrives. What changes is how
the notes and coins are kept. Brief the manager on these five points
and leave a written copy at the counter.

1. Keep the cash in a lockable tray or box under the counter, not in
   an open till insert, and lock it whenever nobody is at the
   counter.
2. Set a fixed float at the start of each shift, for example £100 in
   known denominations, and count it back at the end; write both
   figures on the close-out sheet.
3. Take cash at the counter only, hand the change before the note
   goes into the box, and never leave a note on the counter.
4. Expect the drawer not to open, because nothing is connected to
   it; staff open the box by hand, and no "Open cash drawer" test
   applies until the printer is fitted.
5. When the printer arrives, move the float into the 330A, run the
   kick test, switch on "Open cash drawer automatically", and
   withdraw this interim routine.

Record the interim arrangement in the close-out notes, so the client
knows the routine changes and the drawer has not been signed off.

---

## 6. On-Site Step-by-Step To-Do List

Work through the phases in order. Each phase ends with a short
verification — do not start the next phase until it passes.

### Phase 0 — Arrival and site induction (about 15 minutes)

1. [ ] Arrive, park and unload out of the way of pedestrians.
2. [ ] Introduce yourself to Migena or Egzon and confirm who the
       manager is for the training session later.
3. [ ] Ask for a site tour and locate, photograph and note:
       the consumer unit (fuse board), every nearby power socket, the
       broadband router, the counter, the kitchen Terminal position,
       the espresso machine, the sink, fire exits and the first aid
       kit.
4. [ ] Agree the cable routes with the owner before cutting or
       fixing anything — the owner knows where hidden services are.
5. [ ] Check the floor is dry and the walkways are clear; note any
       wet areas near the coffee station or sink.
6. [ ] Photograph the counter as found, for your records.
7. [ ] Re-check Section 1.2 items physically: cash drawer box,
       printer models, paper rolls, written menu, staff names.

**Health and safety gate:** if the floor is wet, a walkway is
blocked, or a socket looks damaged, resolve it before any equipment
is unpacked (see Section 7).

### Phase 1 — Survey and cable route planning (about 20 minutes)

1. [ ] Walk each proposed route with the multi-detector: check the
       skirting run from the socket to the counter, then from the
       counter towards the kitchen.
2. [ ] Mark, on paper, the exact route: where trunking starts and
       stops, where clips go, and where the run crosses a doorway.
   - A cable must never run across a doorway; route around it, above
     the frame, or through a proper wall penetration.
   - Keep the run low on the skirting board and behind furniture
     wherever possible, so nobody can catch a foot on it.
3. [ ] Measure each run and add 2 metres of slack for service loops.
4. [ ] Decide the power plan: which existing socket feeds the
       register and its receipt printer, which feeds the Solo
       counter printer at the till, and which feeds the kitchen
       Terminal's USB-C charger. Do not create a new socket on this
       job — any new circuit work is for a qualified electrician.
5. [ ] Decide the network plan: test the existing Wi-Fi first; only
       run an Ethernet cable if the 5 GHz signal at the counter is
       weak or the register's receipt printer connects by cable.
       The kitchen Terminal needs mains power, not a network cable.
6. [ ] Check the position of the till against the 1-metre rule: it
       must sit at least one metre from the steam wand, the sink and
       any syrup dispenser.
7. [ ] Note anything missing for the run and, if required, walk to
       one of the shops in Section 3 rather than improvising.

### Phase 2 — First fix: running the cables (about 60–90 minutes)

Do the ugly work first, while the counter is still clear.

1. [ ] Work only from existing sockets: never open the consumer
       unit and never work on a live circuit.
2. [ ] Degrease the skirting along the route with an isopropyl wipe
       so adhesive clips and trunking will actually stick.
3. [ ] Fix the trunking or clips to the skirting:
   - Start at the socket and work towards the counter.
   - Nail-in clips only where the detector says the timber is clear;
     adhesive clips elsewhere, pressed on for 30 seconds each.
   - Fit internal and external corners properly rather than
     bending trunking; keep the line straight with the spirit level.
   - Leave a neat 5 mm gap at door frames, and do not fix into
     skirting where a pipe or cable has been detected.
4. [ ] Lay the mains lead into the trunking with the plug-top end
       still free; do not trap the cable under tension or put a
       sharp bend behind it.
5. [ ] Run the Ethernet cable (if the survey required one):
   - Keep it at least 300 mm from parallel mains runs; where they
     must cross, cross at 90 degrees.
   - Keep the bend radius at least four times the cable diameter.
   - Never staple, kink or crush data cable; use hook-and-loop ties.
   - Leave a coiled service loop of about 0.5 m at each end.
6. [ ] Crimp RJ45 ends only if making the cable to length; test every
       crimp with the continuity tester before concealing it, and
       label both ends (for example "TILL-01" and "KITCHEN-PRN").
7. [ ] Take the kitchen run into the kitchen by the least visible
       route; keep it away from the hob, the grill and direct steam,
       and fix it to skirting or a wall, never to a worktop edge
       where it will be knocked or soaked.
8. [ ] Cross an unavoidable aisle only with the low-profile floor
       cover, taped down at both edges; flag it to the owner as a
       temporary measure to be removed at close-out.
9. [ ] Dress the counter loom: bundle power and data separately,
       fix with square adhesive mounts and hook-and-loop ties, and
       keep everything off the customer side of the counter.
10. [ ] Leave the counter clear, the walkway clear and the tools
        stacked to one side before phase 3.

**Verify:** every cable is secured to skirting or structure, nothing
crosses a walkway untaped, no data cable is under tension, and all
ends are labelled.

### Phase 3 — Second fix: mounting the hardware (about 45 minutes)

1. [ ] Position the POS Lite register: angled for the operator, out
       of direct glare, at least one metre from steam and the sink,
       stable on its stand.
2. [ ] Position the register's receipt printer beside it, with the
       paper lid opening freely and the tear-off blade facing the
       operator; if it is a network printer, run its Ethernet lead
       with the same care as Phase 2, step 5.
3. [ ] Before connecting the cash drawer, confirm the printer's
       drawer port is marked "DK" or "Drawer" and is 24 volts —
       a 12-volt trigger into a 24-volt solenoid (or the reverse)
       damages the drawer. Plug in the supplied RJ11 lead and leave
       the drawer key in the unlock position (rule U1).
4. [ ] Mount the Solo counter printer at the till point, on mains
       power, with the Solo docked to charge and the tear-off blade
       facing the operator.
5. [ ] Mount the kitchen Terminal on a shelf or bracket at the
       chef's eye level, away from steam and splashes, plugged into
       its USB-C mains charger, with the ticket slot clear.
6. [ ] Load paper in every printer: the correct size for each
       device (57 mm, 58 mm or 80 mm), shiny side towards the print
       head, feeding from the bottom, two inches past the serrated
       blade before the lid is snapped shut.
7. [ ] Power up in order: printers first, then the POS Lite
       register. The cash drawer needs no power of its own — it
       only triggers from the printer.
8. [ ] Tidy the final cabling: nothing visible from the customer
       side, no cable resting on a hot surface, no cable in a drip
       path, and the Terminal's charger secured to the shelf so it
       cannot be pulled down.

**Verify:** every device powers on, the register boots to its home
screen, the drawer is seated and unlocked, and no cable is visible
in a walkway.

### Phase 4 — System configuration on the register (about 60 minutes)

1. [ ] Set the date, time and time zone on the POS Lite; set the
       screen brightness and the confirmation chime volume so the
       chime is audible over the espresso machine.
2. [ ] Update the app on every device — POS Lite, Solo and
       Terminal — to the same version, then restart all three
       (version mismatch breaks order synchronisation, rule U5).
3. [ ] Connect the POS Lite to the cafe's 5 GHz Wi-Fi network and
       confirm strong signal at the counter; fall back to a wired
       lead or a 4G hotspot if the signal is weak.
4. [ ] Separate till traffic from guest devices: register on the
       main network, guests on a separate guest network.
5. [ ] Sign in to the SumUp account on each device with the
       client's credentials; the verification code arrives on the
       client's mobile phone.
6. [ ] Confirm the catalogue prepared off-site (Section 8) has
       synchronised to every device; spot-check five items and
       their prices against the written menu.
7. [ ] Verify the Value Added Tax (VAT) treatment of every category:
       standard 20% for hot food and drink, and zero-rating only
       where cold takeaway food genuinely qualifies.
8. [ ] Check the receipt branding on a printed test: "EGGI'S",
       345 Green Lanes address, telephone 020 8882 88 55, VAT
       number, logo and footer message, including the pound sign.
9. [ ] Create or confirm the staff profiles with individual PIN
       codes, roles and sales attribution. Six names were received
       on 18 November 2026 — Egi, Zina, Laura, Yian, Luan and
       Yusuf — all for the "Green's Ambassador" role; SumUp needs
       one e-mail address per person, so this may reduce to one
       shared login. The manager profile holds refund permission.
       Each profile needs its own e-mail address, so if the client
       declines to supply them, record the single shared login that
       was set up instead and tell the client that sales will not
       be attributed per operator.
10. [ ] Configure the gratuity prompt (suggested percentages and
        whether it can be skipped) and the eat-in versus takeaway
        tagging on the relevant items.
11. [ ] Set the category display order and item colours so the most
        sold items sit in the first two tabs during a rush.
12. [ ] Printers: Profile → Printer settings — rename each printer
        ("Till"), assign its role, and print a test so the right
        device prints (Section 5.4, step 4).
13. [ ] Cash drawer: if a drawer-capable printer is on site, run
        Settings → Printing → "Open cash drawer", enable "Open cash
        drawer automatically" for cash sales, and leave the key in
        the unlock position (rule U1). If the printer has not
        arrived, leave the drawer boxed, brief the manager on
        Section 5.8, and record that the drawer is untested.
14. [ ] Pair the Solo to the POS Lite as its card reader, charge it
        fully, and confirm a test payment handoff reaches it.
15. [ ] Kitchen Terminal: Profile → Orders → enable "Accept open
        orders" → "Synchronize multiple devices" → "Sync this
        device" (only when no orders are in progress); repeat both
        toggles on the POS Lite and on the other Terminal; then, on
        the device that holds the kitchen printer only, Printer
        settings → the kitchen printer → "Print order tickets" on for
        the Kitchen group, with it off on every other device (rules
        U2, U4 and U9).
16. [ ] Test resilience: note the Wi-Fi outage behaviour and the
        sync banners ("Your changes aren't online", "Back online")
        for the manager's briefing (Section 5.6).
17. [ ] Secure the devices: administrator PIN, no installs from
        unknown sources, automatic updates on, and the remote
        diagnostics tool installed for future support.

**Verify:** catalogue, printers, drawer, both payment devices and
the kitchen synchronisation all pass their individual tests before
a single real payment is taken.

### Phase 5 — Test transactions and end-to-end drills (about 45 minutes)

Use small real amounts, then refund them, so every path is proven
with genuine money movement. There is no practice mode on the till
(rule U8), so follow this method:

1. Create two test items in the Library, "TEST 1p" at £0.01 and
   "TEST £1" at £1.00, both shown at checkout, and give them the
   standard 20% VAT rate.
2. Use your own card or a staff card for the card tests, take the
   payment for real, then refund it as the manager profile and file
   the refund receipt.
3. Note that card fees apply to each test, so keep the number of
   card tests small and do the rest in cash.
4. At the end, delete both test items, check the day's figures show
   only refunded test sales, and write the result in the job file.

**The fourteen drills:**

1. [ ] Contactless card tap on the Solo reader.
2. [ ] Phone payment (Apple Pay or Google Pay) on the Solo.
3. [ ] Chip and PIN transaction with a real bank card.
4. [ ] Cash payment with a £20 note: confirm the change calculation
       to the penny. If a drawer-capable printer is fitted, confirm
       the drawer pops; if not, confirm the sale still records as
       cash and note that the drawer is untested (Section 5.8).
5. [ ] Receipt paths: complete one sale through the POS Lite and
       one standalone sale on the Solo, confirm each receipt comes
       out of the expected printer, and record which is which on
       the cheat sheet (rule U3).
6. [ ] Split bill across two cards, and one split across card and
       cash.
7. [ ] Refund one test transaction end-to-end as the manager
       profile and confirm the refund receipt prints.
8. [ ] Void an item mid-sale and re-ring it correctly.
9. [ ] Ring a sale under each staff PIN and confirm each appears
       separately in the day's figures. If the staff share one
       login, record that attribution was not available and that
       the figures cannot be split by operator.
10. [ ] Kitchen synchronisation: park a food order on the POS Lite
        and confirm it appears on every synced Terminal within
        seconds, and that exactly one ticket prints, on the kitchen
        printer only (rules U2, U4). Deferred payment works through
        this same park step: the order sits open, unpaid, until the
        customer is ready, then reopens and takes payment. Test it
        with a £1 test item and confirm the order leaves the open
        list once paid. Paying an order that was parked on the POS
        from a Terminal has not been verified, so note the result.
11. [ ] Kitchen live-update drill: add an item to the open order
        and confirm the Terminal updates without a manual refresh.
12. [ ] Failover drill: ask the owner first, disable the cafe Wi-Fi
        for one minute, confirm the Solo still takes a card payment
        over its built-in 4G, note what the POS Lite and Terminal
        display while offline, then restore the Wi-Fi immediately
        and confirm every banner clears (Section 5.6).
13. [ ] Run the end-of-day close (Z-report): print the daily summary
        and confirm card totals, cash totals and the VAT breakdown
        reconcile with the test sales.
14. [ ] Do a queue-busting drill: ring five orders as fast as the
        manager would in a real rush and time it.

**Verify:** all fourteen tests pass, with printed evidence for the
receipt, the kitchen ticket and the Z-report, a photograph of a test
order shown on the kitchen Terminal, and both test items deleted
from the catalogue afterwards.

### Phase 6 — Manager handover training (about 90 minutes)

Deliver the syllabus from the contract, following the full
run-sheet in Section 9, in one unhurried session:

1. [ ] Morning opening routine: power up, network check, paper
       check, open the cash float.
2. [ ] Ringing up food and drinks: categories, the drink modifiers
       (milk choice, extra shot, decaf, syrups), the food modifiers
       (bread, egg style, pasta type and the add-ons), and table
       number versus takeaway.
3. [ ] Card payments and gratuity: hand off to the customer, prompt
       for the tip, wait for the green tick, handle a decline calmly.
4. [ ] Cash handling: exact change and securing the drawer.
5. [ ] Split bills and custom orders.
6. [ ] Evening close-out: cashing up, reconciling card totals
       against merchant payouts, preparing for the next morning.
7. [ ] Receipt paper replacement on every printer.
8. [ ] The three quick fixes from the handbook: frozen screen, card
       reader connection error, drawer not opening (check the RJ11
       click at the "DK" port).
9. [ ] Leave the printed cheat sheet at the counter and confirm the
       manager knows where the handbook lives on the portal.
10. [ ] Confirm the manager is confident to train the other three
        staff, and note any gaps for a follow-up call.
11. [ ] Hand over the rename task: the registered official business
        name is still "Greens Kitchen", and only the client can
        change it, at HMRC, the council, the insurer and the bank
        (Section 8.5, "The client must change the official name
        herself"). Until she does, SumUp will keep showing the old
        name and is likely to refuse a rename request. Agree who
        sends the support request and by when.

### Phase 7 — Close-out (about 30 minutes)

1. [ ] Walk every cable route once more and secure anything loose.
2. [ ] Remove all temporary runs, floor covers and tape residue.
3. [ ] Confirm the walkway and fire exits are completely clear.
4. [ ] Bag and remove all packaging; take away any faulty or
       replaced electrical items as waste electrical equipment.
5. [ ] Wipe the counter, the screen (microfibre cloth only) and the
       card reader; leave the counter as clean as you found it.
6. [ ] Photograph the finished installation from both sides.
7. [ ] Hand over: cheat sheet, portal access, support number
       020 4520 9114, and the summary of anything left open.
8. [ ] Confirm the final bill with the client: the £450 package,
       plus any agreed overtime at £50 per hour in 30-minute
       increments of £25, agreed verbally before it is incurred.
9. [ ] Note any follow-up actions and tell the client how the
       post-installation documentation will be published.
10. [ ] Leave the site tidy, lock up with the owner and depart.

---

## 7. Health and Safety Rules for This Job

These rules apply throughout every phase above. They are written for
a live food premises with customers possibly present.

### 7.1 Before any tool comes out

1. Carry out a verbal risk assessment with the owner on arrival and
   note the hazards: wet floors, hot surfaces, steam, customers
   walking through, drilling, and working at height.
2. Keep the work zone visibly separate from customer areas; if the
   cafe is trading, work behind the counter only and never leave
   tools unattended in public reach.
3. Check every extension lead for damage before use; only use leads
   that pass Portable Appliance Testing (PAT), and never daisy-chain
   one extension into another.
4. Do not overload a socket: the till, its receipt printer and the
   Solo counter printer on one 13-amp ring is acceptable, but never
   share a socket with the espresso machine or the kettle.

### 7.2 Drilling, nailing and hidden services

1. Run the multi-detector over every point before drilling or
   hammering; assume a cable or pipe is present until proven
   otherwise.
2. Never chase into walls, drill into the consumer unit zone, or
   fix anything to a wall without the owner's agreement.
3. If a suspected live cable is uncovered, stop, make the area safe,
   and tell the owner immediately — do not probe it.

### 7.3 Working at height and manual handling

1. Use only the step ladder, with rubber feet on a dry floor, and
   keep three points of contact; never stand on a chair, a crate or
   the counter.
2. Ask someone to foot the ladder if working above head height near
   customers.
3. Unpack in stages and lift boxes with the knees; keep empty
   packaging out of walkways as you go rather than at the end.

### 7.4 Cables and trip hazards

1. No cable may cross a walkway, doorway or fire exit unless it is
   inside trunking, taped down with a floor cover, and agreed with
   the owner.
2. Secure cables to skirting within 300 mm of a change of direction
   so a foot cannot catch a loose loop.
3. Keep cable runs out of splash zones and away from hot surfaces;
   a cable resting on a grill or hob is a fire risk.
4. Leave a service loop at each device so a snagged cable pulls the
   loop, not the socket.

### 7.5 Liquids, steam and food premises hygiene

1. Keep the register at least one metre from the steam wand, the
   sink and the syrup pumps, as the handbook requires.
2. Never spray liquid onto the screen or the card reader; wipe with
   a barely damp microfibre cloth only.
3. Wash or sanitise hands after floor-level cable work and before
   touching anything on the food service counter.
4. Keep cables and tools off food preparation surfaces at all times,
   or cover them with a clean disposable sheet.

### 7.6 Electrical safety during setup

1. Only the register, printers and accessories are plugged in; no
   socket, lead or plug is opened or modified.
2. Confirm the cash drawer voltage (24 volts) before connecting the
   RJ11 lead, and never force a connector — Registered Jack plugs
   only enter one way round.
3. If anything smells hot, smokes or trips the circuit, unplug at
   the wall, stop, and inform the owner.

### 7.7 Lone working and emergencies

1. Tell the owner when you arrive and when you leave; keep a phone
   charged and on your person throughout.
2. Note the fire exits, the assembly point, the first aid kit and
   who the appointed first aider is during the Phase 0 induction.
3. Report any accident, near miss or damaged equipment to the owner
   before leaving site, and record it in the job notes.

---

## 8. What an AI Can Automate Through the Web Interface

Everything in this section is computer work that can be done from the
SumUp web dashboard (sumup.me) in a browser, ideally the day before
the visit. Doing it off-site means the on-site window is spent on
cables, testing and training rather than on typing.

An AI agent driving a web browser — for example an agent using the
Chrome DevTools tooling inside OpenCode — can complete the following
tasks when handed a logged-in session by the account owner.

### 8.1 Fully automatable through the web interface

1. **Build the menu CSV.** Route: Items → Import your items.
   The AI generates a comma-separated file from the written menu
   and uploads it in one action.
2. **AI-assisted item import.** Route: Items → Import items with
   AI. Trigger the built-in import and review the result.
3. **Import from a menu photo.** Route: Items → import by image.
   Upload a photo of the printed menu and check the parse.
4. **Create categories.** Route: Items → Library → Categories.
   Create numbered categories so the tabs appear in service order
   on the till. Done on 18 November 2026: 22 categories, from
   "01 Light & Sweet" to "22 Beers" (Section 8.4).
5. **Create modifier sets.** Route: Items → Library → Modifiers.
   Oat, almond, soya, extra shot, decaf and syrups, with prices.
   Done on 18 November 2026: Milk, Coffee Extras and Syrups, still
   to be attached to the drinks they belong to (Section 8.4).
6. **Create option sets.** Route: Items → Library → Option sets.
   Sizes and any other drink or food variants.
7. **Item colours and order.** Route: item editor and checkout
   layout. Assign colours per category for rush-hour visibility.
8. **VAT rates per item.** Route: Pricing and Tax section. Apply
   20% standard, or zero-rate where it genuinely applies.
9. **Receipt branding.** Route: Settings → Brand and image.
   Address, VAT number, logo and footer message.
10. **Staff profiles and PINs.** Route: team / employee
    management. Create one profile per person, set roles and assign
    the PIN codes chosen by the owner. Six names are known; each
    SumUp profile needs its own e-mail address (Section A).
11. **Inventory tracking toggle.** Route: item editor. Switch on
    stock tracking only if the client wants it.
12. **Reports and exports.** Route: Reports section. Set up the
    daily sales report and export a first CSV.
13. **Catalogue backup.** Route: Items → Export. Save the
    finished catalogue as a CSV for the job file.
14. **Portal intake form.** Route: `migena/index.html`
    questionnaire. Fill and auto-save the client's responses.
15. **Terms record.** Route: portal terms acceptance module.
    Record the acceptance text for the job file.

### 8.2 What must still be done by hand on site

1. Every physical task: cable runs, trunking, clipping, drilling,
   mounting, paper loading and power-up.
2. Pairing the Solo to the POS Lite, and enabling order
   synchronisation on the kitchen Terminal, which happen on the
   devices themselves.
3. The two-factor authentication (2FA) code, which arrives on the
   account owner's mobile phone — never ask for a stored password.
4. All real-money test transactions, refunds and the Z-report.
5. The cash drawer solenoid test and the 24-volt verification,
   when the drawer-capable printer is on site; otherwise the
   interim cash routine in Section 5.8.
6. The signal survey and any Wi-Fi repositioning.
7. The manager training session and the final handover.

### 8.3 Rules for the AI session

1. Use a private browser profile and log in only with credentials
   the owner supplies for the session; store nothing reusable.
2. Keep client data out of the public repository: the menu is fine,
   but no passwords, no verification codes and no personal data.
3. After any bulk import, spot-check five items and their prices on
   the register itself before the shop opens.
4. Keep a short log of every change the AI made (what, when and
   which screen) so it can be reviewed with the client.

### 8.4 Catalogue record (as built on 18 November 2026)

The menu was replaced, not merged. SumUp's importer only adds new
items and updates changed ones, so the old catalogue was exported as
a backup first, then every old item and category was deleted by
hand, then the new menu was imported from SumUp's own item template.

| Item | Value |
|---|---|
| Menu source | seven photos, kept as `menu_new_2026-11-18.pdf` |
| Live items | 189 |
| Live categories | 22 (21 with items, one empty) |
| Old menu backup | `items_backup_2026-11-18.csv` |
| Old menu size | 159 items in 19 categories |
| Live catalogue export | `items_live_export_2026-11-18.csv` |
| VAT applied | 20.00% on every item |
| Staff role | "Green's Ambassador" |

Checksums, so a future session can prove the files are unchanged:

```text
items_backup_2026-11-18.csv
20a108d6a711842f6017950f3711f861931107a9d5ceebd3ff0fef80225ce47d

items_live_export_2026-11-18.csv
efdcbb66b87978ea8c9ddcf98ac40b7595fdd06a08ca56507cffece7d980c5f9
```

The categories, in till order, with their item counts:

| Category | Items | Category | Items |
|---|---|---|---|
| 01 Light & Sweet | 6 | 12 Coffees | 17 |
| 02 Timeless Eggs | 8 | 13 Iced Coffees | 9 |
| 03 Brunch & Beyond | 7 | 14 Teas | 10 |
| 04 Fresh From The Garden | 3 | 15 Smoothies | 4 |
| 05 Kids' Corner | 3 | 16 Milkshakes | 7 |
| 06 Midday Comforts | 10 | 17 Juices | 6 |
| 07 Sandwich Fillings | 10 | 18 Soft Drinks | 10 |
| 08 Afternoon Hearth | 8 | 19 Drink Extras | 0 |
| 09 Classics | 4 | 20 Wine | 22 |
| 10 Extras & Sides | 25 | 21 Spirits & Mixers | 12 |
| 11 Something Sweet | 2 | 22 Beers | 6 |

Twenty-one modifier sets exist; twenty of them are in use and
attached to 68 items:

1. **Drinks:** Milk (oat, almond, soy, coconut), Coffee Extras (extra
   shot, decaf), Syrups (vanilla, hazelnut, caramel), Hot Chocolate
   Extras, Porridge Milk, Juice Extras, Milkshake Extras, Ice Cream
   Choice, Spirit Mixer.
2. **Food:** Bread Choice, Egg Style, Eggs Benedict Choice, Eggs on
   Toast Side, Omelette Fillings, Pancake Add-ons, Pasta Type, Pasta
   Side, Shakshuka Add-ons, Jacket Potato Filling, Garden Burger
   Extras.
3. **Example set:** "(Example) Toppings" is SumUp's demo set and
   should be deleted before go-live.

Known defects to fix before opening:

1. **Empty category:** "19 Drink Extras" holds no items, because the
   extras are modifiers. Delete it, or move the extras back in if
   the client prefers priced add-on items.
2. **Wine and spirits naming:** each serve was imported as its own
   item, so the till shows three tiles all called "Chardonnay" or
   "Absolut Vodka", one per measure. Staff cannot tell them apart at
   a glance. Either rename each to carry the measure ("Chardonnay
   175 ml") or merge the measures into one item with three
   variations.
3. **Price display:** those 34 serve items hold their price on the
   variation, not the base item, so check the tile and the receipt
   show the right amount on the device itself.
4. **Spelling:** the Milk set offers "Soy"; British English is
   "Soya", which also matches the wording in Section 9. Rename it
   on the till while the menu is still being checked.
5. **Spot-check:** compare five items and their prices against the
   printed menu on the till screen before the shop opens (Section
   8.3, rule 3).

---

### 8.5 Account naming record (19 November 2026)

SumUp keeps three different names for one merchant, and only one of
them can be edited in the dashboard.

| Name | Where it is seen | Editable? |
|---|---|---|
| Registered name, "Greens Kitchen" | Header, receipts, statements | No |
| Trade name (blank) | Receipts, public listings | No |
| Business profile name | SumUp listings, QR Order & Pay | Yes |

The first two rows can only be changed by SumUp Support; the third is
the only one the dashboard lets anyone edit.

The lock is stated on the page itself. `Settings → Business
information` (`/en-gb/business-details`) shows the registered name,
an empty trade name, "Sole trader", "Café / Restaurant", the address
345 Green Lanes, London N13 4JG, and the sentence: "To update your
registered name, trade name, legal type or category, please contact
Support." The Android app reads the same record, so it cannot make
the change either.

**What was changed**, by the engineer, signed in as the account
holder, in `Settings → Brand & image → Business profile →
Information` (`/en-gb/settings/business-profile/information`). The
whole form was blank before this, including the statement
descriptor:

1. **Business name** set to `EGGI'S`, from blank. This is the name
   customers see in SumUp's own listings and on the QR Order & Pay
   page; it is not the name in the dashboard header.
2. **Phone number** set to `020 8882 88 55`, which SumUp stored as
   `+442088828855`.
3. **Statement descriptor** set to `EGGIS`, from blank. A blank
   descriptor falls back to `SumUp *` on the customer's bank
   statement, so any value is an improvement; the apostrophe was
   dropped because statement text normally strips punctuation. The
   client should confirm the wording the first time she sees a
   statement, and SumUp may review the change.

The save reported "Business profile updated". The old dashboard header
read "Greens Kitchen MW82CKEA", because that came from the registered
name. On 27 November 2026 the account was migrated to the new legal
entity `EGI'S BRUNCH LIMITED` (`M8ZXCMPQ`), with all 189 items (+ 34
variants = 223 CSV rows), 22 categories, 20 modifier sets, 3 discounts
(`10%`, `20%`, `50%`), Indoors/Outdoors floor plan (tables 1–18), and
6 Active Cashier logins (`egi`, `zina`, `laura`, `yian`, `luan`,
`yusuf` `@itoldyouso.tech`) live, and Wi-Fi contention resolved via a
USB-C Ethernet + Power Delivery (PD) dongle.

**Still empty:** e-mail, website and receipt footer in the same
form, and the logo under `Brand & image → Branding`. The Address tab
is also empty; filling it enrols the shop in SumUp's discovery
promotion, which charges 0% on SumUp card payments and gives
customers 5% cashback, so that is the client's decision rather than
a configuration task.

#### The client must change the official name herself

SumUp is only echoing a name that is registered somewhere else. The
registered business name has to change at the source first, and only
the client can do that: it is outside this job, outside the till, and
outside anything the engineer can sign on her behalf. Say so plainly
at handover and leave it with her, or it will be forgotten the moment
the shop gets busy.

Places that carry the old name, and that she needs to work through:

1. **HMRC**, through the accountant or the Self Assessment record, so
   tax correspondence matches the signs above the door.
2. **The council's food business registration**, which names the
   operator of the premises.
3. **The insurer**, because a policy written in an old trading name is
   exactly the sort of thing an insurer disputes after a claim.
4. **The business bank account** that receives the SumUp payouts, and
   any separate card machine contract.
5. **Every listing a customer can see:** Google Business Profile,
   Uber Eats, the Instagram account `@eggis.london`, the website and
   this portal.

Two points to make when handing this over:

1. **Pick one spelling and keep it.** An apostrophe is allowed in a
   business name, but signs, bank statements and some forms drop it,
   so the client should decide now whether the official form is
   `EGGI'S` or `EGGIS`, and use the same one on every document. The
   till currently uses `EGGIS` for the statement descriptor and
   `EGGI'S` for the business name, which is the usual split: bank
   statement text cannot carry punctuation reliably, while signs and
   receipts can.
2. **Nothing will move in SumUp until she does.** A support agent is
   likely to refuse a registered-name change while the official
   record still says "Greens Kitchen". Ask her to send a photograph
   of the new registration, or the accountant's written confirmation,
   with the support request; that is the evidence SumUp will ask for.

#### Draft support request

Send this from the client's own e-mail address, or paste it into the
dashboard support chat. It has to come from the account holder,
because SumUp will verify her identity before changing a name.

> Subject: Change trading name on merchant MW82CKEA
>
> Hello,
>
> Merchant code: MW82CKEA
> Registered name: Greens Kitchen
> Address: 345 Green Lanes, London N13 4JG
>
> The cafe has been renamed and now trades as EGGI'S. The new name
> is on the signage, the menu and the receipts, but the dashboard
> still shows "Greens Kitchen" and the trade name field is empty.
>
> Please set the trade name to EGGI'S on the same legal entity, sole
> trader, at the same address. Please also confirm:
>
> 1. whether the registered name has to change as well, and if so
>    what evidence you need;
> 2. which name will appear on card receipts and on the customer's
>    bank statement once the trade name is set.
>
> Nothing else about the account is changing: same owner, same bank
> account, same address.
>
> Thank you,
> Migena Lika

---

## 9. Staff Training Plan

The contract includes one unhurried handover session with the
manager, who then trains the rest of the team. This section turns
that commitment into a plan: what each role must be able to do,
how each skill is taught, the exact run-sheet for the manager
session, and how competence is checked and recorded.

### 9.1 Who learns what

**Roster received 18 November 2026:** Egi, Zina, Laura, Yian, Luan
and Yusuf — six people, all to carry the "Green's Ambassador" role.
The manager is Migena Lika (named 18 November 2026). One e-mail
address is required per SumUp profile, which the business may not
want to provide; see the open question in Section A.

**The manager** — everything in the counter list below, plus:

- refunds, discounts and price checks (manager PIN only);
- the end-of-day close (Z-report) and cashing up;
- paper replacement on every device;
- recognising and handling every failure in Section 5.6;
- training new staff by following this plan.

**Counter staff:**

- log in and out with their own personal PIN;
- ring up food and drinks with modifiers;
- take card, wallet and cash payments and give exact change;
- split a bill and park an order;
- confirm the kitchen has the order by checking the Terminal;
- handle a declined card calmly and without blame;
- refill receipt paper on any printer.

**Kitchen staff:**

- read the live order list on the kitchen Terminal;
- print an order ticket from the Terminal;
- keep the Terminal charged and its paper topped up;
- tell the counter when an order is delayed or wrong;
- recognise the "not online" banner and use the paper fallback.

### 9.2 How each skill is taught

Use the same four steps for every skill — Tell, Show, Do, Check:

1. **Tell** — one or two sentences in plain English, no jargon.
2. **Show** — do it yourself on the live device, narrating each
   tap as you make it.
3. **Do** — the learner does it while you watch, on a real order.
4. **Check** — the learner does it again unaided and explains what
   they would do if it went wrong.

Rules for the sessions: one skill at a time; practise on real
orders with small amounts that are then refunded; never let a fear
of breaking the till take root — the handbook's first promise is
that no wrong button can ruin anything; keep every session short;
and always end by inviting two questions from the learner.

### 9.3 Session 1 — Manager handover (about 90 minutes)

Delivered by the engineer in one sitting, in this order:

1. **0:00–0:10 — System tour.** Name each device and its job (POS
   Lite, Solo and counter printer, Terminal, cash drawer); show
   what not to touch; point out the cheat sheet and the handbook.
2. **0:10–0:20 — Opening routine.** Power up, check the network
   status, check paper in every printer, open the cash float, log
   in with a PIN.
3. **0:20–0:40 — Ringing up orders.** Categories, modifiers (oat,
   almond, soya, extra shot, decaf, syrups), eat-in versus
   takeaway, parking an order, and watching it appear on the
   kitchen Terminal.
4. **0:40–0:55 — Card payments.** Handing the Solo to the customer,
   contactless, chip and PIN, the gratuity prompt, waiting for the
   green confirmation, handling a decline, reprinting a receipt.
5. **0:55–1:05 — Cash.** Taking cash, exact change, the drawer
   popping, securing the drawer, float checks.
6. **1:05–1:15 — Kitchen flow.** What the chef sees, printing a
   ticket, what to do when the sync banner says "not online", and
   calling an order through.
7. **1:15–1:25 — Closing.** Split bills, refunds with the manager
   PIN, the Z-report, cashing up, reconciling card totals against
   merchant payouts, and shutting down.
8. **1:25–1:30 — Questions and handover.** Cheat sheet placed at
   the till, portal handbook link, support number 020 4520 9114,
   and the promise that no question is ever too small.
9. **Last item, no time on the clock — the official name.** Explain
   that the till now says EGGI'S but the registered business name is
   still Greens Kitchen, and that only she can change it, with HMRC,
   the council, the insurer and the bank (Section 8.5). Leave her the
   drafted support request. This is the one follow-up that the
   engineer cannot complete, so confirm she has understood it and
   note the date agreed for sending it.

### 9.4 Session 2 — Team training (within the first week)

1. The manager delivers it, one staff member at a time, 20 minutes
   each, during a quiet period, using the four steps in 9.2.
2. Each person covers: PIN login, ringing an order with modifiers,
   a card payment, a cash payment, finding orders on the Terminal,
   and paper refill.
3. The engineer stays available on 020 4520 9114 for anything the
   manager is unsure about — a five-minute call beats a bad habit.
4. The manager records each person on the sign-off sheet (9.6) as
   soon as they pass.

### 9.5 Session 3 — Opening-day shadowing

1. Agree attendance in advance: the engineer's first two hours on
   the floor on Sunday 22nd November 2026 sit outside the fixed
   package unless agreed otherwise (the overtime terms in
   Section 1).
2. Whatever is agreed, run a five-minute pre-open briefing: who is
   on which device, today's specials, and the plan if the network
   drops.
3. Work the first rush together, then hold a ten-minute debrief:
   what slowed the queue, what confused the staff, and what to
   re-practise.
4. Hold a second short check-in at the end of the first trading
   week.

### 9.6 Competency sign-off

Each staff member demonstrates all of the following unaided before
being signed off; the manager initials each line:

- [ ] Logs in and out with their own PIN, and never shares it.
- [ ] Rings an order with at least two modifiers.
- [ ] Takes a card payment including the gratuity prompt.
- [ ] Takes a cash payment and gives exact change.
- [ ] Splits a bill across two payment methods.
- [ ] Finds a live order on the kitchen Terminal and prints a
      ticket from it.
- [ ] Refunds a transaction (manager profile only).
- [ ] Refills receipt paper on any printer.
- [ ] Runs the end-of-day close and reads the Z-report (manager).
- [ ] Explains what the "not online" banner means and what to do.

### 9.7 Aids left behind

1. A laminated cheat sheet at the till: opening, sales, payments,
   close-out, paper refill and the three quick fixes.
2. A five-step card beside the Terminal: open, read, print, call
   out, clear.
3. The portal (`migena/index.html`) already carries the client
   guides to print and leave behind: the Cafe Client Handbook, the
   Operations Flash Cards (seventeen tap-to-flip cards for opening,
   closing and stressful tasks such as refunds), the Admin Guide
   (adding, changing and removing staff PINs), the Management Guide
   (accounts, records and routines), and this sign-off sheet.
4. A QR code sticker linking to the portal, fixed inside the
   counter door.
5. The support number 020 4520 9114 printed on every aid.

### 9.8 Keeping the skills fresh

1. A ten-minute check-in at the end of day two.
2. A five-minute monthly drill: one refund, one paper refill and
   one close-out, timed for fun rather than for blame.
3. New starters: the manager runs the Session 2 checklist with
   them in their first week and signs them off.
4. After any firmware update or workflow change, re-brief the team
   for five minutes before trading.

### 9.9 The five mistakes that will happen, and their recoveries

1. **Wrong item or price tapped.** Void the line before payment;
   never refund a sale that has not been taken.
2. **Wrong modifier (oat milk missed).** Edit the cart, retap the
   modifier, then charge.
3. **Double charge.** Refund the second sale immediately with the
   manager PIN and show the customer the refund receipt.
4. **Card declined.** Stay calm, suggest contactless or a
   different card; never key the amount in twice.
5. **No order on the kitchen Terminal.** Check the sync banner; if
   it says "not online", call the order through and write it on a
   docket until the banner clears.

### 9.10 Learning order for the trainer

If the engineer is learning the till in order to teach it, work
through these five stages in order, on the live device, using the
two test items from Phase 5. Do not move on until a stage can be
done twice without a prompt.

1. **Till basics:** log in with a PIN, ring a sale with modifiers,
   park an order, reopen it, take a test payment, void a line,
   refund as the manager, and run the Z-report.
2. **Kitchen Terminal:** read the live order list, switch "Print
   order tickets" on and off, print one ticket, and load a paper
   roll.
3. **Printers and drawer:** load paper, run the self-test and the
   feed button, then "Open cash drawer" once the drawer printer
   arrives.
4. **Account and admin:** add an item, add a modifier set, add an
   employee, and find a sales report by operator.
5. **Hardware:** charge the Solo and dock it, pair it to the till,
   and check the Wi-Fi signal at the counter and in the kitchen.

How to learn each one:

1. Do it yourself first, on test items, before showing anyone.
2. Write the one-page cheat sheet straight afterwards, using the
   route names you actually saw on screen.
3. Teach it to one other person, and note the step that caused the
   pause; that step goes on the cheat sheet in bold.

---

## 10. Definition of Done

The job is complete only when all of the following are true:

1. All devices are mounted, powered, networked and tidy, with
   every cable secured to skirting or structure and no trip hazard.
2. The catalogue, modifiers, VAT, receipts, staff PINs, gratuity
   and kitchen routing are configured and spot-checked.
3. Rule U2 is resolved: POS Plus is active with a live test order
   seen on the kitchen Terminal. Rule U1 is either proven, with the
   drawer opening from its printer, or recorded as deferred with
   the printer on order and the interim cash routine handed over
   (Section 5.8).
4. Every one of the fourteen tests in Phase 5 has passed with
   printed evidence.
5. The manager has completed the training session (Section 9) and
   the competency sheet is ready for sign-off.
6. Health and safety walk-through passed: walkways and fire exits
   clear, no loose cables, no packaging left behind.
7. Billing agreed with the client and any overtime authorised.
8. Job notes, device serial numbers and photographs saved, and the
   post-installation documentation scheduled for publication.

---

## 11. Useful Contacts

| Contact | Detail |
|---|---|
| Engineer (Neville Bryce) | 020 4520 9114 |
| Support e-mail | contactus@itoldyouso.tech |
| Client primary contact | Migena Lika |
| Client second contact | Egzon Qelia |
| Job address | 345 Green Lanes, London N13 4JG |
| BT Business broadband | 0800 800 152 |
| Virgin Media Business | 0800 052 0800 |

*Prepared for the Migena installation job, version 1.0, November 2026.
This file is operational documentation for the engineer, not a
client-facing document; client-facing material stays on the portal
page.*

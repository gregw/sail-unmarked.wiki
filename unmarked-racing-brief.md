# Unmarked Racing

*Project brief · for Claude Code*

**Sail racing around virtual marks unremarkably.**

An app for sailing races around virtual marks, where every mark is a line to be crossed via GPS rather
than a point to be rounded. The intention of the application is both to allow more flexible
traditional racing without the hassle of laying marks; and to support some new racing formats made
possible by virtual marks and app tracking.

This brief is the design intent: the formats, the screens and the model. What is built, and exactly
how, is in the other pages of this wiki — start at [Home](Home) — and where they differ from this
brief, they are right.

## 01 Introduction

The core idea is to replace the rounding of physical marks (checked with the eyeball) with the
crossing of virtual lines (checked by the app). A line is used rather than a point primarily to reduce
issues with GPS accuracy and near misses, but it also has the significant advantage of removing the
need for Racing Rule of Sailing 18 (RRS18 - Mark Roundings). Already in normal club racing, fleets
routinely contest the start lines without the benefit of RRS18 and often rely on GPS instruments to
site the line as either one or both ends of the line cannot be seen. This application extends that
style of crossing to every mark rounding, most of which will be less contended than the start.

**RRS 18 (mark-room) never applies at a virtual mark**. There is no zone to reach and no inside or
outside overlap to adjudicate. That is a deliberate safety/simplicity choice, not a side effect, and it
shapes both the rules framing in section 6 and the crossing logic in sections 3 and 4.

The system has two parts. A client on the boat that reads GPS, detects crossings, times them, and
stores its own race record, working with no network. A server on shore that distributes course and
format definitions and aggregates results. The dividing principle, stated once and relied on
throughout: **a boat's own rounding and timing are computed entirely on the device and never wait on a
server**.

## 02 Race formats

Virtual courses as defined by this application can be used for traditional race formats, including
scratch or pursuit starts, and windward/leeward or passage courses. However, the capabilities of the
virtual marks and this software allow for some innovative race formats and options.

### No Race Committee on water

A course made entirely from virtual marks needs no race committee on the water to lay marks, raise
flags, or record times. Clubs are free to deploy boats if they wish, or to create courses that combine
real and virtual marks.

### Practise and Record attempts

The courses defined can be made always available so that a boat may join and race a course at any
time. This may be done simply for practice, or the software can track the best times over specific
versions of a course so that all-time records can be kept for a boat, club and/or course.

### Self-timed rolling start

Each boat starts in its own time. Its clock starts when it crosses the start line, timestamped by the
device. Traditional race processing software can still provide allocated start times, or a scratch
start can be done via a timer transmitted via the application.

### Distance Corrected handicap

A course may include one or more handicapped virtual marks that are allocated per boat according to
their handicap, effectively converting a Time Corrected Factor (TCF) to a Distance Corrected Factor
(DCF). Boats would have a scratch start and a scratch finish, with the first boat home winning on
handicap.

### Dynamic Live Courses

The Race Committee may edit a course in real time: shifting marks according to wind changes, or
shortening the course if need be. If network connectivity allows, these changes will be immediately
broadcast to the fleet and highlighted in the application.

### Circuit, join anywhere

A course can be designed as a circuit (or cycle) of vertical marks, with multiple entry points around
the circuit. Boats may join the defined loop at any of the permitted start lines and then finish where
they entered. The software is able to provide a live ranking of positions so boats will be able see
how they are performing. This allows boats to always start/finish close to their home waters and thus
will facilitate an new form of interclub racing.

Live rankings are network-dependent and degrade gracefully to last-known standings. A boat's own record
never depends on the network.

## 03 Virtual marks: the core model

### Lines, not points

A virtual mark is a line. A crossing is valid when the boat passes from the required side to the
opposite side in the required direction. There is no proximity radius and no single point of contest.

Lines are defined by two points, as current start/finish lines are today. However, either or both ends
may be defined to be infinite, so a line may not be geographically limited if that suites the course
design. Furthermore, either/both ends of a line may be placed on shore, to avoid issues with near-end
crossings. These lines can be used to mimic traditional marks and course infrastructure:

- **Start/Finish Line:** A finite virtual line can exactly represent a traditional start/finish line
  marked by a boat and pin. There is obviously no visual indication on the water of the line end, but
  boats are often unsighted to the line ends anyway. The application will provide easy to understand
  visualisations to help a boat cross a line, similar to start sequence instrument displays that are
  already used. In some circumstances, partial or fully infinite lines can be used to replace lines
  defined by shore infrastructure and a bearing.
- **Rounding Mark:** A virtual line can be used to replace a rounding mark. Boats much approach that
  line and get a positive indication from the application of a crossing before changing course onto
  the next leg. If the rounding is likely to be contested, then a finite line perpendicular to the
  approaching leg can be used and will be crossed by the fleet similar to a starting line is today. A
  lightly contested rounding (e.g. pursuit race) can be modelled with a half infinite line, starting at
  a point where a traditional mark should be and extending infinitely away in the direction of the
  approaching leg.
- **Passing Mark:** A virtual line parallel to the leg direction, but placed off to one side or the
  other of the course, can be used to mimic a passing mark.
- **Gate Mark:** A pair of virtual lines, parallel to the leg direction, placed either side of the gate
  location will mimic a gate mark by offering boats a choice of which to cross.
- **Island Rounding:** An island or landmark can be rounded by placing one or more half-infinite
  line(s) with non-infinite end(s) on the shore.

### The ends are named port and starboard

A line's two ends are called `port` and `starboard`, and those names are what orient it:

- **Forward** — leave the port end to port and the starboard end to starboard.
- **Reverse** — leave the port end to starboard and the starboard end to port.

The required sense is then legible off the line itself and there is no convention to memorise. Note
that the names are defined *relative to a forward crossing* rather than being a property of the line
sitting on its own, so a line crossed both ways — the leeward line that is start, mark 2, and finish —
is forward once and reverse twice.

### Sense and extent are two different tests

Deciding a crossing is two independent questions, and keeping them apart is what makes infinite ends
behave.

| Test | Question | Involves where the ends are? |
|---|---|---|
| **Sense** | Which way did the boat cross? | No. A sign test on the port→starboard orientation. |
| **Extent** | Did it cross the line, or its extension out past a finite end? | Only finite ends. |

**An infinite end is a bearing, not a place.** The lat/long given for it is a point the line runs
*through*, not where it stops. So the rule needs no exception at infinity: *a forward crossing leaves
the port end to port and the starboard end to starboard; an infinite end is out along the line without
limit, so it is always on the side its name says* — and therefore **only a finite end can be missed**.

"Leave the starboard end to starboard" is a mnemonic for the sense test written in the vocabulary of
the extent test, which is why it sounds paradoxical at infinity: the *point* that defined an infinite
end can easily fall on the other hand from the end itself. The point was never the end.

The Mark screen's three states in section 5 are exactly the combinations. **Approaching** is neither
settled; **crossed** is both passed; **missed** is the sense test passed and the extent test failed.

## 04 Course definition

Courses are built from the same lines as everything else. Each line is two points, each with an
`infinite` flag, and a course is an ordered sequence of crossings over them. A crossing is a required
sense, drawn as a triangle whose base sits on the line and whose apex points the way you must cross,
carrying its sequence letter inside. One line can hold several triangles, so a single line can be the
start, a rounding, and the finish at once.

**Lines are defined once and shared between courses**, not owned by one. A club's start line is the
same line in every course it appears in, and moving it should be one edit. The word is *line* rather
than *mark* for the same reason it is throughout: courses may eventually mix real marks with virtual
lines, and the two need different words.

The application will have course visualisation screens that can show either abstract courses like the
ones below, or the actual virtual lines laid over a marine chart.

| Field | Values | Shown as |
|---|---|---|
| Two ends, named | `port`, `starboard` | the two ends of the line |
| Position, each end | a named point, or latitude / longitude | where the end is |
| Infinite, each end | `true` / `false` | dot / triangle out along the line |
| Crossing sense | `forward` / `reverse` | triangle on the line, base on the line, apex in the crossing direction |
| Sequence letter | S, 1, 2, 3, …, F | the letter inside the triangle — *derived, not stored* |
| Notes | free text | nothing; it is for the reader of the file |

Forward means you leave the port end to port and the starboard end to starboard; reverse is the
opposite. A crossing the wrong way is logged but ignored, so a rounding is a single crossing in the
required sense, never an up-and-back.

**Roles and letters are positional.** There is no `role: start` field. The first step of a course is
the start and the last is the finish, and the sequence letters are derived from position for the same
reason — a stored letter can disagree with the order it sits in. The two-lap windward/leeward below
gets S, 2, and F onto one line for free, because that line simply appears three times in the sequence.
A consequence: neither the first nor the last step may be a gate, and once real marks exist, neither
may be a mark. You cannot start or finish on a point.

**A gate is a step that offers alternatives**, each of which is an ordinary step, so the two sides need
not be the same kind of thing — a gate with a virtual line one side and a real buoy the other is just a
list with one of each in it. The leg into a gate is measured to the midpoint between its alternatives,
so a course length does not depend on which side a given boat took.

### Leg length, and the handle

A leg is measured **between the midpoints of consecutive lines' two defined points**, and a course
length is the sum of its legs. A measured leg of zero is an error rather than a short leg: it means two
steps share a reference point, which no course means. A step may override the leg into it outright,
for a length that is a matter of record rather than of geometry.

The subtle part is deliberate. On an infinite end the point's *distance* along the bearing is arbitrary
— sliding it leaves the line geometrically identical — so **that point is the control handle for where
the line is measured to**. Place it where the fleet actually crosses. A course-design UI draws the leg
straight to the midpoint and lets somebody drag the handle until the course looks like the one they
meant. The same handle is what the distance-factor format in section 2 turns.

**Reading the diagrams:**

| Drawn as | Means |
|---|---|
| a solid cyan line | a line |
| a cyan dot at its end | a finite end |
| a cyan triangle out along it | an infinite end |
| a white triangle, base on the line, apex the way to cross | a crossing, forward |
| the same, pointing back across the line | a crossing, reverse |
| a green triangle / a red triangle | the start / the finish |

### Two-lap windward / leeward

The base case. A start / leeward / finish line carrying start up, mark 2 down, and finish down; a
windward line carrying 1 and 3 up. Read the leeward line in course order and its triangles are
forward, reverse, reverse.

![Two-lap windward/leeward](course-2lap-wl.svg)

### Triangle, sausage, sausage

Start up (S), round the windward gate (1), reach out to the wing and back (2, first lap only), down
through the start line (3), then two sausages up and down the windward gate: 4 up, 5 down, 6 up,
finish down (F).

![Triangle, sausage, sausage](course-tss.svg)

### Triple sausage, detached gates

Three beats to the windward gate (1, 3, 5) with two downwind gate roundings (2, 4). Here the gates are
detached: rather than hanging off the ends of the start line, each is its own pair of half-infinite
lines set below and to the sides, rounded either side.

![Triple sausage, detached gates](course-triple-sausage.svg)

### Crossing detection

Detect a crossing as the intersection of the segment between two successive quality fixes with the
line, not as proximity to the line. Proximity misreads a fast crossing of a thin line and cannot give a
clean crossing instant.

### Fix quality control

A single out-of-position fix is more dangerous to a line test than to almost anything else. If a flyer
lands on the far side, the segment out and the segment back both cut the line, manufacturing a matched
pair of crossings the boat never made. Fixes must be quality controlled. Layer the controls:

1. **Receiver metadata pre-filter:** reject on fix type, low satellite count, or a stated accuracy
   worse than a generous threshold. Necessary but not sufficient, since a wrong fix sometimes still
   reports optimistic accuracy.
2. **Kinematic plausibility gate (primary defence):** from the last known-good position and time,
   reject any fix whose implied ground speed is physically impossible for a boat. There is large
   headroom between real boat motion and a genuine flyer, so this gate has almost no false positives
   and catches the gross outliers that cause false crossings.
3. **Confirmed side change:** do not let any single segment commit a rounding. Catches the moderate
   outlier that passes the kinematic gate.

Prefer clean rejection and interpolation across good fixes over a heavy smoother. A filter aggressive
enough to reject outliers also lags true position and biases the crossing instant, which is the one
quantity the score depends on.

### Confirmation and timing

These are two separate jobs and must stay separate.

- **Validity** requires at least N consecutive quality fixes confirming the required side, a segment
  that intersects the line, then at least N consecutive quality fixes confirming the opposite side.
  Default N is 3, giving a 3-and-3 rule. A single flyer cannot produce 3 consecutive confirmed fixes on
  the far side, so it fails. N is a tunable default, not a fixed truth. See the open questions.
- **Time** is the interpolated instant at which the segment cuts the line. It is never the time of any
  fix. Taking the time from a confirming fix biases it, early if from the last near-side fix, late if
  from the first far-side fix.

### Direction, ducks, and latching

Trigger only on a confirmed crossing in the required direction. Log wrong-direction crossings for audit
but do not score them. Once a required-direction crossing is confirmed it latches and stands, so
nothing later can un-make it. This is monotone and needs no running parity that a late bad fix could
corrupt. The taut-string winding test used for point marks is not used, because it is undefined for a
line: a line holds no loops.

### Accuracy band

A boat is resolved to a side only when it is clear of the line by more than the fix uncertainty. Close
to the line it is not yet on either side, which stops a boat sitting on the line from generating a
burst of phantom crossings. Whether the band width should be a fixed declared value or the per-fix
stated accuracy is an open choice ([open questions](open-questions), 2). Both are implemented; a null
declared width selects the per-fix behaviour.

Note that this band belongs to the *sense* test — it is about the line, not about the ends. There is
deliberately no equivalent band at an endpoint; see below.

### One metre, and a hard edge

**The resolution of the whole system is one metre.** Every distance computed, displayed, or scored
against is rounded to the nearest metre, and the figure is declared once on each side of the
client/server split so the two cannot drift. GNSS on a phone does not honestly resolve better than
this, and a scoring edge that moves with the twelfth decimal place of a float is one nobody can argue
in front of a protest committee.

The consequence is deliberate and blunt: **a finite end is a hard edge. If you miss, you miss.** There
is no unresolved state at an endpoint and no band of doubt to fall into.

That rule is only defensible if the boat was told, so what the application owes the sailor instead is
**warning**. The Mark screen projects the boat's COG onto the line, reports the margin in metres from
that projected cut to the nearer *finite* end, and says loudly when the present course is running out
past it — long before the boat gets there. An infinite end raises no warning, because it is not a
hazard.

> **Audit trail**
>
> Log raw fixes, the QC decision for each, and every crossing candidate including rejected ones. A
> contested result then has a defensible record, for example "fix at t rejected, implied ground speed
> 63 kn". This matters more here than in most apps, because the app is scoring people.

## 05 Example screens

### Mark screen

One Mark screen, shown in three states: approaching, crossed, and missed. The line, the boat, its COG
projection, and the readout cells are identical across all three; only the state and the plotted data
change. Every logged fix is coloured by the side it was resolved to, and drawn hollow when its foot
fell beyond the line end. Crossed and Missed are alternate outcomes of the same approach, shown
together, not a sequence.

There is no state chip. The arrow at the top points along the next leg and carries the state itself.
It reads NEXT LEG while approaching and turns to THIS LEG the moment a valid crossing latches. Its
colour is the state: grey outline approaching, solid green crossed, bold red outline missed until the
boat crosses back. A small selector sets the orientation, shown here on North up.

| Approaching | Crossed | Missed |
|---|---|---|
| 18:41 · GPS 12 SV | 18:42 · GPS 12 SV | 18:42 · GPS 11 SV |
| **MARK 4** · 4 / 8 · NORTH UP | **MARK 4** · 4 / 8 · NORTH UP | **MARK 4** · 4 / 8 · NORTH UP |
| NEXT LEG **060°** ![next leg, approaching](nextleg-approach.svg) | THIS LEG **060°** ![this leg, crossed](nextleg-crossed.svg) | NEXT LEG **060°** ![next leg, missed](nextleg-missed.svg) |
| ![Mark screen, approaching](screen-mark-approach.svg) | ![Mark screen, crossed](screen-mark-crossed.svg) | ![Mark screen, missed](screen-mark-missed.svg) |
| Perp dist **84 m** · Dist on COG **102 m** | Perp dist **50 m** · Dist on COG **—** | Perp dist **49 m** · Dist on COG **—** |
| COG **030°** · SOG **6.4 kn** | COG **038°** · SOG **6.6 kn** | COG **321°** · SOG **5.9 kn** |
| Approaching. Required side confirmed, 3 fixes. | Crossed 18:42:07. Required direction. Latched. 3 + 3. | Side change was past the E end. No crossing. |

In words: each screen is the same Mark view. The top arrow points along the bearing to the following
mark, 060 here, grey while approaching, green once a crossing latches, red on a miss. The plot shows the
virtual line in cyan, the boat, a dashed COG projection with a ring where it cuts the line, the recent
fixes coloured by side, and either the interpolated crossing ringed in green with its time, or the
rejected crossing marked past the end in red. The readouts give perpendicular distance, distance along
COG (a dash once the COG no longer cuts the line), COG, SOG, and a status line.

### Orientation modes

The display is switchable between orientations, set by a selector on the Mark screen and the course
overview alike. Leg up and Line up both turn the whole display when the boat crosses onto the next leg;
North up never turns. The built client adds a fourth, **COG up** — the boat's own heading at the top,
as a plotter shows it — which swings on the boat rather than on the course, eased so it drifts rather
than shakes.

| Leg up — *turns on cross* | North up — *never turns* | Line upendicular — *turns on cross* |
|---|---|---|
| ![Leg up, before](orient-legup-a.svg) → ![Leg up, after the cross](orient-legup-b.svg) | ![North up](orient-northup.svg) | ![Line perpendicular, before](orient-lineperp-a.svg) → ![Line perpendicular, after the cross](orient-lineperp-b.svg) |
| The current leg points up. On a cross the display turns so the new leg is up, the this-leg arrow points straight up, and the line just crossed swings behind. | North stays at the top and nothing turns on a cross. The line and boat sit at their true bearings and the arrow points at the real next-leg bearing. | The live line is drawn square across the top, so you always approach straight up. On a cross the next line squares up and the old one swings behind. |

### Course screen

> **Placeholder · to be supplied**
>
> An open-sea chart of the race area, north up, showing the virtual mark lines in the app's line
> styling (finite lines with two ends, half-infinite lines fading to an infinity mark, start and finish
> picked out) and the live GPS track of every boat with your own highlighted. No coastline model. A
> worked example is to be supplied.

### Live place, circuit format

The second screen answers a different question: where you stand in the fleet right now, on handicap,
when boats started at different times, carry different handicaps, and are on different parts of the
course. It is the live view behind the circuit format's rankings. The idea is to place every boat at
the moment its handicap-adjusted time equals yours, and compare how far each has got.

There are two modes, and the mode decides where the handicap is applied so it is never applied twice.
In a **same-course race** every boat sails the same distance and the handicap sits in the time, so the
reference clock is your corrected elapsed time (elapsed by your TCF) and boats are compared by distance
to finish at that corrected time. In a **corrected-distance race** the handicap sits in each boat's
course length instead, first home on actual elapsed wins, so the same picture is used with the
reference clock set to your actual elapsed time and no TCF applied. The screen below shows the
same-course mode only.

**LIVE PLACE** · 4th / 6 · 18:57 · GPS 12 SV · live<br>
**SAME COURSE** · CORR DISTANCE — handicap in time · compared at your corrected elapsed **56:00**

![Live place, same-course mode](screen-live-place.svg)

| Drawn as | Means |
|---|---|
| a solid bar | confirmed, sailed |
| a faint hatched bar | projected to your corrected time |
| a thin line | sailed on past your corrected time |
| an arrow head | position at your corrected time |
| a hollow dot | current position |

Reading it in words: the horizontal axis is percent of the shared course by distance to finish, 0 at
the left, the finish at the right. Your corrected elapsed time is the reference clock, here 56:00,
drawn as the white vertical line. Each boat's arrow head sits at where that boat was, is, or will be
when its own corrected elapsed time equals 56:00, so the heads form a corrected ladder and the head
furthest right is leading. A boat already past that corrected time is solid up to it with a thin line
running on to its current position. A boat not yet there is solid to its current position with a
projected segment reaching on to where it is expected to be. Your own arrow is solid only, because at
your corrected time you are exactly where you are.

> **Two teaching cases in the mock**
>
> Bombora sits behind you on the water, its current dot is left of your line, yet its projection
> reaches past you, so on corrected time it is ahead. Currawong is the mirror, physically ahead with its
> current dot past your line, but its position at your corrected time is behind you. Current position
> and corrected standing are different questions, which is why the screen carries both the boat head
> and the current dot.

## 06 Rules framing: RRS as the default

The default is the Racing Rules of Sailing, with one exclusion: **RRS 18 (mark-room) never applies at a
virtual mark**. There is no point to touch and no inside or outside overlap to adjudicate, so boats
meeting near a line fall back on the Part 2 right-of-way rules (and RRS 19 At an obstruction if part of
the line is ashore).

Using some different formats can spread the fleet in time and space, leaving those rules little to
govern. The worst case is little different to a congested start-line, with no RRS18 protection of
either end and with boats unable to site the ends of the line and instead relying of GPS/software to
approach and cross the line.

Note also that COLREGS could be used, if careful course design and format selection can significantly
reduce contested water.

## 07 Worked course

The example course, in the originator's words:

> An east-west start and finish line in Manly Cove, a line going infinitely due east from Sow and Pigs
> reef, a line going infinitely south from Shark Island, a 100 m line in Obelisk Bay parallel to the
> coast, a line going infinitely south from Sow and Pigs, then finish.

Structured against the line model. The two lines from Sow and Pigs share a single fixed end at the
reef, which is why points are named and defined once rather than written out per line. The Seq column
is *derived* from the order of the rows, not stored.

| Seq | Line | Port end | Starboard end | Bearing | Compass sense |
|---|---|---|---|---|---|
| S | Manly Cove line | east, on shore | west, on shore | `090 / 270` | southbound (start) |
| 1 | Sow and Pigs east | the reef | ∞ along 090 | `090` | southbound |
| 2 | Shark Island south | the island | ∞ along 180 (shore-limited) | `180` | westbound |
| 3 | Obelisk Bay line | north | south | `along coast` | northbound |
| 4 | Sow and Pigs south | the reef | ∞ along 180 | `180` | eastbound |
| F | Manly Cove line | east, on shore | west, on shore | `090 / 270` | northbound (finish) |

The compass column is a *description* of this particular course, not part of the model. In the file
each crossing is `forward` or `reverse` against the line's own port/starboard order, because a compass
sense is ambiguous for a line lying near the direction of travel and goes silently wrong the moment
somebody edits the line. Which end is port and which starboard here follows from the required sense,
and is unverified along with it.

> **Flagged as unverified**
>
> The required crossing senses are inferred from the course order, not stated by the originator. They
> must be set explicitly per line in configuration, and confirmed against the geometry once the points
> are surveyed.
>
> No coordinates are given here on purpose. Real positions and the datum (WGS84 is assumed) are to be
> supplied, not guessed. Every position below is `null`, and the server reports each unsurveyed point
> as a problem rather than pretending to know it.

The configuration, in the format as implemented — an excerpt, with its positions left null. The whole
file, with positions placed on a chart and a harbour circuit beside it, is
`data/config/clubs/myc.org.au/2026-passage-examples.yaml`, and [course-model](course-model) is the
reference for the format.

```yaml
# clubs/myc.org.au/2026-passage-examples.yaml
# One file per club and series. The PATH is the identity: this file is filed
# under clubs/myc.org.au/ and named 2026-passage-examples, so its club is
# myc.org.au and its series is 2026-passage-examples. Nothing here resolves
# from any other file.

name: Manly Cove circuit (example)
datum: WGS84

defaults:
  confirmFixes: 3            # N for the 3-and-3 rule; tunable
  accuracyBandM: null        # fixed half-width, or null for per-fix accuracy
  qc:
    minSatellites: 4         # metadata pre-filter: necessary, not sufficient
    maxAccuracyM: 25
    maxSpeedKn: 40           # the kinematic gate: the primary defence

# Points, surveyed once and referred to by id, so a correction is one edit.
# Sow and Pigs is shared by two lines, which is why this section exists.
points:
  sow-and-pigs:
    name: Sow and Pigs reef
    latitude: null
    longitude: null
  sowpigs-east-handle:
    latitude: null
    longitude: null
    notes: Sets the 090 bearing of sowpigs-east and nothing else. Place it
           where the fleet crosses: it is half of the midpoint the legs
           either side are measured to.
  shark-island: { latitude: null, longitude: null }
  manly-cove-w: { latitude: null, longitude: null, notes: On shore. }
  manly-cove-e: { latitude: null, longitude: null, notes: On shore. }

# Lines. FORWARD leaves the port end to port and the starboard end to
# starboard; REVERSE does the opposite. An end with infinite: true is a
# BEARING, NOT A PLACE -- the line runs out through that point and keeps
# going, which is why only a finite end can be missed.
lines:
  manly-cove:
    name: Manly Cove start/finish line
    port:      { at: manly-cove-e }
    starboard: { at: manly-cove-w }
    notes: Both ends on shore, so there is no near-end crossing to dispute.
  sowpigs-east:
    port:      { at: sow-and-pigs }
    starboard: { at: sowpigs-east-handle, infinite: true }
  shark-south:
    port:      { at: shark-island }
    starboard: { at: shark-south-handle, infinite: true }

# Courses. THE FIRST STEP IS THE START AND THE LAST IS THE FINISH, so there
# are no roles to write down and nothing that can disagree with the order.
# The letters S, 1, 2, ... F are derived from position.
courses:
  manly-cove-circuit:
    name: Manly Cove circuit
    closed: false
    sequence:
      - { line: manly-cove,    cross: forward, notes: Start. Southbound. }
      - { line: sowpigs-east,  cross: forward }
      - { line: shark-south,   cross: forward }
      - { line: obelisk,       cross: forward }
      - { line: sowpigs-south, cross: forward }
      - { line: manly-cove,    cross: reverse, notes: Finish. Northbound. }
```

> **Shapes the format deliberately does not take**
>
> Each of these looks reasonable and is a defect rather than a matter of taste.
>
> **No `type: finite | half_infinite` on the line.** The end type belongs to each *end*, and hoisting it
> to the line would force two incompatible schemas — `end_a`/`end_b` for one kind of line, `fixed_end`
> plus `bearing_deg` for the other — behind a `type` key that is derivable from the ends anyway.
>
> **No compass letters for a sense.** `cross: S` for "southbound" collides with `S` the sequence letter
> for the start, and a compass sense is ambiguous for a line lying near the direction of travel and
> silently wrong the moment somebody edits the line. Forward/reverse moves with the line.
>
> **No `marks:`.** It re-imports the word the whole design exists to remove, and leaves nothing to call
> a real mark when mixed courses arrive.
>
> **No `TBD` in a numeric field**, which is a parse error, not a placeholder. An unsupplied position is
> `null`, and is reported as a problem by name.
>
> **No snake_case.** sail-jinx and sailing-pf are camelCase throughout, and matching them matters more
> than which is nicer.

### Races: a definition in the series file, a record of the afternoon in the store

A race's *definition* — a date, a format, a course and variant for each division, a planned start, and
the race that follows it — is configuration, and lives in the series file under `races:`, beside the
courses it names. What *happened* — who joined, what was said, which flags were raised — is conduct,
and is written to the store, never to the programme file. See
[the client–server dialog](client-server-dialog), §12.

**What each format needs is still open**, so `format` is a free string and no format-specific
parameters are asserted ahead of the requirement.

## 08 Technology

### Client, on the boat

The UI is HTML, CSS, and JavaScript. The wrapper decides how that same build reaches a phone versus a
browser, and whether it can log GPS while backgrounded, which is the deciding constraint.

- **Wrapper: Capacitor.** One web codebase wraps as native Android and iOS, where a
  background-geolocation plugin gives continuous tracking with the screen off. The same build without
  the native shell is the browser fallback, so the fallback is the same product, not a second one.
- **Offline-first, non-negotiable.** The course and format definitions are downloaded and cached
  before the start. Crossing detection, fix QC, and latching all run on-device from raw GNSS, which
  needs no network. GNSS also provides a precise time source worth using in preference to the system
  clock.
- **Network is opportunistic only.** Results sync when signal returns, and live circuit rankings
  degrade to last-known standings. The boat's own rounding and timing never wait on a server.

> **Verify at build time**
>
> Background-geolocation behaviour, iOS Safari suspension of the Geolocation API in the fallback, and
> Capacitor and plugin version details all shift over time. Treat the direction of these constraints as
> sound and confirm the current specifics when building rather than taking them as settled here.

### Server, on shore

Java 21 on an embedded Jetty 12 server, YAML configuration, and JSON file persistence, following the
same approach as the sail-jinx and sailing-pf projects. Maven, Jackson, no database, and no framework.
Port 8083, since 8081 and 8082 are those two projects and 8888 is sailing-pf's admin connector.
Initial deployment on a Raspberry Pi, served at unmarked.mortbay.org (proposed).

- Serve course, format, and handicap definitions to clients.
- Receive and store race records as JSON files.
- Aggregate results and compute live circuit rankings.
- Optionally compute distance factors from Performance Factors, reusing the sailing-pf read side.

The server is explicitly outside the rounding path. It distributes and aggregates, it does not
adjudicate a crossing. The distance-factor format is the one place it computes geometry — each boat's
sub-line, before the start — and even there the boat still detects and times its own crossings from
raw GNSS.

#### Positions are SignalK's

`latitude` and `longitude`, spelled out, **signed decimal degrees**, WGS84. This is not a preference:
the SignalK specification's `schemas/definitions.json` documents the `deg` unit as "latitude or
longitude in decimal degrees" and defines `navigation.position` as `{latitude, longitude, altitude}`.
Matching it means a position off a SignalK stream drops in with no conversion, and a conversion is
where a hemisphere gets inverted.

Degrees and decimal minutes — `33 48.072 S` — is what a chart and a plotter show, so it belongs *on
screen, in both directions*, where a bad transcription can be caught by the person who made it. It
does not belong in a file, where the same mistake is a silently displaced mark.

> **Conventions taken from the repositories**
>
> The conventions here are those of the sail-jinx and sailing-pf repositories rather than assertions:
> records for models with compact constructors for defaults, Allman braces, defensive loading that
> reports and skips rather than throwing, unknown YAML and JSON properties ignored so a newer file loads
> on an older build, clubs keyed by domain, atomic writes with an append-only journal, and a
> `StaticResourceServlet` that resolves `<!-- INCLUDE -->` without a templating engine.
>
> One convention is worth naming because it decides where the important code goes. sail-jinx keeps its
> scoring in `static/scoring.js` with `scoring-test.html` as an executable specification run from the
> Maven build. The same split applies here for the same reason: the logic that decides a result runs on
> the boat, so it is JavaScript, and its specification runs in the build or it rots.

### Data flow

1. Client fetches course and format config from the server before the start and caches it.
2. Client logs raw fixes, QC decisions, and crossings locally throughout the race.
3. Client posts its race record to the server when signal allows; the server stores it as JSON.
4. Server aggregates records and serves standings; the circuit format polls for live rankings when
   connected.

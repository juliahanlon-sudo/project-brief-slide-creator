# Skill: Create Project Brief Slide

## What this does
Inserts a new project brief slide at position 0 of the standard design presentation deck.
The user provides a city. The skill looks up all active building codes for that city,
confirms them with the user, then pulls portfolio data and lease dates to build the slide.

---

## Trigger phrases
- "create a project brief slide for [city]"
- "add a brief slide for [city]"
- "generate a project slide for [city]"

---

## Fixed values (never ask the user)
- **Deck ID**: `13EC2yHgRimfVmmNERfa6GJpX90rBfV7BX3e0iXDJjqU`
- **Template slide ID**: `SLIDES_API1948565382_0` — always duplicate this slide, never build from scratch or duplicate a city slide
- **Insertion position**: 0 (always first slide)
- **OccCap sheet ID**: `1SOpzNs6yiMiKUBYliI8mMMER3Gw25g-72ixC5tL4n1I`
- **Master File sheet ID**: `1dL0VuToueY9ivM3BdHOiAOadZ9_FLzT7j3PAi5wDvwA`

---

## Interaction flow

### Step 1 — User provides city
User says something like: "Create a project brief slide for San Francisco"

### Step 2 — Look up building codes, then ask everything in ONE message
Query the OccCap sheet. Find all unique building codes where City matches (case-insensitive).
Handle the sparse city column: carry forward the last non-empty city value row by row.

Present the building codes AND ask for all future state fields in a single message:

```
I found the following building codes for San Francisco:

  SFO01 — Salesforce Tower San Francisco
  SFO05 — Salesforce West (San Francisco)

Remove any that are wrong or add any missing ones, and fill in the future state details:
- Future building code (e.g. "SFO06" — enter same code if unchanged)
- Future floors/description (e.g. "L6 (Decom Floor 5)" or "TBD")
- Future lease begin date
- Future lease expiration date
- Future seats
- Future RSF and ASF (e.g. "24k / ?k")
- M&E / Customer-facing space (Yes/No)
- Future design standard (e.g. Salesforce Lite, Salesforce, Other)
- Future occupancy ratio
```

Note: Country is derived automatically from the OccCap data — do not ask the user for it.

### Step 3 — User responds with confirmed codes + future state
- If the user removes a code from the listed codes → drop it
- If the user adds a code → include it
- If the user says nothing about the codes → treat all listed codes as confirmed
- Build the slide immediately once this single response is received — no further confirmation needed

### Step 4 — Build and insert the slide
Once the user's single response is received, build immediately:
1. Duplicate `SLIDES_API1948565382_0` (the template slide) using `duplicateObject`
2. Move the new slide to position **1** using `updateSlidesPosition` — the template must remain at position 0
3. Use `replaceAllText` scoped to the new slide ID to fill in all values
4. Use `deleteText` + `insertText` directly on table cells for Floors (current and future) and the headcount breakdown rows — do NOT rely on replaceAllText for these, as it causes ordering collisions

**replaceAllText token map** (template → real value):
- `City, Country` → `{city}, {country}`
- `Current Portfolio [CUR_CODE]` → `Current Portfolio [{codes}]`
- `Future State [FUT_CODE]` → `Future State [{future_code}]`
- `Building Name` → building name from OccCap
- `Floor Description` → e.g. "L1 & L2 (2 occupied)"
- `Lease Expiration: TBD` (current portfolio) → actual lease expiration
- `### HC` → `{total_hc} HC`  ← **must come BEFORE `###`** to avoid partial match corruption
- `###` → cap seats
- `##k` → sq ft rounded to nearest k
- `Lease Began: TBD` → actual lease begin date
- `Occupancy Ratio X.X:1` → actual occupancy ratio
- `TBD\nFloors TBD\nLease Expiration Date: TBD` → `TBD\n{future_floors}\nLease Expiration Date: {future_lease_exp}` (future address stays TBD)
- `2\nFloors` in the **future** metric table → `{future_floor_count}\nFloors`
- `TBD / TBD` (RSF/ASF) → `{rsf} / {asf}`
- `Month YYYY` → current month and year
- `MM/DD/YYYY` → today's date
- Headcount rows: replace each function name and percentage in-place

**Important rules:**
- The future state building address must always show `TBD` — never carry over the current building address
- The future state Floors metric cell must be populated with the value the user provided (e.g. "2"), not left as "1"
- Photo placeholders on the template already have rounded corners — do not delete and recreate them
- The template's photo boxes sit below the title — do not move them

---

## Data sources

### OccCap sheet — current portfolio
- Spreadsheet ID: `1SOpzNs6yiMiKUBYliI8mMMER3Gw25g-72ixC5tL4n1I`
- Tab: `OccCap`
- The City column is sparse — carry forward the last non-empty value row by row
- Match city case-insensitively
- Aggregate across ALL confirmed building codes for the city:
  - **Buildings**: list of unique building names (strip trailing "(City)" suffix)
  - **Floors**: count of all unique Floor Name values across all confirmed codes (all floor types included)
  - **Cap Seats**: sum of Floor Total Capacity Seats across all confirmed codes
  - **Sq Ft**: sum of Floor Leased Area Sq Ft across all confirmed codes
  - **Occupancy Ratio**: weighted average of Occupancy Ratio (weight by sq ft),
    formatted as X.X:1
  - **M&E**: Yes if any row across confirmed codes has Floor Type = "Meeting & Events"

- Tab: `EmpDes`
  - Filter by city name in column A (case-insensitive)
  - City-level headcount — one row per city, covers all buildings
  - Column C (index 2) = total headcount
  - % Share columns (last 12, starting ~index 29):
    G&A/Other, Strategy, GovCloud, OU/Sales, Slack, Legal,
    Engineering, Customer Success, Prof Serv, DET, Product, CEO
  - Values are decimals (0.36 = 36%). Only show functions > 0.5%.

### Master File — lease dates
- Spreadsheet ID: `1dL0VuToueY9ivM3BdHOiAOadZ9_FLzT7j3PAi5wDvwA`
- Tab: `Floor Level`
- Filter rows where Building Code matches ANY of the confirmed codes
- `Lease Beg Date` and `Lease Exp Date` are Excel serial numbers
- Per building code: use earliest Lease Beg Date and latest Lease Exp Date
- Convert serials: `datetime(1899, 12, 30) + timedelta(days=serial)` → format M/D/YY
- If multiple codes: show each building's lease dates separately in the current portfolio box

---

## Slide layout

```
┌──────────────────────────────────────────────────────────────────────┐
│  City, Country                                                        │
├──────────────┬────────────────────────────┬─────────────────────────┤
│              │  Current Portfolio         │  Future State           │
│  [Add        │  Bldg 1 name               │  Bldg name              │
│   Photos     │  Bldg 2 name (if multiple) │  Future floors          │
│   Here]      │  Lease Began / Expires     │  Lease Exp: X           │
│  (top)       ├────────┬──────────┬────────┼──────┬────────┬─────────┤
│              │Floors  │Cap Seats │ Sq Ft  │Floor │ Seats  │RSF/ASF  │
│              ├────────┴──────────┴────────┼──────┴────────┴─────────┤
│              │ Occ Ratio / M&E / Design   │ Future details           │
├──────────────┼────────────────────────────┴─────────────────────────┤
│  [Add        │  Headcount by Function                                │
│   Photos     │  [total] HC at [Month Year]                           │
│   Here]      ├────────────────────────────┬────────────────────────┤
│  (bottom)    │  BU/OU                     │  % of Total            │
│              │  ...rows...                │  ...pcts...            │
├──────────────┴────────────────────────────┴────────────────────────┤
│  MM/DD/YYYY                                                          │
└──────────────────────────────────────────────────────────────────────┘
```

The slide uses a BLANK layout. The template master already includes the
Salesforce logo and background — do not add them.

### Multiple buildings in current portfolio box
If multiple codes are confirmed, stack building names and show combined totals:
```
Salesforce Tower San Francisco
Salesforce West (San Francisco)
Lease Began: 1/1/2016   Lease Expiration: 12/31/2030
```
Floors / Cap Seats / Sq Ft show the combined total across all buildings.

---

## Element positions

All units in inches. Multiply by 914400 for EMU.
Slide is 10 × 7.5 inches.

| Element | Left | Top | Width | Height |
|---|---|---|---|---|
| Title | 0.30 | 0.12 | 7.50 | 0.55 |
| Photo placeholder top | 0.30 | 0.75 | 2.75 | 2.20 |
| Photo placeholder bottom | 0.30 | 3.10 | 2.75 | 2.75 |

Note: The title bottom edge is at ~0.67" (top 0.12 + height 0.55). Photo placeholders start at 0.75" — do not overlap the title.
| Current portfolio box | 3.20 | 0.72 | 3.15 | 4.50 |
| Future state box | 6.45 | 0.72 | 3.35 | 4.50 |
| Headcount box | 3.20 | 5.35 | 6.60 | 1.90 |
| Date | 0.30 | 6.90 | 2.00 | 0.30 |

---

## Colors

```python
NAVY    = {"red": 0.012, "green": 0.102, "blue": 0.247}  # #032940
TEAL    = {"red": 0.0,   "green": 0.639, "blue": 0.839}  # #00A3D6
MAGENTA = {"red": 0.690, "green": 0.055, "blue": 0.541}  # #B00E8A
WHITE   = {"red": 1.0,   "green": 1.0,   "blue": 1.0}
BLACK   = {"red": 0.0,   "green": 0.0,   "blue": 0.0}
LGRAY   = {"red": 0.95,  "green": 0.95,  "blue": 0.95}
MGRAY   = {"red": 0.6,   "green": 0.6,   "blue": 0.6}
BORDER  = {"red": 0.80,  "green": 0.80,  "blue": 0.80}
```

Font: `"Arial"` throughout.

---

## Full Python implementation

```python
import re
from datetime import datetime, timedelta
from googleapiclient.discovery import build

DECK_ID    = '13EC2yHgRimfVmmNERfa6GJpX90rBfV7BX3e0iXDJjqU'
OCCCAP_ID  = '1SOpzNs6yiMiKUBYliI8mMMER3Gw25g-72ixC5tL4n1I'
MASTER_ID  = '1dL0VuToueY9ivM3BdHOiAOadZ9_FLzT7j3PAi5wDvwA'
SCOPES     = ['https://www.googleapis.com/auth/spreadsheets.readonly',
              'https://www.googleapis.com/auth/presentations']

NAVY    = {"red": 0.012, "green": 0.102, "blue": 0.247}
TEAL    = {"red": 0.0,   "green": 0.639, "blue": 0.839}
MAGENTA = {"red": 0.690, "green": 0.055, "blue": 0.541}
WHITE   = {"red": 1.0,   "green": 1.0,   "blue": 1.0}
BLACK   = {"red": 0.0,   "green": 0.0,   "blue": 0.0}
LGRAY   = {"red": 0.95,  "green": 0.95,  "blue": 0.95}
MGRAY   = {"red": 0.6,   "green": 0.6,   "blue": 0.6}
BORDER  = {"red": 0.80,  "green": 0.80,  "blue": 0.80}

IN = 914400
PT = 12700


# ── Helpers ────────────────────────────────────────────────────────────

def serial_to_date(val):
    if not val: return 'TBD'
    try:
        n = float(val)
        if n <= 0: return 'TBD'
        return (datetime(1899, 12, 30) + timedelta(days=n)).strftime('%-m/%-d/%y')
    except Exception:
        return str(val)


def px(inches): return int(inches * IN)


def elem_props(slide_id, l, t, w, h):
    return {
        "pageObjectId": slide_id,
        "size": {"width":  {"magnitude": px(w), "unit": "EMU"},
                 "height": {"magnitude": px(h), "unit": "EMU"}},
        "transform": {"scaleX": 1, "scaleY": 1,
                      "translateX": px(l), "translateY": px(t), "unit": "EMU"}
    }


def rgb(c):   return {"rgbColor": c}
def solid(c): return {"solidFill": {"color": rgb(c)}}


# ── Step 1: Discover building codes for a city ─────────────────────────
# Call this first. Present results to user and wait for confirmation
# before calling anything else.

def get_buildings_for_city(sheets, city):
    """
    Returns dict of {building_code: building_name} for the given city.
    Handles sparse City column by carrying forward last non-empty value.
    Only returns codes with active (non-expired) leased sq ft > 0.
    """
    rows = sheets.spreadsheets().values().get(
        spreadsheetId=OCCCAP_ID, range='OccCap!A:T'
    ).execute().get('values', [])

    hdr = rows[0]
    def ci(name):
        for i, h in enumerate(hdr):
            if name.lower() in h.lower(): return i
        return None

    c_city  = ci('City')
    c_code  = ci('Rems Building Code')
    c_bldg  = ci('Building Name')
    c_sqft  = ci('Floor Leased Area Sq Ft')

    buildings = {}   # code -> {name, sqft}
    last_city = ''
    last_code = ''
    last_bldg = ''

    for row in rows[1:]:
        def g(i): return row[i].strip() if i is not None and i < len(row) else ''
        cur_city = g(c_city) or last_city
        cur_code = g(c_code) or last_code
        cur_bldg = g(c_bldg) or last_bldg

        if cur_city: last_city = cur_city
        if cur_code: last_code = cur_code
        if cur_bldg: last_bldg = cur_bldg

        if cur_city.lower() != city.strip().lower(): continue
        if not cur_code: continue

        try: sqft = float(g(c_sqft))
        except: sqft = 0

        if cur_code not in buildings:
            # Strip "(City)" suffix from building name
            clean = re.sub(r'\s*\(' + re.escape(cur_city) + r'\)\s*', '',
                           cur_bldg, flags=re.I).strip()
            buildings[cur_code] = {'name': clean, 'sqft': 0}
        buildings[cur_code]['sqft'] += sqft

    # Filter to codes that have actual sq ft (removes phantom rows)
    active = {k: v for k, v in buildings.items() if v['sqft'] > 0}

    # If nothing has sqft (live sheet returns 0 from downloaded xlsx),
    # return all codes found — the live sheet will have real values
    return active if active else {k: v for k, v in buildings.items()}


# ── Step 2: Fetch aggregated portfolio data ────────────────────────────

def fetch_occcap(sheets, city, confirmed_codes):
    """Aggregate OccCap data across all confirmed building codes."""
    rows = sheets.spreadsheets().values().get(
        spreadsheetId=OCCCAP_ID, range='OccCap!A:T'
    ).execute().get('values', [])

    hdr = rows[0]
    def ci(name):
        for i, h in enumerate(hdr):
            if name.lower() in h.lower(): return i
        return None

    c_city  = ci('City')
    c_code  = ci('Rems Building Code')
    c_bldg  = ci('Building Name')
    c_floor = ci('Floor Name')
    c_ftype = ci('Floor Type')
    c_seats = ci('Floor Total Capacity Seats')
    c_sqft  = ci('Floor Leased Area Sq Ft')
    c_occ   = ci('Occupancy Ratio')

    codes_upper = {c.upper() for c in confirmed_codes}
    floors, total_seats, total_sqft = set(), 0, 0.0
    occ_w, has_me = 0.0, False
    bldg_names = {}
    last_city = last_code = last_bldg = ''

    for row in rows[1:]:
        def g(i): return row[i].strip() if i is not None and i < len(row) else ''
        cur_city = g(c_city) or last_city
        cur_code = g(c_code) or last_code
        cur_bldg = g(c_bldg) or last_bldg
        if cur_city: last_city = cur_city
        if cur_code: last_code = cur_code
        if cur_bldg: last_bldg = cur_bldg

        if cur_code.upper() not in codes_upper: continue

        ft = g(c_ftype)
        if ft in ('Workspace', 'Mixed'):
            fn = g(c_floor)
            if fn: floors.add(f"{cur_code}_{fn}")
        if ft == 'Meeting & Events':
            has_me = True

        if cur_code not in bldg_names:
            clean = re.sub(r'\s*\(' + re.escape(cur_city) + r'\)\s*', '',
                           cur_bldg, flags=re.I).strip()
            bldg_names[cur_code] = clean

        try:
            sq = float(g(c_sqft))
            total_sqft += sq
            try: occ_w += float(g(c_occ)) * sq
            except: pass
        except: pass
        try: total_seats += int(float(g(c_seats)))
        except: pass

    occ = (occ_w / total_sqft) if total_sqft else 0

    return {
        'building_names': list(bldg_names.values()),
        'floors':         len(floors),
        'cap_seats':      total_seats,
        'sqft':           int(total_sqft),
        'occupancy_ratio': f"{occ:.1f}:1",
        'has_me':         has_me,
    }


def fetch_headcount(sheets, city):
    rows = sheets.spreadsheets().values().get(
        spreadsheetId=OCCCAP_ID, range='EmpDes!A:AQ'
    ).execute().get('values', [])

    PCT_LABELS = ['G&A/Other','Strategy','GovCloud','OU/Sales','Slack','Legal',
                  'Engineering','Customer Success','Prof Serv','DET','Product','CEO']
    PCT_START  = 29

    for row in rows[1:]:
        def g(i): return row[i].strip() if i < len(row) else ''
        if g(0).lower() != city.strip().lower(): continue
        try: total_hc = int(float(row[2])) if len(row) > 2 else 0
        except: total_hc = 0

        breakdown = {}
        for j, lbl in enumerate(PCT_LABELS):
            try:
                v = float(row[PCT_START + j])
                if v > 0.005: breakdown[lbl] = v
            except: pass
        return breakdown, total_hc

    return {}, 0


def fetch_lease_dates(sheets, confirmed_codes):
    """Returns (earliest_begin, latest_expiry) across all confirmed codes."""
    rows = sheets.spreadsheets().values().get(
        spreadsheetId=MASTER_ID, range='Floor Level!A:AH'
    ).execute().get('values', [])

    hdr = rows[0]
    def ci(name):
        n = name.lower().replace(' ', '')
        for i, h in enumerate(hdr):
            if n in h.lower().replace(' ', ''): return i
        return None

    c_code = ci('BuildingCode')
    c_beg  = ci('LeaseBegDate')
    c_exp  = ci('LeaseExpDate')

    codes_upper = {c.upper() for c in confirmed_codes}
    earliest, latest = None, None

    for row in rows[1:]:
        def g(i): return row[i] if i is not None and i < len(row) else ''
        if g(c_code).strip().upper() not in codes_upper: continue
        try:
            b = float(g(c_beg))
            if earliest is None or b < earliest: earliest = b
        except: pass
        try:
            e = float(g(c_exp))
            if e and (latest is None or e > latest): latest = e
        except: pass

    return serial_to_date(earliest), serial_to_date(latest)


# ── Step 3: Build the slide ────────────────────────────────────────────

def build_slide(creds, city, country, confirmed_codes, future_state):
    sheets = build('sheets', 'v4', credentials=creds)
    slides = build('slides', 'v1', credentials=creds)

    current              = fetch_occcap(sheets, city, confirmed_codes)
    hc_breakdown, total_hc = fetch_headcount(sheets, city)
    lease_begin, lease_exp = fetch_lease_dates(sheets, confirmed_codes)

    today = datetime.today().strftime('%-m/%-d/%Y')

    # Insert blank slide at position 0
    resp = slides.presentations().batchUpdate(
        presentationId=DECK_ID,
        body={"requests": [{
            "addSlide": {"insertionIndex": 0,
                         "slideLayoutReference": {"predefinedLayout": "BLANK"}}
        }]}
    ).execute()
    slide_id = resp['replies'][0]['addSlide']['objectId']

    requests = []
    _id = [0]
    def new_id(p='o'): _id[0] += 1; return f"{p}{_id[0]}"

    def textbox(l, t, w, h, text, bold=False, sz=9, color=BLACK,
                align='LEFT', italic=False):
        oid = new_id('t')
        requests += [
            {"createShape": {"objectId": oid, "shapeType": "TEXT_BOX",
                             "elementProperties": elem_props(slide_id, l, t, w, h)}},
            {"insertText": {"objectId": oid, "text": text}},
            {"updateTextStyle": {
                "objectId": oid,
                "style": {"bold": bold, "italic": italic,
                          "fontSize": {"magnitude": sz, "unit": "PT"},
                          "fontFamily": "Arial",
                          "foregroundColor": rgb(color)},
                "fields": "bold,italic,fontSize,fontFamily,foregroundColor"
            }},
            {"updateParagraphStyle": {
                "objectId": oid,
                "style": {"alignment": align},
                "fields": "alignment"
            }}
        ]

    def rect(l, t, w, h, fill=WHITE, bc=BORDER, bpt=0.75):
        oid = new_id('r')
        requests += [
            {"createShape": {"objectId": oid, "shapeType": "RECTANGLE",
                             "elementProperties": elem_props(slide_id, l, t, w, h)}},
            {"updateShapeProperties": {
                "objectId": oid,
                "shapeProperties": {
                    "shapeBackgroundFill": solid(fill),
                    "outline": {"outlineFill": solid(bc),
                                "weight": {"magnitude": int(bpt * PT), "unit": "EMU"}}
                },
                "fields": "shapeBackgroundFill,outline"
            }}
        ]

    # ── Building code header label ─────────────────────────────────────
    codes_str = ' & '.join(sorted(confirmed_codes))

    # ── Title ──────────────────────────────────────────────────────────
    textbox(0.30, 0.12, 7.50, 0.55,
            f"{city}, {country}", bold=True, sz=24, color=NAVY)

    # ── Date ───────────────────────────────────────────────────────────
    textbox(0.30, 6.90, 2.00, 0.30, today, sz=8, color=MGRAY)

    # ── Photo placeholders (rounded corners, 7% corner radius) ───────────
    for (l, t, w, h) in [(0.30, 0.75, 2.75, 2.20), (0.30, 3.10, 2.75, 2.75)]:
        oid = new_id('r')
        requests += [
            {"createShape": {"objectId": oid, "shapeType": "ROUND_RECTANGLE",
                             "elementProperties": elem_props(slide_id, l, t, w, h)}},
            {"updateShapeProperties": {
                "objectId": oid,
                "shapeProperties": {
                    "shapeBackgroundFill": solid(LGRAY),
                    "outline": {"outlineFill": solid(BORDER),
                                "weight": {"magnitude": int(0.75 * PT), "unit": "EMU"}},
                    "cornerRadius": {"magnitude": int(h * IN * 0.07), "unit": "EMU"}
                },
                "fields": "shapeBackgroundFill,outline,cornerRadius"
            }}
        ]
        textbox(l+.1, t+h/2-.15, w-.2, .30,
                "Add Photos Here", sz=9, color=MGRAY, align='CENTER', italic=True)

    # ── Current Portfolio box ──────────────────────────────────────────
    CL, CT, CW = 3.20, 0.72, 3.15
    rect(CL, CT, CW, 4.50)

    textbox(CL+.05, CT+.05, CW-.1, .28,
            f"Current Portfolio [{codes_str}]",
            bold=True, sz=9, color=TEAL, align='CENTER')

    # Stack building names, then lease dates
    bldg_lines = '\n'.join(current['building_names'])
    textbox(CL+.05, CT+.35, CW-.1, .55,
            bldg_lines, sz=8, color=BLACK, align='CENTER')

    lease_line_top = CT + .35 + min(len(current['building_names']) * .18, .55) + .05
    textbox(CL+.05, lease_line_top, CW-.1, .38,
            f"Lease Began: {lease_begin}\nLease Expiration: {lease_exp}",
            sz=8, color=BLACK, align='CENTER')

    # Metric cells
    cw3 = (CW - .1) / 3
    for i, (val, lbl) in enumerate([
        (str(current['floors']),              "Floors"),
        (str(current['cap_seats']),           "Cap Seats"),
        (f"{round(current['sqft']/1000)}k",   "sq ft"),
    ]):
        cx, cy = CL + .05 + i * cw3, CT + 1.15
        rect(cx, cy, cw3, .65, bc=BORDER)
        textbox(cx, cy+.04, cw3, .30, val, bold=True, sz=14, color=TEAL, align='CENTER')
        textbox(cx, cy+.38, cw3, .22, lbl, sz=7, color=BLACK, align='CENTER')

    me_str = "Yes" if current['has_me'] else "No"
    textbox(CL+.05, CT+1.85, CW-.1, .55,
            f"Occupancy Ratio {current['occupancy_ratio']}\n"
            f"M&E/Customer-facing space: {me_str}",
            sz=8, color=BLACK, align='CENTER')

    # ── Future State box ───────────────────────────────────────────────
    FL, FT, FW = 6.45, 0.72, 3.35
    rect(FL, FT, FW, 4.50)

    fs_code = future_state.get('building_code', codes_str)
    textbox(FL+.05, FT+.05, FW-.1, .28,
            f"Future State [{fs_code}]",
            bold=True, sz=9, color=MAGENTA, align='CENTER')

    fs_bldg = future_state.get('building_name',
                               current['building_names'][0] if current['building_names'] else '')
    textbox(FL+.05, FT+.35, FW-.1, .65,
            f"{fs_bldg}\n"
            f"{future_state.get('floors','TBD')}\n"
            f"Lease Expiration Date: {future_state.get('lease_exp','TBD')}",
            sz=8, color=BLACK, align='CENTER')

    fw3 = (FW - .1) / 3
    rsf_asf = f"{future_state.get('rsf','TBD')} / {future_state.get('asf','TBD')}"
    for i, (val, lbl) in enumerate([
        (str(future_state.get('floors', 'TBD')), "Floors"),
        (str(future_state.get('seats',  'TBD')), "Seats"),
        (rsf_asf,                                "RSF / ASF"),
    ]):
        cx, cy = FL + .05 + i * fw3, FT + 1.15
        rect(cx, cy, fw3, .65, bc=BORDER)
        textbox(cx, cy+.04, fw3, .30, val, bold=True, sz=12, color=MAGENTA, align='CENTER')
        textbox(cx, cy+.38, fw3, .22, lbl, sz=7, color=BLACK, align='CENTER')

    textbox(FL+.05, FT+1.85, FW-.1, .90,
            f"Lease Begins: {future_state.get('lease_begin','TBD')}\n"
            f"New Occupancy Ratio {future_state.get('occ_ratio','TBD')}\n"
            f"M&E/Customer-facing space: {future_state.get('me','TBD')}\n"
            f"Future Design: {future_state.get('design','TBD')}",
            sz=8, color=BLACK, align='CENTER')

    # ── Headcount box ──────────────────────────────────────────────────
    HL, HT, HW = 3.20, 5.35, 6.60
    rect(HL, HT, HW, 1.90)

    hc_month = datetime.today().strftime('%B %Y')
    textbox(HL+.05, HT+.05, HW-.1, .22,
            "Headcount by Function", bold=True, sz=9, color=TEAL, align='CENTER')
    textbox(HL+.05, HT+.28, HW-.1, .18,
            f"{total_hc} HC at {hc_month}", sz=8, color=BLACK, align='CENTER')

    hw2 = (HW - .1) / 2
    rect(HL+.05,       HT+.48, hw2, .22, fill=LGRAY)
    textbox(HL+.05,    HT+.50, hw2, .20, "BU/OU",
            bold=True, sz=8, color=TEAL, align='CENTER')
    rect(HL+.05+hw2,   HT+.48, hw2, .22, fill=LGRAY)
    textbox(HL+.05+hw2, HT+.50, hw2, .20, "% of Total",
            bold=True, sz=8, color=TEAL, align='CENTER')

    sorted_hc = sorted(hc_breakdown.items(), key=lambda x: -x[1])
    display = (sorted_hc[:7] + [("Other", sum(v for _, v in sorted_hc[7:]))]
               if len(sorted_hc) > 8 else sorted_hc)

    rh = 0.20
    for ri, (fn, pct) in enumerate(display):
        ry   = HT + .70 + ri * rh
        fill = LGRAY if ri % 2 else WHITE
        rect(HL+.05,       ry, hw2, rh, fill=fill, bpt=.25)
        textbox(HL+.07,    ry+.02, hw2-.04, rh-.04, fn, sz=7, color=BLACK, align='LEFT')
        rect(HL+.05+hw2,   ry, hw2, rh, fill=fill, bpt=.25)
        textbox(HL+.07+hw2, ry+.02, hw2-.04, rh-.04,
                f"{round(pct * 100)}%", sz=7, color=BLACK, align='CENTER')

    # ── Execute ────────────────────────────────────────────────────────
    slides.presentations().batchUpdate(
        presentationId=DECK_ID,
        body={"requests": requests}
    ).execute()

    url = f"https://docs.google.com/presentation/d/{DECK_ID}/edit"
    print(f"Done — slide inserted at position 0: {url}")
    return slide_id


# ── Orchestrator (Claude Code calls this) ─────────────────────────────

def run(city, creds=None):
    """
    Full interactive flow:
    1. Look up building codes for city
    2. Present to user and wait for confirmation
    3. Collect future state inputs
    4. Build slide
    """
    from google.auth import default
    if creds is None:
        creds, _ = default(scopes=SCOPES)

    sheets = build('sheets', 'v4', credentials=creds)

    # Step 1 — discover buildings
    buildings = get_buildings_for_city(sheets, city)

    if not buildings:
        print(f"No buildings found for '{city}'. Check spelling or try a nearby city name.")
        return

    # Step 2 — present to user for confirmation (Claude Code handles the dialog)
    print(f"\nI found the following building codes for {city}:\n")
    for code, d in sorted(buildings.items()):
        print(f"  {code} — {d['name']}")
    print("\nAre all of these correct? Let me know if any should be removed or added.")
    # Claude Code pauses here and waits for user confirmation before continuing

    # Step 3 & 4 are handled interactively in Claude Code based on user response


if __name__ == '__main__':
    run('San Francisco')
```

---

## How to invoke in Claude Code

```
Create a project brief slide for San Francisco.
```

Claude Code will:
1. Query the OccCap sheet and list all building codes for San Francisco
2. Ask you to confirm the list before proceeding
3. Ask for future state details in a single message
4. Build and insert the slide at position 0 of the deck

---

## Notes
- Deck ID and insertion index are hardcoded. Never ask the user for them.
- The template master already includes the Salesforce logo and background. Do not add them.
- The City column in OccCap is sparse — rows carry forward the last non-empty city value.
- Headcount is city-level, not per building. All confirmed building codes share one HC table.
- Dates in the Master File are Excel serial numbers. `serial_to_date()` handles conversion.
- Future state fields passed as `'TBD'` render as-is.
- Headcount functions below 0.5% are suppressed. Top 7 shown; remainder rolled into "Other".
- Auth: use `google.auth.default()` which picks up corp credentials in the Salesforce AI stack.
- Country is derived from OccCap data automatically — never ask the user for it.
- Always ask for the future building code separately — do not assume it matches the current code.
- Always duplicate the template slide (`SLIDES_API1948565382_0`) — never build from scratch or duplicate a city slide.
- Insert the new slide at position **1** (after the template), not position 0. The template must always stay at position 0.
- The future state building address is always TBD — never copy the current building address into it.
- The future state Floors metric cell must reflect what the user provided, not the current portfolio floor count.
- Photo placeholders are already on the template with rounded corners — do not delete/recreate them.

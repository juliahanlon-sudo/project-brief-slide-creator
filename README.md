# Project Brief Slide Creator

A Claude Code skill that automatically generates project brief slides for Salesforce real estate projects. This tool pulls data from Google Sheets (OccCap and Master File) and creates professionally formatted slides in the standard Salesforce design presentation deck.

## Overview

The Project Brief Slide Creator:
- Looks up building data by city from the OccCap database
- Fetches lease dates, capacity, and occupancy data
- Retrieves city-level headcount breakdown by function
- Generates a formatted slide with current portfolio and future state sections
- Inserts the slide at position 0 of the target presentation deck

## Features

- **Automatic Building Discovery**: Looks up all active building codes for a city
- **Portfolio Aggregation**: Combines data across multiple buildings in a city
- **Headcount Breakdown**: Shows top functions by percentage with automatic "Other" rollup
- **Lease Date Tracking**: Converts Excel serial dates to readable formats
- **Future State Planning**: Captures planned changes for the project
- **Salesforce Branding**: Uses official Salesforce color palette and design tokens
- **Smart Data Handling**: Handles sparse columns, missing values, and edge cases

## Usage

### As a Claude Code Skill

```
Create a project brief slide for San Francisco
```

Claude Code will:
1. Query the OccCap sheet and list all building codes for the city
2. Present the codes and ask for confirmation
3. Ask for future state details in a single prompt:
   - Future building code
   - Future floors/description
   - Future lease dates
   - Future seats
   - Future RSF and ASF
   - M&E / Customer-facing space
   - Future design standard
   - Future occupancy ratio
4. Build and insert the slide at position 1 of the deck

### As a Python Script

```python
from project_brief_slide import run

# Interactive mode
run('San Francisco')

# Programmatic mode
from project_brief_slide import build_slide, fetch_occcap, fetch_headcount, fetch_lease_dates

build_slide(
    creds=google_credentials,
    city='San Francisco',
    country='United States',
    confirmed_codes=['SFO01', 'SFO05'],
    future_state={
        'building_code': 'SFO06',
        'building_name': 'Salesforce Tower',
        'floors': 'L6 (Decom Floor 5)',
        'lease_begin': '1/1/2027',
        'lease_exp': '12/31/2035',
        'seats': '1200',
        'rsf': '24k',
        'asf': '20k',
        'me': 'Yes',
        'design': 'Salesforce Lite',
        'occ_ratio': '4.5:1'
    }
)
```

## Installation

### Prerequisites

- Python 3.9+
- Google Workspace account with access to:
  - Salesforce OccCap spreadsheet
  - Salesforce Master File spreadsheet
  - Target presentation deck
- Google API credentials with Sheets and Slides API access

### Setup

1. Clone the repository:
```bash
git clone https://github.com/juliahanlon-sudo/project-brief-slide-creator.git
cd project-brief-slide-creator
```

2. Install dependencies:
```bash
pip install google-auth google-auth-oauthlib google-api-python-client
```

3. Configure Google credentials:
   - Use `google.auth.default()` for corp credentials
   - Or provide credentials explicitly via the `creds` parameter

4. For Claude Code integration:
   - Copy `skill.md` to `~/.claude/commands/create_project_brief_slide.md`
   - The skill will be available in Claude Code

## Data Sources

### OccCap Sheet
- **Spreadsheet ID**: `1SOpzNs6yiMiKUBYliI8mMMER3Gw25g-72ixC5tL4n1I`
- **Tabs**: `OccCap`, `EmpDes`
- **Data**: Building names, floor counts, capacity seats, square footage, occupancy ratios, headcount

### Master File
- **Spreadsheet ID**: `1dL0VuToueY9ivM3BdHOiAOadZ9_FLzT7j3PAi5wDvwA`
- **Tab**: `Floor Level`
- **Data**: Lease begin dates, lease expiration dates (Excel serial format)

### Target Deck
- **Presentation ID**: `13EC2yHgRimfVmmNERfa6GJpX90rBfV7BX3e0iXDJjqU`
- **Template Slide**: Always at position 0, duplicated for new slides
- **Insertion Position**: Position 1 (template stays at position 0)

## Slide Layout

The generated slide includes:

```
┌──────────────────────────────────────────────────────────────────────┐
│  City, Country                                                        │
├──────────────┬────────────────────────────┬─────────────────────────┤
│              │  Current Portfolio         │  Future State           │
│  [Photo      │  Building name(s)          │  Building name          │
│   Placeholder│  Lease dates               │  Future floors          │
│   Top]       │                            │  Lease expiration       │
│              ├────────┬──────────┬────────┼──────┬────────┬─────────┤
│              │Floors  │Cap Seats │ Sq Ft  │Floors│ Seats  │RSF/ASF  │
├──────────────┼────────┴──────────┴────────┼──────┴────────┴─────────┤
│  [Photo      │  Occ Ratio / M&E / Design  │ Future details          │
│   Placeholder├────────────────────────────┴─────────────────────────┤
│   Bottom]    │  Headcount by Function                               │
│              │  [total] HC at [Month Year]                          │
│              ├────────────────────────────┬────────────────────────┤
│              │  BU/OU                     │  % of Total            │
├──────────────┴────────────────────────────┴────────────────────────┤
│  MM/DD/YYYY                                                          │
└──────────────────────────────────────────────────────────────────────┘
```

## Design Tokens

### Colors

- **Navy**: `#032940` - Titles and primary text
- **Teal**: `#00A3D6` - Current portfolio metrics
- **Magenta**: `#B00E8A` - Future state metrics
- **Light Gray**: `#F2F2F2` - Backgrounds and placeholders
- **Medium Gray**: `#999999` - Secondary text
- **Border**: `#CCCCCC` - Box borders

### Typography

- **Font**: Arial throughout
- **Title**: 24pt, bold, Navy
- **Section Headers**: 9pt, bold, Teal/Magenta
- **Metrics**: 12-14pt, bold, Teal/Magenta
- **Body Text**: 7-9pt, regular, Black
- **Date**: 8pt, Medium Gray

## API Reference

### Core Functions

#### `get_buildings_for_city(sheets, city)`
Returns a dictionary of building codes and names for the given city.

**Parameters:**
- `sheets`: Google Sheets API service instance
- `city`: City name (case-insensitive)

**Returns:**
```python
{
    'SFO01': {'name': 'Salesforce Tower San Francisco', 'sqft': 450000},
    'SFO05': {'name': 'Salesforce West', 'sqft': 120000}
}
```

#### `fetch_occcap(sheets, city, confirmed_codes)`
Aggregates OccCap data across all confirmed building codes.

**Parameters:**
- `sheets`: Google Sheets API service instance
- `city`: City name
- `confirmed_codes`: List of building codes (e.g., `['SFO01', 'SFO05']`)

**Returns:**
```python
{
    'building_names': ['Salesforce Tower San Francisco', 'Salesforce West'],
    'floors': 12,
    'cap_seats': 1500,
    'sqft': 570000,
    'occupancy_ratio': '4.2:1',
    'has_me': True
}
```

#### `fetch_headcount(sheets, city)`
Retrieves city-level headcount breakdown by function.

**Parameters:**
- `sheets`: Google Sheets API service instance
- `city`: City name

**Returns:**
```python
(
    {
        'Engineering': 0.36,
        'OU/Sales': 0.22,
        'Product': 0.14,
        'Customer Success': 0.12,
        'G&A/Other': 0.08,
        'Legal': 0.05,
        'Strategy': 0.03
    },
    2400  # total headcount
)
```

#### `fetch_lease_dates(sheets, confirmed_codes)`
Fetches lease dates for confirmed building codes.

**Parameters:**
- `sheets`: Google Sheets API service instance
- `confirmed_codes`: List of building codes

**Returns:**
```python
('1/1/2016', '12/31/2030')  # (earliest_begin, latest_expiry)
```

#### `build_slide(creds, city, country, confirmed_codes, future_state)`
Builds and inserts the project brief slide.

**Parameters:**
- `creds`: Google API credentials
- `city`: City name
- `country`: Country name
- `confirmed_codes`: List of building codes
- `future_state`: Dictionary with future state fields (see example above)

**Returns:**
- Slide ID of the newly created slide

## Data Handling

### Sparse Columns
The City column in OccCap is sparse (only populated at city boundaries). The tool carries forward the last non-empty city value row by row.

### Excel Serial Dates
Lease dates in the Master File are stored as Excel serial numbers. The tool converts them using:
```python
datetime(1899, 12, 30) + timedelta(days=serial_number)
```

### Headcount Rollup
Functions below 0.5% are suppressed. Top 7 functions are shown; the remainder are rolled into "Other".

### Multiple Buildings
When multiple building codes are confirmed for a city:
- Building names are stacked in the current portfolio section
- Metrics (floors, seats, sq ft) are aggregated across all buildings
- Lease dates show the earliest begin date and latest expiration date

## Troubleshooting

**No buildings found for city**:
- Check spelling (case-insensitive matching is used)
- Try nearby city name or building code directly
- Verify the OccCap sheet has data for that city

**Lease dates showing "TBD"**:
- Check that the Master File has lease data for the building codes
- Verify dates are stored as Excel serial numbers, not text

**Headcount missing**:
- Verify the city name matches exactly (case-insensitive) in the EmpDes tab
- Check that the city has headcount data in column C (index 2)

**Slide inserted at wrong position**:
- The template slide must always be at position 0
- New slides are inserted at position 1
- Use `updateSlidesPosition` after duplication

**Photo placeholders look wrong**:
- Do not delete/recreate the photo boxes
- The template already has rounded corners
- Photo boxes sit below the title at fixed positions

## Architecture

### Workflow

1. **Discovery**: Query OccCap to find building codes for city
2. **Confirmation**: Present codes to user, collect future state inputs
3. **Data Fetch**: Pull current portfolio data, headcount, lease dates
4. **Slide Generation**: Duplicate template, populate with data
5. **Insertion**: Move slide to position 1 in deck

### API Calls

- **Google Sheets API**: Read OccCap and Master File data
- **Google Slides API**: Duplicate template slide, insert shapes and text, update positions

### Design Pattern

The tool uses the **Google Slides API batch update pattern** to minimize API calls:
- All shape creation and text updates happen in a single `batchUpdate` request
- Reduces latency and rate limit concerns
- Ensures atomic updates (all or nothing)

## Examples

### Single Building City

```
Create a project brief slide for Sydney
```

Output:
- City: Sydney, Australia
- Building: Salesforce Sydney
- Current metrics aggregated from one building
- Future state as provided by user

### Multi-Building City

```
Create a project brief slide for San Francisco
```

Output:
- City: San Francisco, United States
- Buildings: Salesforce Tower, Salesforce West
- Current metrics aggregated across both buildings
- Lease dates show range (earliest begin, latest expiry)

## Contributing

This is an internal Salesforce tool. For questions or improvements, contact the Real Estate & Workplace Services team.

## License

Internal Salesforce tool

## Credits

Built for Salesforce Real Estate & Workplace Services using:
- Google Sheets API for data retrieval
- Google Slides API for slide generation
- Claude Code for skill orchestration

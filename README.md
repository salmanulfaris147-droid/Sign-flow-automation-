# SignFlow Automation

**SignFlow Automation** streamlines common signage and large-format printing tasks through one command-line interface.

It includes four practical utilities:

- **PDF preflight:** checks whether a PDF opens, reports page dimensions/rotation, flags unusually small pages and optionally exports a JSON report.
- **N-up imposition:** arranges multiple PDF pages on larger sheets, scaling each proportionally and centering it in its cell.
- **Material estimation:** estimates roll length and area for rectangular jobs, including a configurable waste allowance.
- **Job queue:** stores production jobs locally and lets an operator add, list and start the next queued job.

> SignFlow is an assistant for production preparation, not a replacement for a professional RIP or prepress operator. The current preflight is structural: it does not verify bleed, embedded fonts, overprint, spot colours, image resolution, ICC profiles or PDF/X compliance. Always inspect final output in your production workflow.

## Requirements

- Python 3.9+
- Windows, macOS or Linux

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/SignFlow-Automation.git
cd SignFlow-Automation

python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the project:

```bash
python -m pip install --upgrade pip
pip install -e .
```

## Quick start

Show available commands:

```bash
signflow --help
```

You can also run it without installing the command entry point:

```bash
python -m signflow --help
```

### 1. Preflight a PDF

```bash
signflow preflight "artwork.pdf"
```

Save a machine-readable report:

```bash
signflow preflight "artwork.pdf" --json "output/artwork-preflight.json"
```

The command returns exit code `0` when basic checks pass, `2` when it finds review items, and `1` when it cannot process the file.

### 2. Impose a PDF

Create a 2-column × 2-row layout on an A3-landscape-sized sheet:

```bash
signflow impose "artwork.pdf" --cols 2 --rows 2 --output "output/imposed.pdf"
```

Example with a 3 × 2 layout:

```bash
signflow impose "artwork.pdf" --cols 3 --rows 2 --margin 24 --gutter 14 -o "output/6-up.pdf"
```

Sheet width and height are PDF points (1 point = 1/72 inch). The defaults are approximately A3 landscape. This basic imposition does not add crop marks, registration marks, bleed or finishing marks.

### 3. Estimate roll material

Example: 500 pieces, each 300 mm wide × 450 mm long, on a 1,370 mm roll:

```bash
signflow estimate --width 300 --height 450 --quantity 500 --roll-width 1370 --gap 10 --waste-percent 12
```

The estimator places items across the roll width and calculates the required number of rows. If the item does not fit across the roll, try swapping width and height.

### 4. Manage the job queue

Add a job:

```bash
signflow queue add --customer "ABC Retail" --description "Shop front vinyl graphics" --quantity 2
```

List jobs:

```bash
signflow queue list
```

Start the oldest queued job:

```bash
signflow queue next
```

Queue data is stored locally at `~/.signflow/jobs.json`. It is not shared between computers and does not currently include user accounts or a network server.

## Project structure

```text
SignFlow-Automation/
├── signflow/
│   ├── __init__.py
│   ├── __main__.py
│   └── cli.py
├── .gitignore
├── LICENSE
├── README.md
└── pyproject.toml
```

## Development

Run the CLI from the repository root:

```bash
python -m signflow --help
```

Before using generated imposition files for a customer job, verify sheet size, orientation, scale, margins and finishing requirements in your RIP or PDF prepress software.

## Roadmap

Potential next steps for contributors:

- Bleed and trim-box checks
- Image effective-DPI checks
- Font and colour-space reporting
- Crop and registration marks
- Nesting and roll optimisation
- Job completion, priorities and CSV export
- Optional desktop/web dashboard

## Contributing

Issues and pull requests are welcome. Please include sample input details, expected behaviour and steps to reproduce bugs. Do not upload confidential customer artwork.

## License

Released under the MIT License. See [LICENSE](LICENSE).

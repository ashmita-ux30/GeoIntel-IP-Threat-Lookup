# GeoIntel-IP-Threat-Lookup
IP Address Geolocation and Threat Intelligence 
# GeoIntel – IP Threat Lookup

## 1. Project Overview
GeoIntel is a Python-based IP geolocation and threat lookup tool. It analyses IP addresses from log files, retrieves geographical and network information, and generates visual summaries and forensic reports.

## 2. Project Structure

```text
GeoIntel-IP-Threat-Lookup/
│
├── main.py
├── lookup.py
├── analysis.py
├── cache.json
├── requirements.txt
├── sample_logs.csv
├── results.csv
├── README.md
│
└── Output/
    ├── country.png
    ├── locations.png
    ├── timeline.png
    └── report.txt
```

## 3. File Description

| File | Purpose |
|---|---|
| `main.py` | Main menu and program execution |
| `lookup.py` | IP lookup and API integration |
| `analysis.py` | Log analysis and visualisation |
| `cache.json` | Stores cached IP lookup results |
| `sample_logs.csv` | Sample input log data |
| `results.csv` | Lookup results |
| `requirements.txt` | Required Python libraries |
| `Output/` | Generated charts and forensic report |

## 4. Requirements
- Python 3.x
- Internet connection for API lookups
- Required Python libraries listed in `requirements.txt`

## 5. Installation

Clone the repository:

```bash
git clone https://github.com/ashmita-ux30/GeoIntel-IP-Threat-Lookup.git
```

Open the project folder:

```bash
cd GeoIntel-IP-Threat-Lookup
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 6. Execution

Run the application:

```bash
python main.py
```

### Available Menu Options

| Option | Function |
|---|---|
| 1 | Load log file |
| 2 | Look up a single IP address |
| 3 | View country and network summary |
| 4 | Generate charts and forensic report |
| 5 | Verify evidence integrity |
| 0 | Exit application |

## 7. Output

The application generates:

- `country.png` – Country-wise analysis.
- `locations.png` – Geographical visualisation.
- `timeline.png` – Events over time.
- `report.txt` – Forensic analysis report.

All generated files are stored in the `Output/` directory.

## 8. Deployment

The project can be deployed on another computer by:

1. Installing Python 3.x.
2. Cloning the GitHub repository.
3. Installing dependencies using `requirements.txt`.
4. Running `python main.py`.

**Note:** An internet connection is required for live IP lookup services.

## 9. Limitations
- IP geolocation provides approximate locations.
- Results depend on external API availability.
- VPNs, proxies and shared IP addresses may affect accuracy.

## 10. Future Scope
- Integration with additional threat intelligence APIs.
- Improved geographical visualisation.
- Automated suspicious IP detection.
- Enhanced forensic reporting.

# TraceLine – Cross-Device Digital Forensics and Artifact Correlation

**TraceLine** is a cross-device digital forensics platform designed to reconstruct user activity by correlating digital artifacts from browser history, USB storage devices, and mobile communication records.

The platform brings together evidence from multiple sources into a unified chronological timeline, helping investigators identify suspicious activity patterns and potential data exfiltration windows.

It combines artifact extraction, timestamp normalization, cross-source event correlation, deleted-record gap detection, and interactive forensic visualization to provide a structured approach to digital investigations.

## Project Overview

Digital investigations often involve examining evidence scattered across different devices and operating systems. Individual artifacts may provide limited context, making it difficult to reconstruct the sequence of events.

TraceLine addresses this challenge by correlating browser, USB, and mobile artifacts into a unified investigation timeline.

The system analyzes user activity, identifies temporal relationships between events, detects potential evidence gaps, and generates forensic reports to support further investigation.

## Key Features

### 1. Browser Forensics
- Extracts browser history and browsing activity.
- Analyzes downloaded files and associated timestamps.
- Identifies cloud-storage access activity.
- Examines relationships between browsing and download events.

### 2. USB Device Forensics
- Analyzes Windows USBSTOR registry artifacts.
- Extracts USB device identification information.
- Reconstructs device connection activity.
- Correlates USB connection events with browser activity.

### 3. Mobile Forensics
- Processes SMS and call records.
- Extracts communication timestamps and associated metadata.
- Integrates mobile communication events into the unified investigation timeline.

### 4. Timestamp Normalization
The system handles different timestamp formats encountered in digital artifacts, including:

- Chrome timestamps (microseconds since January 1, 1601).
- Windows FILETIME timestamps.
- Unix timestamps.

These timestamps are normalized into a common representation to enable chronological event correlation across different evidence sources.

### 5. Cross-Device Timeline Reconstruction
- Combines browser, USB, and mobile events.
- Organizes extracted artifacts chronologically.
- Identifies temporal relationships between activities.
- Provides a consolidated view of potentially related events.

### 6. Deleted-Record Gap Detection
- Identifies gaps in sequential artifact identifiers.
- Flags potentially missing or deleted records.
- Uses record gaps as indicators for further forensic examination.

A missing identifier is treated as a potential evidence gap, not definitive proof of deletion.

### 7. Suspicious Activity and Exfiltration Analysis
- Correlates browser downloads, cloud-storage access, and USB device activity.
- Identifies suspicious sequences of events.
- Evaluates potential data-exfiltration windows using rule-based scoring.
- Assigns indicator scores to prioritize events for further investigation.

### 8. Interactive Forensic Visualization
- Interactive chronological timeline.
- Three-dimensional event visualization.
- Forensic event tables.
- Suspicious activity indicators.
- HTML-based investigation reports.

### 9. Command-Line Interface
TraceLine also provides a command-line interface for forensic analysis workflows, including artifact processing, correlation, verification, and report generation.

## System Architecture

TraceLine follows a modular architecture that processes artifacts from multiple evidence sources.

```text
       DIGITAL EVIDENCE SOURCES
                  |
       +----------+----------+
       |          |          |
     Browser     USB       Mobile
    Artifacts  Artifacts  Artifacts
       |          |          |
       v          v          v
   Browser      USB       Mobile
   Parser      Parser      Parser
       |          |          |
       +----------+----------+
                  |
                  v
        TIMESTAMP NORMALIZATION
                  |
                  v
        CROSS-SOURCE CORRELATION
                  |
          +-------+-------+
          |               |
          v               v
      Gap Detection   Activity Analysis
          |               |
          +-------+-------+
                  |
                  v
         SUSPICIOUS ACTIVITY
             SCORING
                  |
                  v
        FORENSIC VISUALIZATION
                  |
          +-------+-------+
          |               |
          v               v
      Interactive      HTML Forensic
       Timeline           Reports
```

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | JavaScript |
| Frontend | HTML, CSS, JavaScript |
| Visualization | Three.js |
| Data Processing | JavaScript-based artifact processing |
| Browser Artifacts | SQLite |
| Mobile Artifacts | SQLite |
| USB Forensics | Windows Registry artifacts |
| Application | Web-based interface and CLI |
| Version Control | Git, GitHub |

## Project Structure

```text
TraceLine/
│
├── src/
│   ├── app.js
│   ├── core.js
│   ├── three3d.js
│   ├── index.html
│   └── styles.css
│
├── cli/
│   └── traceline.js
│
├── data/
│   ├── browser_history.db
│   ├── usb_registry_export.txt
│   └── mobile_sms_calls.db
│
├── examples/
│
├── dist/
│   └── TraceLine.html
│
├── README.md
├── package.json
├── package-lock.json
├── build.js
└── build-cli.js
```

*The structure above is a suggested organization. Retain the actual filenames and folders from your project.*

## Forensic Analysis Workflow

1. **Evidence Collection:** Load browser history, USB registry exports, and mobile communication records.
2. **Artifact Extraction:** Parse relevant information from each evidence source.
3. **Timestamp Conversion:** Normalize timestamps into a common chronological format.
4. **Event Correlation:** Combine events from different devices to reconstruct user activity.
5. **Evidence Gap Analysis:** Identify missing record sequences and potentially deleted artifacts.
6. **Suspicious Activity Analysis:** Examine relationships between downloads, cloud-storage activity, and USB connections.
7. **Report Generation:** Present findings through interactive visualizations and forensic reports.

## Evaluation and Findings

The project was evaluated using controlled synthetic forensic datasets.

The documented evaluation includes:

| Artifact Category | Validation Result |
|---|---:|
| Browser visits | 100/100 matched |
| Browser downloads | 14/14 matched |
| USB device instances | 100/100 matched |
| SMS records | 100/100 matched |
| Call records | 100/100 matched |
| Deleted-ID gaps | 11 identified |

A suspected data-exfiltration window received an indicator score of **79/100** using the project's rule-based scoring mechanism.

These results represent validation against known synthetic test data and should not be interpreted as proof of real-world forensic accuracy.

## Limitations

- Analysis depends on the availability and integrity of the supplied forensic artifacts.
- Deleted-record gap detection identifies missing identifier sequences but cannot independently prove deletion.
- The exfiltration indicator score is rule-based and is not a calibrated probability.
- Temporal correlation alone cannot establish that a particular USB device received a downloaded file.
- Further validation using real-world forensic datasets is required.

## Future Enhancements

- Support for additional browser and operating-system artifacts.
- Expanded mobile device forensic analysis.
- Advanced cross-device correlation techniques.
- Improved anomaly detection and evidence prioritization.
- Additional forensic data formats and evidence sources.
- Enhanced investigation dashboards and reporting.
- Validation using larger real-world forensic datasets.

## Disclaimer

TraceLine is developed for academic, research, and cybersecurity investigation purposes. Its findings are intended to assist forensic examination and should be independently validated before being used as evidence in formal investigations.

## Project Contributors

**Team 16-3**

Developed as part of a collaborative cybersecurity and digital forensics project.

## Author

**M. Sai Meghana**

B.Tech – Computer Science and Engineering  
Amrita School of Computing, Bengaluru  
Amrita Vishwa Vidyapeetham

GitHub: [@meghana13-beep](https://github.com/meghana13-beep)

---

*TraceLine – Connecting digital evidence. Reconstructing activity. Supporting forensic investigations.*

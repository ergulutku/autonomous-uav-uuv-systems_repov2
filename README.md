# autonomous-uav-uuv-systems_repov2
# Autonomous UAV & UUV Systems

[![Status](https://img.shields.io/badge/status-documentation-blue)](#)
[![Domain](https://img.shields.io/badge/domain-AUV%20%7C%20UUV%20%7C%20UAV-0A66C2)](#)
[![Stack](https://img.shields.io/badge/stack-Python%20%7C%20OpenCV%20%7C%20C%2FC%2B%2B%20%7C%20Electron-informational)](#)

> Sanitized engineering repository documenting the architecture, hardware selection, perception pipeline, safety design, and verification records for **Poseidon's Wrath** (TEKNOFEST 2025 Unmanned Underwater Systems — Basic Category, Critical Design Report / KTR), alongside T3 KYS competition records.

---

## Quick Facts

| Field | Value |
| :--- | :--- |
| **Primary System** | Poseidon's Wrath (UUV / AUV) |
| **Competition** | TEKNOFEST 2025 — Unmanned Underwater Systems (*Temel Kategori*) |
| **Report Stage** | Critical Design Report (CDR / *Kritik Tasarım Raporu*) |
| **Application ID** | `3399155` |
| **Team ID** | `664741` |
| **Team Size** | 12 members (Advisor + Captain + Mechanical, Electronics, Software) |
| **T3 KYS Submission** | February 19, 2025 |

---

## Repository Contents

* **[`docs/architecture.md`](docs/architecture.md)** — Team structure, system block diagram, software stack, and obstacle/buoy algorithm flows.
* **[`docs/hardware-bom.md`](docs/hardware-bom.md)** — Mechanical fabrication, waterproofing, buoyancy trim, and electronics/communications bill of materials.
* **[`docs/testing-and-schedule.md`](docs/testing-and-schedule.md)** — Safety rules, test iterations, lessons learned, and the CDR project schedule.
* **[`examples/obstacle_zoning.py`](examples/obstacle_zoning.py)** — Sanitized Python/OpenCV reference implementing the contour-based horizontal zoning logic (`SOLDA ENGEL`, `SAGDA ENGEL`, `ORTADA ENGEL`).

---

## Competition Timeline (T3 KYS & Submissions)

| Date | Program / Category | Team Name | Status / Milestone |
| :--- | :--- | :--- | :--- |
| **Nov 20, 2022** | 2023 High School UAV (*Liseler Arası İHA*) | `ATALANTA` | Mission Video stage (Unsupported) |
| **Feb 10, 2024** | 2024 Smart Transportation (*Akıllı Ulaşım*) | `TURNA` | Eliminated stage |
| **Feb 19, 2025** | 2025 Unmanned Underwater Systems (*Temel Kategori*) | `Poseidon's Wrath` | CDR submitted (`3399155` / `664741`) |
| **Feb 2025 & Feb 2026** | TÜBİTAK High School UAV Competition | — | Project submissions recorded |

---

## Quick Start (Reference Vision Script)

```bash
pip install opencv-python numpy
python examples/obstacle_zoning.py

---

### 3. `docs/architecture.md`

```markdown
# System Architecture & Software Design

## 1. Team Organization
The **Poseidon's Wrath** team consists of **12 members** organized into three technical units:

* **Advisor (`K1`):** Technical oversight and guidance.
* **Team Captain (`K2`):** Cross-team coordination, schedule tracking, and integration.
* **Mechanical Unit (`K4` Lead + `K9`, `K10`):** SolidWorks 3D CAD modeling, material selection, manufacturing, and final assembly.
* **Electronics Unit (`K3` Lead + `K6`, `K7`, `K8`):** Component selection, sensors/actuators, power distribution, and circuit prototyping.
* **Software Unit (`K5` Lead + `K11`, `K12`):** Ground control UI, autonomous mission logic, computer vision, and tethered communication.

## 2. System Block Diagram

```text
[Raspberry Pi HQ Camera] ──► [Raspberry Pi] ◄──(Ethernet / Sublink Hi-com)──► [Ground Control Station]
                                   │
                                   ▼
[Degz D300 Depth/Temp Sensor] ──► [Degz Suibo 9-Axis Control Board] ──► [Degz Blu 30A ESCs] ──► [Degz Utras Thrusters]

---

### 4. `docs/hardware-bom.md`

```markdown
# Mechanical Design & Electronics BOM

## 1. Mechanical Structure & Sealing
* **CAD:** Modeled in **SolidWorks** with modular sub-assemblies and vertical alignment of Center of Gravity (CoG) and Center of Buoyancy (CoB).
* **Electronics Enclosures:** Acrylic (*pleksi*), laser-cut with CNC-finished edges for internal visibility and pressure resistance.
* **Structural Frame & End Caps:** Carbon fiber plates, waterjet-cut with diamond-stone edge smoothing.
* **Fasteners & Sealing:** Stainless steel bolts/screws, silicone/rubber O-rings, rubber gaskets, cable glands, and **IP68** connectors.
* **Buoyancy Trim:** Top-mounted closed-cell foam (*strofor*) blocks providing **positive buoyancy** so the vehicle surfaces if power is cut.

## 2. Electronics, Power & Communications

| Subsystem | Component | Selection Rationale |
| :--- | :--- | :--- |
| **Onboard Compute** | Raspberry Pi *(Jetson Nano planned if budget allows)* | Broad Python ecosystem, low power draw, low heat |
| **Camera** | Raspberry Pi HQ Camera | Clear underwater imaging, native Pi compatibility |
| **Control Board** | Degz Suibo (9-axis) | Integrated gyro, accelerometer, compass; subsea compatibility |
| **Thrusters** | Degz Utras | Impact-resistant housing and high efficiency |
| **ESCs** | Degz Blu 30A ESC | Direct compatibility with Degz Utras thrusters |
| **Depth / Temp Sensor** | Degz D300 | High measurement sensitivity |
| **Power Distribution** | Degz Hi-Base PDB | High current capacity, voltage/temp telemetry, remote cutoff |
| **Voltage Regulation** | Degz 5V / 12V Regulator | Stable rails at practical cost |
| **Comms Module** | Degz Sublink Hi-com | Compact high-speed Ethernet tether link |

# Safety, Testing & Project Schedule

## 1. Safety Measures
* Full insulation of electrical wiring and waterproof capsule sealing of all electronics.
* Removal of sharp edges/corners on the frame; pre-entry fastener checks.
* Physical **emergency power cutoff** button plus remote cutoff via the Degz Hi-Base PDB.
* Protective guards around thruster blades to prevent mechanical hazards.

## 2. Testing & Iteration Log
* **Iteration 1 (Initial AI Test):** Failed to detect obstacles or output valid coordinates.
* **Adjustment:** Added OpenCV pre-processing and custom dataset iterations to improve underwater contrast and detection.
* **Iteration 2 (Follow-up Test):** Successfully detected and classified a central obstacle (`ORTADA ENGEL`) on underwater test imagery.
* **Pending at CDR:** Full watertightness/pressure pool testing awaited remaining physical components.

## 3. CDR Project Schedule

| Activity | Jan | Feb | Mar | Apr | May | Jun | Jul |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Mechanical & electronic design | 🟧 | 🟧 | 🟧 | 🟧 | 🟧 | 🟧 | 🟧 |
| Preliminary Design Report (PDR) | 🟩 | 🟩 | 🟩 | | | | |
| Software & image processing | 🟩 | 🟩 | 🟩 | 🟩 | 🟩 | | |
| Critical Design Report (CDR) | 🟩 | 🟩 | 🟩 | 🟩 | 🟩 | | |
| Component manufacturing | | | | | 🟧 | 🟧 | 🟧 |
| Competition mission testing | | | | | 🟧 | 🟧 | 🟧 |

*(🟩 = completed/active through CDR; 🟧 = ongoing/planned)*

"""Sanitized reference matching the Poseidon's Wrath (2025 CDR) OpenCV zoning logic."""

import cv2
import numpy as np

MIN_AREA = 500


def detect_obstacle_zone(frame: np.ndarray, min_area: int = MIN_AREA) -> tuple[np.ndarray, list[str]]:
    """Detect contours and classify horizontal position into left, center, or right zones."""
    output = frame.copy()
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    blurred = cv2.GaussianBlur(gray, (5, 5), 0)
    edges = cv2.Canny(blurred, 50, 150)

    contours, _ = cv2.findContours(edges, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)
    width = frame.shape[1]
    detections: list[str] = []

    for contour in contours:
        if cv2.contourArea(contour) > min_area:
            cv2.drawContours(output, [contour], -1, (0, 255, 0), 2)
            x, y, w, h = cv2.boundingRect(contour)
            cv2.rectangle(output, (x, y), (x + w, y + h), (255, 0, 0), 2)

            center_x = x + w // 2
            if center_x < width // 3:
                direction = "SOLDA ENGEL"
            elif center_x > (2 * width) // 3:
                direction = "SAGDA ENGEL"
            else:
                direction = "ORTADA ENGEL"

            detections.append(direction)
            cv2.putText(output, direction, (x, max(y - 10, 20)), cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0, 0, 255), 2)

    return output, detections


if __name__ == "__main__":
    # Synthetic demo frame with a centered rectangle obstacle
    demo_frame = np.zeros((480, 640, 3), dtype=np.uint8)
    cv2.rectangle(demo_frame, (260, 180), (380, 320), (200, 200, 200), -1)

    annotated, results = detect_obstacle_zone(demo_frame)
    print("Detected zones:", results)

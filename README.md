Markdown

# WAR Emotion Reactivity & Washout Paradigm (fMRI)

An fMRI experimental protocol designed to evaluate emotional reactivity, subjective emotional valence dynamics (negative, neutral, and positive visual cues), and working-memory-based affective washout in scanner environments. The repository includes the main task paradigm, structural/resting scan helper scripts, BioPac TTL event triggering, and automated fMRI onset file extraction.

---

## 🔬 Experimental Architecture & Design

### 1. Main Task Flow (`WAR_main.py`)
Each session consists of **2 experimental runs** (`Run 1` and `Run 2`):
* **Initial Fixation:** $8\text{ s}$ baseline fixation cross triggered by the scanner synchronization pulse (`5`).
* **Block Randomization:** Each run presents 3 randomized emotional conditions: **Negative (`NEG`)**, **Neutral (`NEUT`)**, and **Positive (`POS`)**.
* **Block Sequence:**
  1. **Condition Cue:** Emotional slide preview ($4\text{ s}$) + Block introduction ($6\text{ s}$).
  2. **3 Sub-Blocks per Condition:**
     * **Image Presentation:** 4 randomized, non-repeating emotional images ($22\text{ s}$ total per sub-block, jittered $4.5\text{--}6.5\text{ s}$ per image)[cite: 7].
     * **Pre-Rating Rest:** Fixation cross ($3\text{ s}$)[cite: 7].
     * **Negative Emotional Rating:** Visual scale ($1\text{--}7$, $6\text{ s}$ max limit)[cite: 7].
     * **Positive Emotional Rating:** Visual scale ($1\text{--}7$, $6\text{ s}$ max limit)[cite: 7].
     * **Sub-block ITI:** Jittered fixation cross ($\sum = 12\text{ s}$ across sub-blocks)[cite: 7].
  3. **Affective Washout Task (Between Blocks 1→2 and 2→3):**
     * Pre-washout rest ($8\text{ s}$) + Washout prompt ($6\text{ s}$)[cite: 7].
     * 4 dot-counting cognitive distraction trials (Shape $\rightarrow$ Brief dot probe $[200\text{ ms}]$ $\rightarrow$ Shape memory delay $[2\text{ s}]$ $\rightarrow$ Dot estimation scale $[0\text{--}5, 4\text{ s}]$)[cite: 7].
     * Post-washout rest ($22\text{ s}$)[cite: 7].

---

## 🖥️ Additional Scan Helper Scripts

| Script | Purpose | Scan Duration | Trigger Code |
| :--- | :--- | :--- | :--- |
| **`training.py`** | Out-of-scanner / pre-run rating scale practice[cite: 7] | Self-paced | N/A |
| **`baseline.py`** | Resting-state fMRI baseline fixation run[cite: 7] | $8\text{ min } 12\text{ s}$ ($492\text{ s}$)[cite: 7] | `220`[cite: 7] |
| **`T1.py`** | Structural T1-weighted scan with fixation display[cite: 7] | $5\text{ min } 00\text{ s}$ ($300\text{ s}$)[cite: 7] | `221`[cite: 7] |
| **`DTI.py`** | Diffusion Tensor Imaging run (Fixation `'b'` vs. Movie `'c'`)[cite: 7] | $15\text{ min } 00\text{ s}$ ($900\text{ s}$)[cite: 7] | `222` / `223`[cite: 7] |

---

## 🎮 Hardware & Response Controls

* **Serial Communication:** Output to BioPac recording systems over `COM1` (115200 baud, 8-bit, reset handshake via `"RR"`)[cite: 7].
* **Scanner Pulse / Advance:** `'5'` (Keyboard trigger to start block runs)[cite: 7].
* **Scale Navigation:**
  * **Left / Decrease:** `'b'`[cite: 7]
  * **Right / Increase:** `'d'`[cite: 7]
  * **Confirm / Lock Answer:** `'c'`[cite: 7]
* **Emergency Abortion:** `'ESC'` (Gracefully closes displays and flushes current data buffers)[cite: 7].

---

## 🔌 BioPac Event Trigger Reference

```text
21  : Run Start Fixation
22  : Pre-Washout Rest
24  : Post-Washout Rest

30-40 : NEGATIVE Block (30: Cue, 31-34: Pics 1-4, 35: Rest, 36: Neg Rating, 37: Pos Rating, 38: ITI, 39-40: Lock Keys)
50-60 : NEUTRAL Block  (50: Cue, 51-54: Pics 1-4, 55: Rest, 56: Neg Rating, 57: Pos Rating, 58: ITI, 59-60: Lock Keys)
70-80 : POSITIVE Block (70: Cue, 71-74: Pics 1-4, 75: Rest, 76: Neg Rating, 77: Pos Rating, 78: ITI, 79-80: Lock Keys)

90-95 : WASHOUT Task   (90: ITI, 91: Shape, 92: Dot Probe, 93: Delay Shape, 94: Rating Scale, 95: Lock Key)
220   : Baseline Run Start
221   : T1 Sequence Start
222   : DTI Fixation Start
223   : DTI Video Start

(Full definitions mapped in serialHandler.py)[cite: 7]
🚀 Setup & Execution
1. Installation
Bash

# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

2. Running a Session
Bash

# Main experiment run (Runs 1 & 2)
python WAR_main.py

# Auxiliary scan runs (as required by scanning protocol)
python baseline.py
python T1.py
python DTI.py

📊 Output Data & Analysis Extraction

Output logs are automatically exported to ./data/[cite: 7]:

    WAR_LogFile_Subject_{ID}_Run_{Run}_{Timestamp}.csv: Millisecond-accurate event timestamps, BioPac codes, presented stimulus paths, and durations[cite: 7].

    WAR_ResultsFile_Subject_{ID}_Run_{Run}_{Timestamp}.csv: Participant scale ratings (Negative, Positive, and Washout dot-count accuracy)[cite: 7].

Generating fMRI Onset Timing Files

To extract 2-column event onset files (Time, Duration) for GLM modeling in SPM/FSL[cite: 7]:
Bash

python convertLogFileToEventsOnset.py <SUBJECT_ID> <RUN_NUM> <PATH_TO_LOG_CSV>

This exports single-image and block-level onsets for negative, negative-block, neutral, neutral-block, positive, positive-block, and rest conditions[cite: 7].

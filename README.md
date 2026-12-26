# Robot Planning & Fault Diagnosis: Neuro-Symbolic LLM + ASP Pipeline

A hybrid **Neuro-Symbolic AI** prototype for robot fault diagnosis that combines a **Large Language Model (LLM)** with **Answer Set Programming (ASP)** using **Clingo**.

Instead of relying only on an LLM, which can hallucinate and produce invalid plans or miss logical constraints, this system pairs formal, mathematical or **rule-based reasoning (Clingo)** with **natural-language explanation and inspection advice (Llama-3.1-8B-Instruct)**. The model runs locally on a single T4 GPU using 5-bit quantized GGUF weights via `llama.cpp`.  

---

## Why This Matters (Hybrid vs. LLM-Only)

In safety-critical autonomy, an LLM should not be the sole decision-maker because its output is not verified. This repository shows an example of the difference:

| Approach | Strength | Weakness | Role in This Project |
| :--- | :--- | :--- | :--- |
| **LLM only** (`Llama-3.1-8B-Instruct`) | Common-sense reasoning and readable output | Can give invalid action sequences and unsupported assumptions | Baseline comparison |
| **ASP solver** (`Clingo`) | Finds all minimal diagnoses under the given rules, in about **1–2 ms** on this small problem | Outputs logic predicates such as `active(packet_stuck)` | Computes the fault hypotheses consistent with the observations |
| **Hybrid (ASP + LLM)** | Rule-based diagnosis with readable explanations | Rules must be written in `.lp`, and LLM explanations still need checking | **Core pipeline:** Clingo diagnoses, then the LLM explains and suggests checks |

---

## Architecture & Workflow

```text
[ Executed Actions ] + [ Hand-Written Observations ]
                                |
                                v
             +--------------------------------------+
             |   Clingo (ASP Solver - rules.lp)     |
             |  - Encodes action rules and faults   |
             |  - Minimizes the number of faults    |
             |  - Finds all optimal diagnoses       |
             +------------------+-------------------+
                                | e.g. active(gripper_broken)
                                v
             +--------------------------------------+
             |  Meta-Llama-3.1-8B-Instruct (GGUF)   |
             |  - Q5_K_M on Tesla T4 GPU            |
             |  - Explains each diagnosis           |
             |  - Suggests verification checks      |
             +------------------+-------------------+
                                |
                                v
             [ Readable Fault Report & Checks ]
```

---

## The Problem

A robot starts at A. Packet 1 is at B, Packet 2 at E and Packet 3 at F.

Planned actions:

```text
move(B), pickup(1), move(C), move(E), release(1), pickup(2), move(C), move(B), release(2)
```

The robot reached B, but `pickup(1)` failed and Packet 1 stayed there.

---

## Results

Clingo finds three equally good single-fault diagnoses:

| Diagnosis | Suggested check (summarised from the LLM's reply) |
|---|---|
| `gripper_broken` | Inspect the gripper and test it with other payloads |
| `packet_stuck` | Look for obstructions and try moving the packet by hand |
| `packet_too_heavy` | Compare the packet's weight with the robot's specifications |

These are alternatives. The current observations cannot tell them apart. A fourth fault, `move_failed`, is ruled out because the robot was observed at B.

In the baseline run, the LLM alone gave an invalid plan and unsupported causes, such as another robot holding the packet. In the hybrid run, its explanation stayed with the three causes Clingo found. This is a single run of each with different prompts, not a benchmark.

## Requirements

- Google Colab with a GPU runtime (tested on a Tesla T4)
- Python 3.13
- `llama-cpp-python` 0.3.37 (CUDA 13.0 build)
- `huggingface_hub`, `diskcache`
- Clingo 5.8
- Model: [Meta-Llama-3.1-8B-Instruct-GGUF](https://huggingface.co/bartowski/Meta-Llama-3.1-8B-Instruct-GGUF), file `Meta-Llama-3.1-8B-Instruct-Q5_K_M.gguf` (about 5.7 GB)

## How to run

1. Open `Robot_Fault_DiagnosisLLM.ipynb` in Google Colab.
2. Select **Runtime > Change runtime type > T4 GPU**.
3. Run the cells from top to bottom. The model is downloaded on the first run.
4. Allow Google Drive access when asked. The baseline response is saved as `diagnosis.txt`.

To run only the diagnosis step, with `rules.lp` saved and Clingo installed:

```bash
clingo rules.lp 0 --opt-mode=optN --quiet=1
```

## Limitations

- One robot and one failed action.
- Only the steps up to the failed pickup are modelled.
- The robot can move directly between any two locations.
- Observations are assumed to be correct.
- All faults are equally likely.
- The system diagnoses a failure. It does not generate or repair plans.
- LLM explanations can vary and should be checked against Clingo's output.

## Future work

- Generate the ASP facts automatically from the plan and observations.
- Add observations that separate the three diagnoses.
- Weight faults by how likely they are.
- Support several robots that share observations.
- Add planning, so the robot can recover after a failure.

## Licence note

Use of the model is subject to Meta's Llama 3.1 Community License.

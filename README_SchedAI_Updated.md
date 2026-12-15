# SchedAI

**SchedAI: AI-Driven Adaptive CPU Scheduling with Hardware-Assisted Context Switching**

Bahria University Islamabad (H-11 Campus)  
Department of Computer Science | CSL 327 – Computer Architecture Lab  
Instructor: Mr. Ihtisham Ullah | Semester: Fall 2026

**Project members:** Deena Fatima and Laiba Rashid  
**Hardware implementation:** Logisim Evolution only  
**CPUSim:** Not implemented.

## 1. Project overview

SchedAI combines an AI-assisted CPU scheduling study with a Logisim Evolution processor demonstration. The scheduling work studies CPU-burst prediction and compares classic scheduling algorithms using Alibaba Cluster Trace 2017-derived workload episodes. The hardware work models an 8-bit datapath, a compact 16-bit instruction set, RAM access, and a timer interrupt request.

The timer interrupt circuit has been manually tested. The complete context save/restore controller is a planned project feature and remains pending implementation and end-to-end verification. Do not mark context switching as completed until the save, restore and resumed-execution tests pass.

## 2. Hardware architecture

- 16-bit instruction word: opcode[15:12], ra[11:9], rb[8:6], imm8[7:0].
- 8-bit data path and 8-bit program counter.
- Eight 8-bit general-purpose registers: R0–R7.
- ALU operations: ADD, SUB, AND, OR, XOR.
- 4:1 write-back MUX: immediate, ALU result, RAM output, manual/test source.
- RAM address from imm8; RAM Data In from Read_Data_A; STORE enable from decoder Y2.
- Timer_IRQ: 8-bit down-counter, zero comparator, Pending latch, IRQ output and TIMER_ACK.
- Planned Context_Controller and context storage for R0–R7 and PC.

## 3. Instruction set

| Opcode | Instruction | Operation |
|---|---|---|
| 0 | LDI | R[ra] ← imm8 |
| 1 | LOAD | R[ra] ← RAM[imm8] |
| 2 | STORE | RAM[imm8] ← R[ra] |
| 3 | ADD | R[ra] ← R[ra] + R[rb] |
| 4 | SUB | R[ra] ← R[ra] − R[rb] |
| 5 | CMP | Subtract for flags; no register write |
| 6 | AND | R[ra] ← R[ra] AND R[rb] |
| 7 | OR | R[ra] ← R[ra] OR R[rb] |
| 8 | JMP | Unconditional jump |
| 9 | BEQ | Branch if Z=1 |
| A | BLT | Branch if N XOR V=1 |
| B | HALT | Halt/hold |
| C–F | NOP | No operation |

**Encoding note:** imm8 overlaps bits [7:6] of rb, as defined for this project.

## 4. Important control equations

- `Reg_Write = Y0 OR Y1 OR Y3 OR Y4 OR Y6 OR Y7`
- `SUB_MODE = Y4 OR Y5`
- `ALU_Op[2] = 0`
- `ALU_Op[1] = Y6 OR Y7`
- `ALU_Op[0] = Y4 OR Y5 OR Y7`
- `IRQ_TAKE = Pending AND IRQ_ENABLE AND (STEP=0) AND NOT(CTX_ACTIVE)`
- `IR_WE_EFFECTIVE = IR_WE AND NOT(IRQ_TAKE OR CTX_ACTIVE)`
- `PC_INC_EFFECTIVE = PC_INC AND NOT(IRQ_TAKE OR CTX_ACTIVE)`
- `CTX_ACTIVE_NEXT = (IRQ_TAKE OR CTX_ACTIVE) AND NOT(CTX_DONE)`
- `BEQ_taken = Z`; `BLT_taken = N XOR V`

## 5. Timer operation

Inputs include CLK, RESET, TIMER_ENABLE, TIMER_RELOAD[7:0], TIMER_ACK and TIMER_LOAD. TIMER_LOAD selects the reload value through the timer MUX; TIMER_ENABLE controls counting; TIMER_ACK clears the latched request.

Observed manual test:
1. Set TIMER_RELOAD=3 and load the timer.
2. Deassert TIMER_LOAD and enable countdown.
3. Observe 3 → 2 → 1 → 0.
4. At zero, Pending=1 and IRQ=1.
5. Assert TIMER_ACK and apply the clock edge.
6. Pending=0 and IRQ=0.

## 6. Verified Logisim tests

| Test | Observation | Status |
|---|---|---|
| LDI, IR=0x0203 | Immediate write-data observed as 3 | Passed |
| ADD, operands 5 and 3, IR=0x3440 | ALU and write-back result observed as 8 | Passed |
| Timer countdown | 3 → 2 → 1 → 0 | Passed |
| Timer expiration | Pending=1 and IRQ=1 at zero | Passed |
| Timer acknowledgement | Pending and IRQ clear after ACK and clock edge | Passed |

Manual component checks were also made on register-bank read/write selection, decoder outputs, MUX selection and RAM interface wiring. Full program-level coverage of all instructions has not yet been established.

## 7. Context switching – planned and pending

The intended context includes R0–R7 (8 bits each) and PC (8 bits). Context_Index selects which state item is transferred. Context_Data_In and Context_Data_Out are 8-bit transfer paths. CTX_ACTIVE indicates that the context controller owns the datapath; CTX_DONE indicates completion.

Planned sequence:
1. Timer expiration sets Pending/IRQ.
2. CPU accepts the interrupt at Step 0 when enabled and not already switching.
3. Suppress normal IR write and PC increment.
4. Save the outgoing PC and R0–R7 into context storage.
5. Select the incoming process context.
6. Restore R0–R7 and the saved PC.
7. Assert CTX_DONE, leave context activity and resume normal execution.

**Status:** Context_Controller FSM, context storage, full save/restore and process-resumption test are pending. The dedicated PC context-restore path must not be blocked by CTX_ACTIVE.

## 8. AI scheduling study

The cleaned Alibaba instance dataset contained 10,253,784 rows and 19 columns. The episode selection produced 102 episodes of 500 processes each (51,000 processes). Eight algorithms were compared: FCFS, SJF, SRTF, RR(q=2), non-preemptive Priority, preemptive Priority, MLQ and MLFQ.

Recorded metrics:
- `TAT = Completion Time − Arrival Time`
- `WT = TAT − CPU Burst Time` (single CPU-burst simulation)
- `RT = First CPU Start Time − Arrival Time`
- `Average(X) = ΣXᵢ / n`

Recorded instance-level chronological model result: MAE=23.0314, RMSE=56.0967, R²=0.6324. Task-level Random Forest results were weaker (MAE 17.833, R² 0.0428; engineered version MAE 17.754, R² 0.0431). Report these limitations accurately.

## 9. Remaining work

- [ ] Complete Context_Controller finite-state machine.
- [ ] Implement context storage and sequential save of R0–R7 and PC.
- [ ] Implement restore of incoming R0–R7 and PC.
- [ ] Integrate IRQ_TAKE and effective fetch controls.
- [ ] Test process A → interrupt → save A → restore B → resume B.
- [ ] Test context restoration of A and verify correct continuation.
- [ ] Complete LOAD/STORE, SUB/CMP/flags, bitwise, branch and HALT program tests.
- [ ] Capture original Logisim screenshots for the final report.
- [ ] Add final circuit files and repository URL.

## 10. Suggested repository layout

```text
SchedAI/
├── README.md
├── report/
│   ├── SchedAI_Complete_Project_Report.pdf
│   └── SchedAI_Complete_Project_Report.docx
├── presentation/
│   └── SchedAI_Project_Presentation.pptx
├── logisim/
│   ├── CPU_Core.circ
│   └── [other Logisim subcircuits]
├── notebooks/
│   └── [data preparation, ML and scheduling notebooks]
├── results/
│   └── [episode comparison and model metrics]
└── evidence/
    └── [screenshots of completed tests]
```

## 11. Reproducibility and submission notes

Open the final `.circ` project in Logisim Evolution. Use a consistent reset and clock procedure, record the input values for each test, and save screenshots showing both the stimulus and output. Do not upload raw trace data unless permitted by its terms; provide the source citation and preprocessing instructions instead.

This README reflects the development status known at report preparation. Update the pending items only after the corresponding hardware behaviour has been implemented and verified.

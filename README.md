# ATM Controller: RTL Design and Verification in Verilog

The control core of a bank ATM designed as a finite state machine in Verilog and verified with a SystemVerilog testbench, assertions and functional coverage against a C++ reference model. The project follows the front-end ASIC flow: specification, RTL design, verification plan, simulation and coverage closure.

| | |
|---|---|
| Course | CSE312 Electronic Design Automation, Ain Shams University |
| Term | Fall 2023 |
| Stack | Verilog, SystemVerilog (assertions and coverage), QuestaSim / ModelSim, C++ |
| Type | Team project, 7 members |

## Design

A finite state machine with 16 encoded states (15 reachable) handles the whole session:

| State | Purpose |
|---|---|
| Waiting, Language choice | Card inserted, language selected |
| Request PIN, Authorization | PIN entry and check against the account database |
| Main menu | Operation selection (deposit, withdraw, balance, transfer, exit) |
| Deposit, Withdraw, Transfer | Transaction handling with balance checks |
| Change balance, Check balance | Update and validate account balances |
| Money out, Receipt, Success, Clear, Exit | Completion, receipt and session reset |

Accounts (12-bit account numbers, PINs and balances) are loaded from `atm_database.txt`. The module outputs the updated balance of the active account and of the transfer destination.

## Verification

- **Testbench (`atm_test_new.sv`).** Clock generation, design instantiation and directed and randomised test cases for every operation, including wrong PINs, insufficient balance and invalid destination accounts.
- **Assertions.** For example: a wrong PIN can never reach the main menu, a zero deposit or withdrawal can never change the balance, and a transfer can never complete without a valid destination.
- **Coverage.** Collected in QuestaSim ([Coverage Report.txt](Verilog%20Code/Coverage%20Report.txt)):

  | Metric | Coverage |
  |---|---|
  | FSM states | 100% (15 of 15) |
  | Statements | 88.7% |
  | Branches | 86.7% |
  | Toggles | 75.3% |
  | FSM transitions | 59.5% |
- **Reference model.** A C++ model of the same behaviour (`Reference Model/main.cpp`) produces the expected outputs, which are compared with the RTL simulation.

## Run

RTL simulation with QuestaSim / ModelSim:

```sh
cd "Verilog Code"
vlog atm.v atm_test_new.sv
vsim -c -coverage work.ATM_test -do "run -all; coverage report; quit"
```

Reference model:

```sh
cd "Reference Model"
g++ -std=c++17 -o atm main.cpp && ./atm      # writes outputs_cpp.txt
```

## Repository structure

```
Verilog Code/        atm.v (RTL), atm_test_new.sv (testbench), account database, coverage report, simulation output
Reference Model/     C++ reference model, CSV database and its outputs
Project (1) Report.pdf   design document (state diagram, state descriptions) and verification plan
docs/                course project specification
```

## Documentation

- [Design and verification report](Project%20%281%29%20Report.pdf)
- [Project specification](docs/project-specification.pdf)

## Team

Ahmed Ehab El-Baramony, Ahmed Mohamed Mostafa, Hesham El-Afandi, Omar Tamer, Fatma Ayman, Nancy Amr, Youssef Habil.

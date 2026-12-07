# R.KRITHIK-26000084-EXP1
### EXPERIMENT 1
### MINIMIZATION AND IMPLEMENTATION OF BOOLEAN FUNCTION

## Aim
To minimize and implement a Boolean function using logic gates and verify the functionality using Synopsys VCS and DVE.

## Software Required
* Synopsys VCS
* Synopsys DVE
* Linux Terminal
* Verilog HDL

## Boolean Function
Consider the Boolean function:
**F(A,B) = Σm(0, 1, 3)**

The minimized Boolean expression is:
**F = A' + B**

The function is implemented using Verilog HDL.

## Files Used

| File | Description |
| :--- | :--- |
| `fun.v` | Verilog design file |
| `tb.v` | Verilog testbench |
| `fun.vcd` | VCD waveform dump generated during simulation |

## Verilog Program
```verilog
module fun (
    input A, B,
    output F
);
    assign F = (~A) | B;
endmodule
```

## TestBench Program
```verilog
module tb;
    reg A, B;
    wire F;

    fun uut (
        .A(A),
        .B(B),
        .F(F)
    );

    initial begin
        $dumpfile("fun.vcd");
        $dumpvars(0, tb);
        $monitor("Time=%0t A=%b B=%b | F=%b", $time, A, B, F);

        A = 0; B = 0; #10;
        A = 0; B = 1; #10;
        A = 1; B = 0; #10;
        A = 1; B = 1; #10;
        #10 $finish;
    end
endmodule
```

## Truth Table
<img width="565" height="210" alt="{95375A2B-3324-4B8C-82E1-58EDE4F779B0}" src="https://github.com/user-attachments/assets/f0d5ee3c-afca-4e89-8961-05a76c9acec3" />


## Simulation Procedure

**STEP 1 – Open Terminal**
Open a terminal in the experiment folder.

**STEP 2 – Load Synopsys Environment**
```bash
source /synopsys/start.sh
```

**STEP 3 – Compile Using VCS**
```bash
vcs fun.v tb.v -full64
```
If compilation is successful, VCS generates the simulation executable: `simv`

**STEP 4 – Run Simulation**
```bash
./simv
```
The terminal displays the input combinations and corresponding output `F`. A VCD waveform file is also generated: `fun.vcd`

**STEP 5 – Open DVE**
```bash
dve -full64 &
```
A DVE environment will open.

## DVE Waveform Verification
In DVE:
1. Open the testbench hierarchy (`tb`).
2. Locate the signals:
   * `A`
   * `B`
   * `F`
3. Add the signals to the waveform window.
4. Run/inspect the waveform.
5. Verify that `F = 0` only when `A = 1` and `B = 0`.
6. Verify that `F = 1` for all other input combinations (`00`, `01`, and `11`).

The waveform should agree with the truth table.
<img width="555" height="146" alt="Screenshot 2026-11-02 090742" src="https://github.com/user-attachments/assets/54225c93-f0a4-4d10-b069-a61283a3ecc5" />


## Expected Result
The Boolean function \(F(A,B) = \Sigma m(0, 1, 3)\) was minimized to \(F = A' + B\) and successfully implemented using Verilog HDL.

## OUTPUT
<img width="1840" height="980" alt="Screenshot 2026-11-02 090547" src="https://github.com/user-attachments/assets/256e3002-5983-44f9-ad6a-3f457630285a" />


The design was compiled and simulated using Synopsys VCS, and the functionality was verified using DVE waveform analysis.

## Viva-Voce Questions
1. What is Boolean function minimization?
2. What is a minterm?
3. What is a Karnaugh map?
4. Why is Boolean minimization required?
5. What are universal gates?
6. What is the difference between SOP and POS?
7. What is the purpose of a Verilog testbench?
8. Why is a VCD file generated?
9. What is the purpose of `./simv`?
10. What is the purpose of DVE?
11. What is the difference between simulation and synthesis?
12. What is the purpose of `$dumpfile`?
13. What is the purpose of `$dumpvars`?

## Result
Thus, the Boolean function was minimized, implemented using Verilog HDL, successfully simulated using Synopsys VCS, and verified using Synopsys DVE.

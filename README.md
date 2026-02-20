// --- 4-Digit Lock Design (lock.v) ---
module lock4digit (
    input clk, rst,
    input [3:0] in_digit, // 4-bit input per digit
    input enter,
    output reg unlocked
);
    parameter PASS1 = 4'd1, PASS2 = 4'd2, PASS3 = 4'd3, PASS4 = 4'd4;
    reg [2:0] state, next_state;
    // FSM states...
    // State logic to check digits sequentially
endmodule

// --- Testbench (lock_tb.v) ---
module lock_tb;
    reg clk, rst, enter;
    reg [3:0] in_digit;
    wire unlocked;

    lock4digit uut (.clk(clk), .rst(rst), .in_digit(in_digit), .enter(enter), .unlocked(unlocked));

    always #5 clk = ~clk; // 10ns clock

    initial begin
        clk = 0; rst = 1; enter = 0; in_digit = 0;
        #15 rst = 0; // Release reset

        // Enter correct sequence: 1, 2, 3, 4
        #10 in_digit = 4'd1; enter = 1; #10 enter = 0;
        #10 in_digit = 4'd2; enter = 1; #10 enter = 0;
        #10 in_digit = 4'd3; enter = 1; #10 enter = 0;
        #10 in_digit = 4'd4; enter = 1; #10 enter = 0;

        #20 $finish;
    end
endmodule

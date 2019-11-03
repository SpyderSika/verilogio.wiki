Welcome to the verilogio wiki!


example:

if input this .v file:

module test(
input clk;
input reset_b;

input a;
input [3:0] b; // bbb

output add;
);

endmodule

result is:<p>
//test<p>
//         ################<p>
//clk    ->#              #<p>
//reset_b->#              #<p>
//a      ->#              #<p>
//b[3:0] =>#              #<p>
//         #              #=>add<p>
//         ################<p>

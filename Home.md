Welcome to the verilogio wiki!


example:

if input this .v file:
```c
module test(
input clk;
input reset_b;

input a;
input [3:0] b; // bbb

output add;
);

endmodule
```

result is:<p>
```c
//test
//         ################
//clk    ->#              #
//reset_b->#              #
//a      ->#              #
//b[3:0] =>#              #
//         #              #->add
//         ################
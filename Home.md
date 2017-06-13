Welcome to the TCP wiki!

Global IP-ID Counter: https://www.cs.purdue.edu/homes/ribeirob/pdf/Chen04_IPID.pdf
    
The IPID field and the generation of IPID values,  and then classify
previous measurement work, as well as our current efforts, into three categories based on their use of the
IPID field.
The 16-bit IPID field carries a copy of the current value of a counter in a host’s IP stack. Many commer-
cial operating systems (including various versions of Windows and Linux versions 2.2 and earlier) imple-
ment this counter as a global counter.  That is, the host maintains a
single IPID counter that is incremented(modulo2  16) whenever a new IP packet is generated and sent. Other operating systems implement the IPID counter as a per-flow counter (as is done in the current version of Linux),  as a random number,  or as a constant, e.g., with a value of 0 ([1]).


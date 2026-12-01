# Veryl Advent of FPGA

Trying to solve the Advent of code FPGA using the Veryl language.

## Day 1: Dusty Shed

This day involves counting the number of occurence of a number from a long list.
Then, the 3 most (and least in p2) frequent numbers must be found and multiplied together.

Initially I wasn't sure I understood the problem correctly so I tried to use Excel to check an answer quickly. Luckily, there is a function that returns the most frequent number(s), you can run it again after striping the previous number for the list and voilà.

Now for the FPGA design part, there are several steps:
* Input: the list would come by UART as ASCII characters, so some parsing will be required, UART has already been coded before. Those numbers will be sent to a FIFO for later processing.
* Counting: a memory is created with an address bus big enough to fit the biggest number of the list, each time a number comes, we increment its address.
* Sorting-ich: My first idea was to sort the count list and to keep the address association, but that would be inefficient as we only need the 3 extremums. Instead, the memory is read from start to finish, if the current address contains a number that is greater than the currently saved extremums, the address is inserted in the extremums vectors.
* Result: We should get a list of 6 numbers, the 3 min and 3 max, we just need to compute the result of their multiplication.
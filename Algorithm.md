## Compression;
1. Read line of input file
1. Compute the delta between time and reptime
1. Check each field; If the value is same as previous line, then remove
1. Out put the line data using same order except using delta value for reptime field.
## Decompression
1. Read line of input file
1. Check each field; If the value is missing, the assign to that value of previous line
1. Compute the reptime  by adding time value and delta value
1. Output the line data using same order.


# Practice paired implementation with a tiny kata

## Agree on an example

Ask the driver and navigator to write the expected result for compressing aaabbc independently.

Use a3b2c1 as the first shared example. Clarify that even a single occurrence gets a count.

## Choose an empty input contract

Have the navigator propose the smallest input while the driver sketches the return type.

An empty string produces an empty string. Add that example before accessing the first character.

## Separate runs from totals

Try abba before implementing a frequency table.

Expect a1b2a1. The two runs of a must stay separate, which rules out a global histogram.

## Swap roles at a boundary

Hand the keyboard over after the first change of character works. Ask the new driver to trace aaaa.

Expect a4. If there is no output, the implementation only emits on changes and needs a final flush.

## Review long counts together

Run a case with twelve consecutive x characters. Have each partner identify where the count becomes text.

Expect x12. Record whether the format needs decoding before accepting digits as input.

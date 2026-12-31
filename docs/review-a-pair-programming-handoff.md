# Review a pair programming handoff

## State the last green example

Before switching drivers write one passing input and output in a shared note.

The incoming driver should reproduce that result from the same revision before changing anything.

## Capture the smallest failing case

Reduce a failing example together until removing one more character changes the failure.

Keep the expected value and actual value beside that input so the next driver can check the same boundary.

## Trace one state transition

The navigator records the current symbol and count before a symbol changes. The driver predicts both values afterward.

Confirm the old count is emitted before the next run starts at one.

## Review the staged patch

Run `git diff --cached` together and explain each hunk in terms of a tested case.

Move unrelated experiments out of the proposed change. Both partners should know what will be committed.

## Record remaining decisions

Write one unresolved question and name the example it affects before ending the session.

For example, literal digits make a count ambiguous. Leave that question open unless the pair agreed on an encoding.

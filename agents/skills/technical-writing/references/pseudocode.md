# Pseudocode conventions

State the question the block answers. Write the actions in the reader’s language with names from the problem domain. Keep the control keywords in uppercase so the reader can scan the flow in any language.

Put the block in a plain-text code fence. Write one action per line in execution order. Indent each nested body and align its closing keyword with its opening keyword. Show each decision and loop that determines the result. A named call can stand for an established operation when its internals are outside the question.

| To express | Use |
| --- | --- |
| A sequence | Write actions on successive lines. Start with a verb such as `READ`, `SET`, `COMPUTE`, or `DISPLAY`. |
| A decision | Open with `IF condition THEN` and close with `ENDIF`. Add `ELSE` when the other branch has an action. |
| Several mutually exclusive cases | Use `CASE value OF`, label each alternative, and close with `ENDCASE`. Add `OTHERS` if the logic specifies a default. |
| A loop over known items or bounds | Use `FOR each item in collection` or state the range. Close with `ENDFOR`. Name the items the reader recognizes. |
| A loop that may run zero times | Use `WHILE condition` and `ENDWHILE`. Test before each iteration. |
| A loop that must run at least once | Use `REPEAT` and `UNTIL condition`. Stop when the condition becomes true. |
| A call | Use `CALL operation`. Add `with` for inputs and `RETURNING` for a result the next steps use. |
| Exception handling | Put the normal steps after `BEGIN`. Under `EXCEPTION`, give each handled failure a `WHEN` branch. Close with `END`. |

For example, how much does a customer owe on overdue invoices?

```text
SET reminder total to zero
FOR each unpaid invoice for this customer
    IF the due date is before today THEN
        ADD the outstanding balance to the reminder total
    ENDIF
ENDFOR
DISPLAY the reminder total
```

An invoice due today contributes nothing. This boundary case lets the reader check the meaning of “before” without a line-by-line recap.

Conventions adapted from the [Cal Poly Pseudocode Standard](https://users.csc.calpoly.edu/~jdalbey/SWE/pdl_std.html).

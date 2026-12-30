# Review one rule before compiling a pack

Use this page as a tiny synthetic conversation. A book club has settled on
one rule but has not chosen a day to meet:

```text
User: The blue notebook was left on the table.
Assistant: Must: Return borrowed books before borrowing another.
User: Prefer: Meet on Thursday afternoons.
```

The first line is ordinary chat. The other two lines are candidates, not
approved knowledge. We will publish neither the notebook detail nor the
meeting preference to the local pack.

## 1. Ingest and inspect

Run the blocks in order in the same Bash or Zsh session, from the repository
root with Python 3 installed. A fresh temporary directory keeps the workspace
and the compiled pack separate from tracked files.

```bash
demo="$(mktemp -d)"
python3 -m mindpack_kit init-ontology --out "$demo/club" --pack-id mindpack.club --title "Book club"
python3 -m mindpack_kit ingest-conversation docs/review-one-rule.md --ontology "$demo/club" --source-id club-demo
python3 -c '
import json, sys
for line in sys.stdin:
    row = json.loads(line)
    print(row["id"], row["rule_type"], row["statement"])
' < "$demo/club/review/pending.jsonl"
```

Look for exactly two rows: a `must` about returning books and a `prefer`
about Thursday. Stop if anything else appears. The CLI scans the entire
Markdown file for tagged lines, not just its code fences.

## 2. Approve only the return rule

After checking the two statements, run this block. It selects by the exact
reviewed text and rule type, not by line number. The single-item unpack
stops if the selection is missing or ambiguous.

```bash
candidate="$(python3 -c '
import json, sys
rows = (json.loads(line) for line in sys.stdin)
chosen, = (r["id"] for r in rows if r["rule_type"] == "must"
           and r["statement"] == "Return borrowed books before borrowing another.")
print(chosen)
' < "$demo/club/review/pending.jsonl")" &&
python3 -m mindpack_kit approve-candidates "$demo/club" --candidate-id "$candidate"
```

The compiler reads `ontology/approved.jsonl` in the workspace.
The review queue is not the list of approved records.

## 3. Check what reached the pack

```bash
python3 -m mindpack_kit compile-ontology "$demo/club" --out "$demo/pack" --pack-id mindpack.club --title "Book club"
python3 -m mindpack_kit validate "$demo/pack"
python3 -c '
import json, sys
statements = [json.loads(line)["statement"] for line in sys.stdin]
assert statements == ["Return borrowed books before borrowing another."], statements
print(statements[0])
' < "$demo/pack/ontology.jsonl"
python3 -m mindpack_kit run "$demo/pack" --question "When can I borrow another book?"
```

Expect `VALID`, the single approved statement, and a context document, not a
model's answer. The context should mention returning books, not Thursday
or the blue notebook. Keep the workspace, review records and generated pack
out of version control. To repeat the exercise, start with a fresh directory.

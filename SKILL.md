# SKILL.md — ourEventRings (OER)

Skills for working in the ourEventRings repo.

---

## Skill: Run the NCR checks

### When to Use
User says: "run the tests", "check OER", "does the NCR build still pass", "rebuild the layers"

### Steps
1. `pip install -r requirements.txt`
2. `python -m pytest -q tests`
3. `python -m ncr practice --out /tmp/practice`, then `diff -q fixtures/practice-rows.csv /tmp/practice/practice-rows.csv` and the same for `practice-labels.csv`
4. `python -m ncr build --rows fixtures/practice-rows.csv --labels fixtures/practice-labels.csv --out out`
5. Report which step failed with the exact error; do not lower a threshold or a mutation floor to get green

---

## Skill: Review a new input column

### When to Use
User says: "add a column", "new field in the export", "can OER read X"

### Steps
1. Read `README.md` ("The rule this code keeps") and `ncr/rows.py`
2. Refuse any column that identifies or follows a person (phone id, cookie, return rate, person location). The file is refused whole, and `tests/test_rows.py::test_a_person_column_refuses_the_whole_file` must keep passing
3. If the column is a count on a container, check OCR-docs `ocr-docs-brain/data-edges.yaml` for the link that carries it; add the link in an OCR-docs PR first if it is not listed
4. Add the test before the code

---

## Skill: Ring and corridor thresholds

### When to Use
User says: "ring threshold", "saturation", "why is this ring provisional"

### Steps
1. Read `ncr/compute.py` and `ncr/saturation.py`; thresholds live in `Settings` and every output says `provisional` (OSE ADR-009 leaves them to be fitted from real data)
2. Change a threshold only with a written reason and the data that supports it
3. Never publish a number in the public layer: `check_public` refuses it

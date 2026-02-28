---
description: Export scored influencer results to CSV. Use after scoring creators.
disable-model-invocation: true
---

# Export CSV

Export scored creators to a CSV file.

Run:

```bash
python "$PLUGIN_DIR/scripts/export_csv.py" --input output/scored_creators.json --output output/influencer_report.csv
```

Tell the user the file was saved and its location.

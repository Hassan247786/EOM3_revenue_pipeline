# Incident note: store revenue pipeline

**Your name:**
**Date:**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

Copy the block below once for every fault you fixed.

### Fault 1

- **Symptom:** According to the first message, someone saw that the aggregations were double what they were in the previous run of the table. 
- **Root cause:** load.py, load_table function. The code gives the incorrect result because the '.to_sql()' method passes an argument of 'if_exists=append', which would mean that we are appending the rows to the existing table. This would explain why the results, such as aggregates like SUM() are coming back as double their original value. The previous run's rows are still present, so appending leads to this doubling behaviour.
- **Fix:** Changed if_exists="append" to if_exists="replace" in load_table, so each run rewrites the table rather than adding to it. A second run now leaves 6 rows. 
- **Prevention:** after loading, check that the row count in the table matches the row count in the report. As a habit, run every given load twice and confirm each time that the table is unchanged when its ran more than once. For this instance, we run python run_pipeline.py twice. 

### Fault 2

- **Symptom:** According to the message, someone observed that targets for stores 1 and 2 were sent for the listed months (Feb, March, April) but the resulting report in the table shows NULL values in target_gbp. 
- **Root cause:** transform.py, clean_targets function. Clearly, if we are getting incorrect target numbers then it must be a fault within this function. The old regex is written such that it wants a capital S, exactly one space and exactly one digit. Therefore, for a store name like 'STORE-02', it will fail to correctly parse. Another factor which caused the wrong result - the old code said pd.to_datetime(targets["month_start"]) without specifying the format to read the date in. By default, pandas reads the date as an american date, but we want a british date format (i.e. d/m/y NOT m/d/y), so we fix that in the code too. Every date in the file is a month start, which is why the code runs fine but it does give the wrong month for three months so the join right after does not correctly work. 
- **Fix:** n clean_targets, replaced the store regex with r"[Ss][Tt][Oo][Rr][Ee][\s\-]*0*([0-9]+)" so it matches any case, a space or hyphen, and more than one digit. Added format="%d/%m/%Y" to pd.to_datetime so that the dates are read day first. 
- **Prevention:** After joining, check that no row has an empty or NULL target_gbp.

### Fault 3

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 4

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 5

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 6

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 7

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.

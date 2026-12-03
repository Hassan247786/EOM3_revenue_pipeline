# Incident note: store revenue pipeline

**Your name:**
**Date:**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

A note: I used postgres to verify changes in data, faults, fixes etc. I have attached this script separately as a txt to the repo. 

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

- **Symptom:** Once the targets started joining, the report came back with 7 rows rather than the 6 we expected. With 2 stores and 3 months, the store-month composite key should only ever give us 6 rows. Store 2 for April appeared twice with two different targets, so its revenue was counted twice in any total taken from the report. The composite key needs to be unique because the brief specifies that the grain is store-month (so this should be a unique index).
- **Root cause:** transform.py, clean_targets function. Finance sent two targets for store 2 in April, the second being a resubmission that replaced the first. The function reads in the submitted column from the file but then never uses it, so it has no rule for choosing between the two rows. Both rows therefore make it into the cleaned targets table, which means that the composite key of store_id and month is no longer unique. 
- **Fix:** In clean_targets, I sorted the targets by submitted in descending order so the newest submission comes first, then added .drop_duplicates(subset=["store_id", "month"]) so only the latest target for each store and month is kept in the loaded table. Store 2's April target is now the resubmitted figure rather than the original. I checked the resulting table in postgres as well, which had only 6 rows - exactly what we need.
- **Prevention:** Before joining, check that store_id and month are unique in the targets table.

### Fault 4

- **Symptom:** April reported to have £3000 shorter than tills. Apirl also looked lower than March in the report, even though April had more payments in the source.
- **Root cause:** extract.py, PAYMENTS_SQL and the extract_payments function. The filter said payment_date <= :end, but payment_date is a timestamp and REPORT_END is the date 2007-04-30, which means the start of midnight on that day. We want that whole day as well, sbutevery payment taken after midnight on 30 April was left out. 
- **Fix:** In PAYMENTS_SQL, changed <= :end to < CAST(:end AS date) + 1. We CAST because :end is text, and adding 1 to a date means one day later. In the Python branch, used pd.Timedelta(days=1) to add a single day to the end date and compared with < which forces to the next day rather than <=. 
- **Prevention:** As a very quick prevention idea, write date ranges as half open, i.e. >= start and < the day after end. 

### Fault 5

- **Symptom:** The unreturned column was 0 on every row of the report, which cannot be right for a rental business over three months. 
- **Root cause:** transform.py, clean_payments function. The return_date column can be null without that row being invalid, because stores often have not received their DVDs back at the time the data is recorded. The old dropna() had no subset, so it removed those rows, which means we were removing revenue the store had already taken from the customer. Those rows being gone also made the unreturned boolean on the next line always False, which is why the column was all zeros.
- **Fix:** Changed dropna() to dropna(subset=["payment_id", "amount", "payment_date", "store_id"]), so we drop on everything except return_date.
- **Prevention:** Never call dropna() without a subset, clearly state which columns are required for a row to be deemed valid. 

### Fault 6

- **Symptom:** The manager's dashbaord was not matching the loaded table because it wasn't reading from it, because of the line: 
pd.read_csv(ROOT / "data" / "snapshot" / "store_monthly_revenue.csv")
The above simply reads another file, there is no postgres table read here, thus the connection to the dashboard was wrong to begin with
- **Root cause:** app.py. It read the report from a static CSV snapshot under data/snapshot/. 
- **Fix:** Changed app.py to read the loaded table with pd.read_sql_table(TABLE, get_engine(), schema=SCHEMA), using the same settings the pipeline uses.
- **Prevention:** The dashboard should read from the same table the pipeline writes to, so that the two are agreeing and show the same data/results.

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

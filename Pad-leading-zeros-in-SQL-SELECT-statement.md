Below is an example SQL statement that pads leading zeros when getting results from a table.

```sql
SELECT RIGHT('000000000' + CAST(CaseNumber AS VARCHAR(10)), 10) AS CaseNumber
FROM [Case]
```

Leading zeros are being padded to the CaseNumber results from the Case table to display in 10-character format.
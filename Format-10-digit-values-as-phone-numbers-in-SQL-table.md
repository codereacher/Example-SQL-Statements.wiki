Below is an example SQL statement that updates 10-digit values in a table to phone number format.

```sql
UPDATE [Case]
SET ContactPhone = SUBSTRING(ContactPhone , 1, 3) + '-' + SUBSTRING(ContactPhone , 4, 3) + '-' + SUBSTRING(ContactPhone , 7, 4)
```

The Case table is being updated to format 10-digit values in the ContactPhone column as phone numbers.
Reading and writing CSVs has many flavours and forms across R.
We depend on these across our packages as transparent CSV outputs are a requirement for auditability (e.g. did our code unwittingly share patient level records a CSV requires no specialist knowledge or software).

Using `readr::write_csv and read_csv` is our preferred option.
There are several desired standards:

* NEVER use R `row.names` in your output (we don't use these so it will probably just be a row number which is pretty easy to figure out if you have mastered the ability to count)
* Always export strings inside double quotes (we have concepts and names with semicolons, commas and other characters that will break csv...)


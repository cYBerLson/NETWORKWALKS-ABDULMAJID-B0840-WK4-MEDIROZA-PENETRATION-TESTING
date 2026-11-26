MEDIROZA DATABASE BACKUP - EVIDENCE LOG

Source:
https://medirozahospital.com/old/mediroza_db_backup_2019.sql

Discovery:
Public directory listing at /old/

HTTP verification:
Status: 200 OK
Content-Type: text/x-sql
Content-Length: 6346 bytes

Downloaded file:
mediroza_db_backup_2019.sql

SHA-256:
15d8b49ae104b073d5b0a7289189bdc3940bbab96168e9bdac882ac59feed257

Schema evidence:
database_schema.txt

Tables identified:
1. staff
2. shareholders

Sensitive fields identified:
Staff: national ID, contact details and monthly salary.
Shareholders: names, ownership percentages and shares held.

Handling:
Do not publish raw database records.
Keep the original backup restricted to the authorized training environment.

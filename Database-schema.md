The database consists of several tables. It would be highly impractical to learn the structure of the database from the source code itself. Because of that, we are going to provide the structure of the database here.

### User table
The `user` table has only two columns - `email` and `password`. Both must be non-empty and `email` has to be unique.
```
email			TEXT		NOT NULL	UNIQUE
password		TEXT		NOT NULL
```

### Recurring payment table
The `recurring_payment` table has columns for source and target account identification (`account_source`, `account_target`, `name_source`, `name_target`) and payment details. Payment details are: what amount does
the recurring payment operate with (`amount`), how often can / should the recurring payment be executed (`interval`) and whether it is standing order, or direct debit (`type`). No field can be left empty and every `account_source` - `name_source` pair has to be unique.
```
account_source		TEXT		NOT NULL
account_target		TEXT		NOT NULL
name_source		TEXT		NOT NULL
name_target		TEXT		NOT NULL
next_payment		TEXT		NOT NULL
amount			DOUBLE		NOT NULL
interval		INT		NOT NULL
type			INT		NOT NULL
```

### Account table
The `account` table contains information about account identified by `email` - `name` pair. Information consists of current balance (`balance`) and state (`state`) where the state indicates whether account is blocked or not. Every `email` - `name` pair has to be unique.
```
name			TEXT		NOT NULL
email			TEXT		NOT NULL
balance			DOUBLE		NOT NULL
state			INT		NOT NULL
```

### Record table
The `record` table contains the history of transactions. Every row consists of source and target account identification (`account_source`, `account_target`, `name_source`, `name_target`), amount transferred (`amount`) and when it was executed (`date`).
```
account_source		TEXT		NOT NULL
account_target		TEXT		NOT NULL
name_source		TEXT		NOT NULL
name_target		TEXT		NOT NULL
amount			DOUBLE		NOT NULL
date			TEXT		NOT NULL
```

### Previous table
The `previous` table stores pairs of users where one interacted with another (either by money transfer or by issuing recurring payment). The identification of source and target account (`account_source`, `account_target`, `name_source`, `name_target`) is all that is in every row. Every row has to be unique.
```
account_source		TEXT		NOT NULL
account_target		TEXT		NOT NULL
name_source		TEXT		NOT NULL
name_target		TEXT		NOT NULL
```

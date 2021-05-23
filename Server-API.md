Server API description.

### Individual components
What are the individual parts of the program, what interfaces they provide, what functionality they serve.

Sections:
- [BankServer](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Server-API#bankserver)
- [Database](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Server-API#database)
- [MailClient](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Server-API#mailclient)
- [Exceptions](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Server-API#exceptions)
- [DTOs](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Server-API#account)

##### BankServer
```
BankServer
- BankServer()
- run(current_path)
```

The `BankServer` class contains core functionality of the server part of the application.

A careful reader might notice we haven't included all the public methods of the class. This is intentional - only the constructor and the `run` method should be accessed outside of `BankServer` itself; the reason other methods and members are public is that a second thread started from inside the `BankServer` can access them.

The constructor just initializes the `database` member.

The `run` method starts a second thread for recurring payment execution and starts listening for client requests. Incoming requests are passed to corresponding methods based on their type, responses are created and sent back to the client.

This is the interface this class provides. Now, we are going to take a closer look at the inner workings of this class.

```
BankServer
- recurringPaymentExecute(done, current_path)
- recurringPaymentsCallback(data, argc, argv, azColName)
- processRecurringPayment(payment, database)
```

As we've said, the second thread takes care of periodical execution of recurring payments. The need for that motivates the three methods above.

The `recurringPaymentExecute` method runs an infinite loop (with delay at the end of each iteration) in which all the recurring payments are periodically gathered from database, checked and potentially executed.

Callback `recurringPaymentsCallback` is an sqlite3 callback function which fills a vector of `RecurringPayment` pointers with data from database.

The `processRecurringPayment` method checks whether a recurring payment is due and potentially executes it. This makes sense for standing order; for direct debit, the function only checks whether the period when the payment could be realized didn't end already - if yes, it's due date is extended by the corresponding interval. 

```
BankServer
- readIncoming(socket, incoming)
- createResponseMessage(incoming, message)
- registration(incoming, message)
- login(incoming, message)
- addMoney(incoming, message)
- transfer(incoming, message, direction)
- recurringPayment(incoming, message, type)
- listAccounts(incoming, message)
- addAccount(incoming, message)
- transactionHistory(incoming, message)
- previousTargets(incoming, message)
```

The main thread is responsible for serving the requests. The methods above provide the means for that.

The `readIncoming` method loads the incoming request into a string. 

Given a string representation of request, the `createResponseMessage` method creates a response string by forwarding the request to the proper method based on the request action ID.

Every action method (meaning all the remaining methods above) first parse the request according to what it expects from it and then act upon the data acquired. What is expected, how it is handled and what is returned differs action to action; we are going to cover them one by one. The only common thing they all have are errors - if the request isn't successful an action returns a message beginning with an error flag and error message.

`registration`
- expects: email, password
- action: if user with given email doesn't exist, creates user with given email and password in database
- returns: user email and his accounts (gathered from database)

`login`
- expects: email, password
- action: check whether user exists and supplied password corresponds to the password in database
- returns: user email and his accounts (gathered from database)

`addMoney`
- expects: email, account, amount
- action: add the amount to the balance of given account and write it to the database
- returns: user email, account name, new balance, new state of account (gathered from database)

`transfer`
- expects: source email, source account name, target email, target account name, amount
- actions:
    - if the transaction has direction source->target, a check is done to ensure the source account isn't blocked; if not, the balances of accounts are changed accordingly
    - if the transaction has direction target->source, a check is done to ensure the target account isn't blocked and it has an appropriate direct debit setup; if these conditions are satisfied, the balances of accounts are changed accordingly
    - either user is emailed if state of his account changes
    - a transaction record is added to the database
    - the source / target pair is added to the database for future use as suggestions
- returns: user email, account name, new balance, new state of account  (of the issuing party)

`recurringPayment`
- expects: source email, source account name, target email, target account name, amount, first payment date, payment interval
- action: add recurring payment with corresponding properties to database, add source / target pair to the database for future use as suggestions
- returns: -

`listAccounts`
- expects: email
- action: gather accounts corresponding to given user from database
- returns: user email, list of accounts

`addAccount`
- expects: user email, account name
- action: create a new account for given user in database with supplied account name
- returns: user email, list of accounts of given user

`transactionHistory`
- expects: user email, account name, date since, date until
- action: gather all records from database with given user and account as payer / payee, select only those were the date falls between date since and date until
- returns: list of records satisfying the conditions

`previousTargets`
- expects: user email, account name
- action: gather suggestions from database corresponding to this user and account
- returns: list of suggestions

The `BankServer` class contains many other functions; these are, however, mainly auxiliary and if the reader really wants to know what they do, he is encouraged to view the source code, which is accompanied with docstrings and comments, that help to explain what is going on.

##### Database
```
Database
- setup(current_path)
- addUser(user)
- addAccount(account)
- addRecord(record)
- addPrevious(pair)
- getUser(email)
- getRecurringPayment(email, name)
- changeValue(email, column_name, new_value)
- changeValueAccount(email, account, column_name, new_value)
- updateRecurringPayment(account_source, name_source, new_value)
- addRecurringPayment(rp)
- gatherRecurringPayments(callback, payments)
- gatherRecords(email, records)
- gatherPrevious(email, account, pairs)
```

The `Database` class is a wrapper around the sqlite3 C/C++ library. It enables the use of methods (specified above) instead of explicitly writing SQL queries and also takes care of handling the query results. The reader is advised to read the [Database schema](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Database-schema) page before proceeding.

The `setup` method has to be called on an instance before it is used; this method places the database in correct directory and checks whether all the necessary tables exist (and creates them if necessary).

All the other functions are in principle almost identical. All of them issue some sort of SQL query, provide appropriate callback function if needed and if no error occurred, return the wanted result.

We aren't going to delve into most of these methods, as it can be easily infered what they do simply from their name (or docstring) and anything above that is a specific implementation detail. We are going to go a bit more into detail in the case of `gather` methods.

The `gather` methods are specific in that a pointer to a vector of elements is passed to them. This makes sense - we want to gather an unknown number of elements from database and the sqlite3 library allows passing some data that can be utilized during the callback execution. Thus, we pass such pointer and during the callback execution we use this pointer to push new elements to the given vector.

The callback structure is sqlite3 C/C++ library specific; we aren't going to dwelve into that here. A curious reader might want to visit the official [website](https://sqlite.org/index.html).

##### MailClient
```
MailClient
- sendEmail(to, message)
```

This is a very simple class whose sole responsibility is to issue emails with `to` as the recipient and `message` as the message. The `sendEmail` method isn't trivial, however the gist of it is libcurl specific, thus again the reader is advised to visit the [documentation](https://curl.se/libcurl/) of the library itself.

##### Exceptions
```
db_exception
- db_exception(message)
- what()

mail_exception
- mail_exception(message)
- what()
```

Database- and mail-related exceptions. Mainly used to discern specific exceptions both in code (specific `catch`) and in use (specific error message).

##### Account
```
Account
- Account(mail, name, balance, state)
- Account()
+ mail_
+ name_
+ balance_
+ state_
```

An account data transfer object (DTO). First constructor let's the developer fill all the fields at once; second one is used when fields need to be filled in sequential manner.

##### Record
```
Record
- Record(account_source, account_target, name_source, name_target, amount, date)
- Record()
+ account_source_
+ account_target_
+ name_source_
+ name_target_
+ amount_
+ date_
```

A record data transfer object (DTO). First constructor let's the developer fill all the fields at once; second one is used when fields need to be filled in sequential manner.

##### RecurringPayment
```
RecurringPayment
- RecurringPayment(account_source, account_target, name_source, name_target, next_payment, amount, interval, type)
- RecurringPayment()
+ account_source_
+ account_target_
+ name_source_
+ name_target_
+ next_payment_
+ amount_
+ correct_
+ interval_
+ type_
```

A recurring payment data transfer object (DTO). First constructor let's the developer fill all the fields at once; second one is used when fields need to be filled in sequential manner. Also, when constructing using the second constructer the `correct_` flag has to be manually set to true (this is used for example when callback is supposed to fill the data but it is not executed at all, because given payment does not exist in the database).

##### User
```
User
- User(mail, password, accounts)
- User()
+ mail_
+ password_
+ accounts_
+ correct_
```

A user data transfer object (DTO). First constructor let's the developer fill all the fields at once; second one is used when fields need to be filled in sequential manner. The `correct_` flag is used the same way as in the case of `RecurringPayment`.

##### user_pair
```
user_pair
+ email_source
+ email_target
+ name_source
+ name_target
```

A data transfer object (DTO) for pair of accounts.

### Program structure
How does the program operate, how are the components above used in the program, what is the general workflow.

##### Class relationships
```
BankServer
|-- Database
|   \-- db_exception
\-- MailClient
    \-- mail_exception
```

In the diagram above the relationships between classes can be seen. If class A is in the diagram shown as a descendant of class B then A uses B (either instantiates it or uses its static methods). This is just a simple depiction of the relationships between classes, more detailed description about the actual run of program is given below.

##### Program run
The program has its `main` method in the `bank-application-server.cpp` file. All that happens there is that `BankServer` is instantiated, the `run` method is called on it and the exceptions are handled accordingly.

The `run` method lets the `database` member set up, then a second thread is created (running the `recurringPaymentExecute` procedure) and the program starts listening for TCP connections. Upon receiving a connection the access to the incoming data stream is passed to `readIncoming`; the parsed request is passed to `createResponseMessage` to handle it and create a response, which is then sent back to the client.

The `createResponseMessage` method calls function corresponding to the action ID in the received request; this function then uses `database` to operate on the server database according to the specified request.

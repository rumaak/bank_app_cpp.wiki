Client API description.

### Individual components
What are the individual parts of the program, what interfaces they provide, what functionality they serve.

Sections:
- [BankApp](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Client-API#bankapp)
- [MainFrame](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Client-API#mainframe)
- [AccountFrame](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Client-API#accountframe)
- [Dialogs](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Client-API#accountinfodialog)
- [ConnectionManager](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Client-API#connectionmanager)
- [Validator](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Client-API#validator)
- [DTOs](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Client-API#account)

##### BankApp
```
BankApp
- OnInit()
```

This class is an implementation of the wxWidgets `wxApp`. It overrides the `OnInit` method, creating a `MainFrame` window (and showing it only if its `init_success` member is set to `true`).

##### MainFrame
```
MainFrame
- MainFrame()
- updateData()
- onNewAccountButtonClicked(evt)
- onOpenButtonClick(evt)
- onClose(evt)
+ init_success
+ open_window
+ pane
+ new_account_button
+ email
+ accounts
```

This is one of the two main windows the application uses. Constructor sets up the frame UI, but before it is actually shown (an outside class takes care of that, in particular `BankApp`) a
`LoginRegister` dialog is shown and the user is prompted to log in or register; if that operation succeeds, the `init_success` member is set to `true`.

The UI consists of two parts - a `new_account_button` button and a `pane` panel with user accounts.

To update displayed accounts using data from server the `updateData` method is used. The `onNewAccountButtonClicked` method, handler of the `new_account_button` button, shows `AddAccountDialog`; on its successful submission, the data in the dialog are used to update info in the frame.

The `onOpenButtonClick` method checks what button called it, resolves corresponding account and opens new `AccountFrame` window with this particular account. A reference to this window is stored in `open_window`.

The `onClose` handler has a single purpose - if there is an active `AccountFrame` window at the time `Destroy` is called on this `MainFrame` the handler informs such `AccountFrame` about it.

The `email` and `accounts` members ought to store the email of current user and a list of his accounts, respectively. However, the assignment of these variables is done from the outside; this class has very little power over those members (except the `updateData` method).

##### AccountsPane
```
AccountsPane
- AccountsPane(parent, id)
- updateAccounts(main_frame)
+ button_id_to_name
```

A scrollable panel used to display accounts. The constructor just sets up the UI.

Core functionality is encapsulated in `updateAccounts` method, which extracts and displays individual accounts stored in `main_frame`. Because each of the panels displaying an account has a button associated with it, we use `button_id_to_name` map to map buttons to account names.

##### AccountFrame
```
AccountFrame
- AccountFrame(acc, mf)
- onTransferButtonClicked(evt)
- onDirectDebitButtonClicked(evt)
- onStandingOrderButtonClicked(evt)
- onAddMoneyButtonClicked(evt)
- onHistoryButtonClicked(evt)
- onClose(evt)
+ name_control
+ balance_control
+ state_control
+ transfer_button
+ direct_debit_button
+ standing_order_button
+ add_money_button
+ history_button
+ main_frame
```

This is the second main window of the application. The constructor sets up the UI and loads all
the data to be shown into corresponding controls.

The user interface consists of 3 vertically stacked parts - Info, Actions and Extra. The Info part is separated into rows displaying the account name, balance, state and an option to view transaction history. The Actions part consists of 3 horizontally stacked buttons - Transfer, Direct debit and Standing order. The Extra part contains only a single button, Add money.

The `onTransferButtonClicked` handler, corresponding to, `transfer_button` shows `TransferDialog`; on its successful submission, the data in the dialog are used to update info in the frame. Other ButtonClicked event handlers work the same except that they use different dialogs and not all of them have to update information in the frame (eg transaction history).

The `onClose` handler is supposed to let the `MainFrame`, from which this `AccountFrame` originated, know that it is being closed and that the `MainFrame` instance should update its accounts. As that `MainFrame` instance might not exist anymore, it is important to check whether it does indeed still exist. 

##### AccountInfoDialog
```
AccountInfoDialog
- AccountInfoDialog()
+ name;
+ balance;
+ status;
```

Any dialog which `AccountFrame` expects to contain account name, balance and status should inherit from this class.

An important method of this class isn't public, but is important nonetheless - `fillResponseFields`. Because many dialogs expect the same response structure from server, we leverage this information and define function parsing such responses only once - here.

##### AccountListDialog
```
AccountListDialog
- AccountListDialog()
+ email;
+ accounts;
```

This class serves the same purpose as `AccountInfoDialog`, except it is used for dialogs we expect to contain email and a vector of accounts. It makes sense then that this class will be used for dialogs that are typically created in `MainFrame`.

##### LoginRegisterDialog
```
LoginRegisterDialog
- LoginRegisterDialog (parent, id, title, pos, size, style)
- onLoginButtonClicked(evt)
- onRegisterButtonClicked(evt)
+ login_name
+ login_name_field
+ login_pswd
+ login_pswd_field
+ button_login
+ button_register
```

The dialog used to register new user or log in an existing one; as could be expected, it inherits from `AccountListDialog`. The constructor sets up the UI and handlers for buttons.

The UI is very simple - email label, email input field, password label, password field, button row all stacked vertically. Button row consists of login and register buttons.

The `onLoginButtonClicked` handler gathers the data from input fields, composes a request and sends it to the server. The server response is then parsed and the `email` and `accounts` fields are filled with the data (if the execution was successful).

`onLoginButtonClicked` and `onLoginButtonClicked` work internally the same, with the exception of action ID sent to the server. 

##### AddAccountDialog
```
AddAccountDialog
- AddAccountDialog(email, parent, id, title, pos, size, style)
- onSubmitButtonClicked(evt)
+ name_field
+ submit_button
```

A dialog used for creating a new user account; as could be expected, it inherits from `AccountListDialog`. The constructor sets up the UI and assigns action handlers.

The UI of this dialog is trivial - account name label, account name input field, submit button all stacked vertically.

The `onSubmitButtonClicked` handler sends a request to server to create a new account with supplied name for given user. The server response is then parsed and the `email` and `accounts` fields are filled with the data (if the execution was successful).

##### TransferDialog
```
TransferDialog
- TransferDialog(email, name, parent, id, title, pos, size, style)
- onSubmitButtonClicked(evt)
+ email_field
+ name_field
+ amount_field
+ submit_button
+ to_from_rb

```

This dialog is used for money transfer between two accounts (source and target); as could be expected, it inherits from `AccountInfoDialog`. The constructor sets up the UI and assigns action handlers.

The UI of this dialog consists of: target user email label, target user email input field, target account name label, target account name input field, amount label, amount input field, transfer type label with two radio buttons and a submit button, all stacked vertically.  

The `onSubmitButtonClicked` handler sends a request to server to execute the specified transaction. The server response is then parsed and the `name`, `balance` and `status` fields are filled with the data (if the execution was successful).

##### RecurringPaymentDialog
```
RecurringPaymentDialog
- RecurringPaymentDialog(email, name, type, parent, id, title, pos, size, style)
- onSubmitButtonClicked(evt)
+ email_field
+ name_field
+ amount_field
+ submit_button
+ startson_datepicker
+ interval_rb
```

A dialog used for creation of a recurring payment (direct debit / standing order). The constructor sets up the UI and assigns action handlers.

The UI of this dialog consists of: target user email label, target user email input field, target account name label, target account name input field, amount label, amount input field,  starts on label, starts on datepicker, interval label with four radio buttons and a submit button, all stacked vertically. 
 
The `onSubmitButtonClicked` handler sends a request to server to execute the specified transaction.

##### AddMoneyDialog
```
AddMoneyDialog
- AddMoneyDialog(email, name, parent, id, title, pos, size, style)
- onSubmitButtonClicked(evt)
+ amount_field
+ submit_button
```

This dialog is used to add funds to an account (simulating ATM); as could be expected, it inherits from `AccountInfoDialog`. The constructor sets up the UI and assigns action handlers.

The UI of this dialog consists of: amount label, amount input field and a submit button, all stacked vertically. 
 
The `onSubmitButtonClicked` handler sends a request to server to execute the specified transaction. The server response is then parsed and the `name`, `balance` and `status` fields are filled with the data (if the execution was successful).

##### TransactionHistoryDialog
```
TransactionHistoryDialog
- TransactionHistoryDialog(email, name, parent, id, title, pos, size, style)
- onSubmitButtonClicked(evt)
+ since_datepicker
+ until_datepicker
+ submit_button
+ transactions
```

A dialog that shows the transaction history of an account. The constructor sets up the UI and assigns action handlers.

This dialog has a slightly more complicated UI. It consists of two horizontally stacked panels. The left panel consists of vertical stack of following controls: since label, since datepicker, until label, until datepicker and a submit button. The right panel has a fixed header with labels date, from, to, amount all stacked horizontally. Under the header resides a scrollable `TransactionPane`.

The `onSubmitButtonClicked` handler requests the account transaction history from server; the response is parsed into a vector of transactions and passed to the `fillTransactions` method of corresponding `TransactionPane`, that is the `transactions` member.

##### TransactionsPane
```
TransactionsPane
- TransactionsPane(parent, id)
- fillTransactions(transactions)
```

A scrollable panel used to display transactions. The constructor just sets up the UI.

The core functionality resides in the `fillTransactions` method, which takes a vector of transactions and for each of them, creates a row in the panel.

##### ConnectionManager
```
ConnectionManager
- sendMessage(message)
- fillField(response, field, separator)
+ SEPARATOR
+ END
+ ACCEPTED;
+ REJECTED;
```

A static class encapsulating network communication functionality.

The `sendMessage` method attempts to connect to the server synchronously and transmit the supplied message. Upon transmission the response is read and returned. 

The `fillField` method takes a response and fills `field` with the beggining of response up until the first occurence of separator. 

##### Validator
```
Validator
- alnumString()
- email()
- passwd()
- accountName()
- checkProperDouble(str)

```

A static class encapsulating user input validation functionality. For details on validation of inputs, visit [General notes](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/issues/23).

`alnumString` returns a wxString of alphanumerical characters.

The `email` methods returns a validator for email input field.

The `password` methods returns a validator for password input field.

The `accountName` methods returns a validator for account name input field.

The `checkProperDouble` methods returns true if the supplied value can be converted to nonnegative double.

##### account
```
account
+ name;
+ amount;
+ state;
```

Data transfer object (DTO) logically corresponding to an account.

##### transaction
```
+ date
+ email_from
+ email_to
+ name_from
+ name_to
+ amount
```

DTO logically corresponding to a transaction.

### Program structure
How does the program operate, how are the components above used in the program, what is the general workflow.

##### Class relationships
```
BankApp
\-- MainFrame
    |-- AccountsPane
    |-- AccountFrame
    |   |-- TransactionHistoryDialog
    |   |   |-- TransactionsPane
    |   |   \-- ConnectionManager
    |   |
    |   |-- TransferDialog
    |   |   |-- ConnectionManager
    |   |   \-- Validator
    |   |
    |   |-- RecurringPaymentDialog
    |   |   |-- ConnectionManager
    |   |   \-- Validator
    |   |
    |   \-- AddMoneyDialog
    |       |-- ConnectionManager
    |       \-- Validator
    |
    |
    |-- LoginRegisterDialog
    |   |-- ConnectionManager
    |   \-- Validator
    |
    \-- AddAccountDialog
        |-- ConnectionManager
        \-- Validator
```

In the diagram above the relationships between classes can be seen. If class A is in the diagram shown as a descendant of class B then A uses B (either instantiates it or uses its static methods). This is just a simple depiction of the relationships between classes, more detailed description about the actual run of program is given below.

##### Program run
The `main` function isn't actually implemented in the client itself; wxWidgets instead let's the developer provide the window he wants to display (the main loop is maintained by wxWidgets). In our case, the window we supply wxWidgets with is `MainFrame`. The creation of `MainFrame` is responsibility of `BankApp` - in its `OnInit()` method `MainFrame` is instantiated, and if the login / registration was successful, it is shown, too. For these purposes `LoginRegisterDialog` is created and shown in the constructor of `MainFrame`, before showing the `MainFrame` itself.

Upon successful login / registration, mediated by `ConnectionManager`, the `MainFrame` window is shown with all the user accounts in `AccountsPane`. If the user wishes to create new account and clicks on the Add account button an `AddAccountDialog` is shown; if the user properly fills and submits it, the dialog closes and the `MainFrame` updates its data.

Every account in `AccountsPane` has a visible Open button. Upon clicking it new `AccountFrame` window is shown. In this new window the user might choose to view transaction history (`TransactionHistoryDialog`), which let's the user to select a time interval such that transactions in this time interval will be shown. Upon submission the `TransactionsPane` scrollable window is filled with corresponding transactions. Rest of the buttons in `AccountFrame` are quite similar in what they do - they open corresponding dialog (`TransferDialog`, `RecurringPaymentDialog`, `AddMoneyDialog`), let the user fill in data, validate the inputs (`Validator`) and send corresponding request to server. Some of the dialogs, those that potentially cause immediate changes to balances and states of accounts, also save updated info received from server, which is then passed to `AccountFrame`.

`AccountFrame` can exist even when `MainFrame` has already been closed. However, if `MainFrame` is still open at the time `AccountFrame` is closed, the `MainFrame` is forces to update its data.

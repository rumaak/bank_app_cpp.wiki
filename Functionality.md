### Registration, login
When used for the first time, the application contains no users. By registering a `user` with password `passwd`, the user creates a new user with corresponding name and password, which has (by default) no associated accounts.

In order to login to already existing account, fill the fields of dialog the same way as before, but click `Login` instead.

### Account management
Upon registration the user has no accounts. A window displayed after registration (as well as login) lets the user create new account- this account will have balance `0`.

If user logs in and has already some accounts (or he registers and creates one) a window shows list of his accounts together with their summaries and an option to view one. Viewing an account enables the user to operate it.

### Basic account operations
To deposit funds to an account, use `Add money` button.

To transfer funds from `user1`s account `acc1` to `user2`s account `acc2` login as `user1`, view the `acc1` account, click the `Transfer` button, fill the dialog and click `Send`.

When the account balance drops below block limit (-10,000 by default) the account changes it's state to blocked and no money can leave the account. When the account enters this state, an email is sent (if possible) to the user informing him about it. This can be reversed by increasing the balance over the block limit (by deposit, transfer, etc).

### Direct debit, standing order
To allow `user2`s account `acc2` to periodically transfer a set amount of money from `user1`s account `acc1`, `user1` can create a direct debit on his account in the name of `user2`s account `acc2` by clicking the `Direct debit` button and filling the dialog accordingly.

To periodically send a set amount of money from `user2`s account `acc2` to `user1`s account `acc1` a standing order can be set up analogously to the direct debit setup. The money is then sent automatically, `user2` doesn't have to do anything else.

### Transaction history
User `user1` might wish to see what were the transactions executed concerning his account `acc1`. To do that `user1` should view the `acc1` account, click on the `Transaction history` button, select a time period and click on the submit button. Transactions then appear on the right side

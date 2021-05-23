It is highly recommended to install the [SQLite studio](https://sqlitestudio.pl/) program so that one can view what is going on inside the database. This is however completely optional and won't be required for any of the examples.

The examples don't depend on each other, however a later example might expect the reader to understand functionality presented in an earlier example.

A running server is required for all the examples.

### Registration, account creation
Start the client. A login / registration window should appear - put in `user1` and `passwd1` as email and password, respectively.

![](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/c67fe7c482e57ef0d27eb80df485fd61/register_user1.PNG)

Click `register`.

![account_list_empty_user1](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/f48461f27c7ae51ae0bcbc7741bdeb4d/account_list_empty_user1.PNG)

To create an account `acc1` for user `user1`, click on `Add account`, fill `acc1` as the name and click `Send`.

![account_create_user1_acc1](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/35c70e51408c0dac20a23bdf801850bd/account_create_user1_acc1.PNG)

The account should now appear in the original window.

![account_list_user1_acc1](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/21ccdfde23e110f8ea4ec77f9ad2c555/account_list_user1_acc1.PNG)

User can create as many accounts as he wishes.

### Basic account operations
First, we are going to view an account and add some funds to it.

Start the client, create user `user1` with account `acc1`. In the window displaying user accounts, click on the `Open` button within the `acc1` account box.

![account_view_user1_zero](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/2316e802b15cace05b2e30343961dfa0/account_view_user1_zero.PNG)

We would like to add some funds to this account. In order to do that we click on the `Add money` button, fill the amount we would like to add to our account (e.g. 5000) and click on the `Add` button.

![account_view_user1_5k](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/4ff01f12eb7400e87ed05cbc53090ea8/account_view_user1_5k.PNG)

Next, we would like to try transfer of money from one account to another. We have to create another account first - say `user2` with single account `acc1`. Having created another account we proceed to log in as `user1`, view the `acc1` account and click on the `Transfer` button. We would like to send 2500 to `user2`s account `acc1`.

![transfer_user1_user2_2k5](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/918a95e4c33651d6e9bb65d7d466f27b/transfer_user1_user2_2k5.PNG)

After clicking send, we proceed to check what changes were made to `user1`s account `acc1`

![transfer_user1_result](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/6d174acb710db6baf34d9eb2ed109955/transfer_user1_result.PNG)

and what changes were made to `user2s` account `acc1`

![transfer_user2_result](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/23b2131e34636cbbfa60c2c4287e74ab/transfer_user2_result.PNG)

### Direct debit, standing order
Now we are moving onto a slightly more interesting stuff. Let's say that `user2` is our local fitness studio which we like to visit. We would like to let the fitness studio take a set amount of money from our account each billing period, say a month, as a payment for our subscription. This is exactly what direct debit was made for.

Start the client server, create users `user1` and `user2`, each with account `acc1`. Next login as `user1` and view the `acc1` account. To issue a direct debit click on the `Direct debit` button and fill in the details (assume fitness subscription costs 500 / month).

![direct_debit_fitness](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/fb55ba265bf5993b56dd5ded9620c1a9/direct_debit_fitness.PNG)

Having created direct debit in the name of `user2`s account `acc1`, log in as `user2`, open `acc1` and attempt to transfer 500 from `user1` / `acc1`. Don't forget to change `Transfer type` to `From` when requesting the transfer.

![direct_debit_fitness_pay](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/a4ed24564ba64a565ff93a7421eda1b0/direct_debit_fitness_pay.PNG)

After issuing the request, we can see that it was successful.

![direct_debit_fitness_succ](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/3ebfc6489b4d6d60183801f9dfde6766/direct_debit_fitness_succ.PNG)

Try to send the same transfer second time. Does it work? Should it?

### Transaction history, account suggestions
A user might want to know what transactions have occurred in the name of his accounts during a certain time period. We are going to inspect transaction history now.

Again, start by creating users `user1`, `user2` both with account `acc1`. Add 5000 to `user1`s account `acc1` and transfer 3000 from the same account to `user2`s account `acc1`.

Log in as `user1`, view the `acc1` account and click on `Transaction history`.

![transaction_history_open](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/6a72a98c92f408b885a4e498c891a9f5/transaction_history_open.PNG)

The default period is set such that the transactions executed this day are shown. Let's see what transactions occurred today concerning `user1`s account `acc1`.

![transaction_history_show](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/a2ac14de429884534599ddf649a899d3/transaction_history_show.PNG)

The transactions seem correct; the only suspicious thing is the source account in the first row. The `-:-` user / account means that the transaction corresponds to adding funds to given account.

Let's look at the perspective of `user2`, `acc1`.

![transaction_history_show_user2](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/5838286687409910a1b96c87cfaade9a/transaction_history_show_user2.PNG)

This is exactly what we would expect to see.

Now, it would be handy to have previously selected accounts suggested when we issue some transaction. Good for us, the application saves previously selected accounts and suggests them. These show automatically when user starts writing into an input field, but they can else be viewed by clicking on the input field and pressing arrow down.

Having logged in as `user1` and opened `acc1` account, click on the `Transfer` button, select the `User email` input field and press arrow down.

![suggestions](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/9d81915f663cb73f17606f5dbbfb091e/suggestions.PNG)

Perfect.

### Account status email update
It wouldn't be very wise to let any user to get as negative balance as he wishes. The application blocks any account, meaning no money can be transfered out of it, if it's balance drops under block limit (set to `-10,000` if not said otherwise). Because the user might get into such situation by mistake, we would like to inform him that such an event has occured - we do that by sending him an email.

We are going to create a new account, however this time the email will be a valid email address.

![email_send_register](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/cbf2803964e1926275306092763cca94/email_send_register.PNG)

Put your email instead of `example@email.com`, choose arbitrary password (eg `passwd`) and hit `Register`. Create another user and account too, so that we have a place where to send the money.

Now transfer `10001` to some other account.

![email_blocked](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/f3db8d5a8e051926595ed25714134fa6/email_blocked.PNG)

This time not only the balance got updated, but also the state changed to `BLOCKED`. Checking our email inbox we should see a new message.

![email_status_changed](https://github.com/rumaak/bank_app_cpp/blob/master/uploads/d294ba25ee2e4af7d549aff7352c72cf/email_status_changed.PNG)

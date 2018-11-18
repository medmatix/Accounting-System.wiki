### General Journal

So, you may ask, do you just add and subtract money from the Ledger Records daily as your week progresses? Well not directly. Mistakes can be made and lost more easily. The book of first entry for the daily business in a Journal - specifically the general journal. The Credits and Debits are balanced here and then (periodically with paper systems) transferred (en block) to the Ledgers. Barring transposition errors the accounts should be in balance from the Journal entries. Here is and example of a paper system's Journal page.

![A Paper Journal Page](https://github.com/medmatix/Accounting-System/blob/master/Blank%20General%20Journal.png)

What does this look like in our system? Here is the ongoing display of the live journal (after display is updated).

![OpenAccounting General Journal](https://github.com/medmatix/Accounting-System/blob/master/images/Journal1.png)

Another view is the Report of the General Journal contents.

![Journal Report](https://github.com/medmatix/Accounting-System/blob/master/images/Journal2.png)

When we go to the activity menu, as we can see in the first screen shot above, we can then bring up the Journal Entry form by clicking 'Journal Entry'. 

![Journal Entry Form](https://github.com/medmatix/Accounting-System/blob/master/images/Journal3.png)

For interest the form is in front or a display report of a single transaction that has several associated accounting memos.

Ok, lets do an actual journal entry to post a payment received on an account receivable. As we can see in the General Journal report to the left below, we have a sales invoice (#123) for a Mrs Jones. The invoice is the source document, but I have not shown it here.

![Paying an invoice](https://github.com/medmatix/Accounting-System/blob/master/images/Journal4.png)

Oops, the Money was credited to the General assets account 100 instead of the Bank Specific account 110. This would be fine if we hadn't created the specific bank account for this purpose. We correct this with and adjusting entry!

![Adjusting Journal Entry](https://github.com/medmatix/Accounting-System/blob/master/images/Journal5.png)

And the journal is now corrected, right?

![Adjusted Journal](https://github.com/medmatix/Accounting-System/blob/master/images/Journal6.png)

Nope, I also put the income from Mrs Jones purchase as and expense. We need to correct that with another adjusting journal entry.

Look at the revenue and expense accounts to see what I did.We can see the income and expense position of the business by calling for the Income Statement Report.

![A Revenue Statement](https://github.com/medmatix/Accounting-System/blob/master/images/RevnExp1.png)

Now the income is in general sales and removed from the expenses. But notice at all times the balance of edits to credits was maintained. We just elected to show the money as an expense - it became a minus expense so the balance was maintained.

Check out the corresponding the General Ledger account for the bank where it all was posted - automatically. That's the nice thing about computer accounting systems. No more weekly or daily batch posting.

![Adjusted Journal](https://github.com/medmatix/Accounting-System/blob/master/images/LdgerAcct1.png)

Now, let's look at how we paid the electric bill evident above in the Income statement.

![Bill Payment Journal Entry](https://github.com/medmatix/Accounting-System/blob/master/images/Journal7.png)

We can check the accounting integrity with a trial balance at any time. But it's up to us to make sure we assign the incoming and outgoing money to the correct accounts. No matter what, everything done by you to the business record is done with the General Journal. The are many ways to look at what was done and how the business going.

![A Trial Balance](https://github.com/medmatix/Accounting-System/blob/master/images/trialbalance1.png)

The Bigger picture you'll recall is the Balance Sheet.

![Balance Sheet](https://github.com/medmatix/Accounting-System/blob/master/images/balancesheet1.png)







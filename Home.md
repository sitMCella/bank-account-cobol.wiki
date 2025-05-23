# Bank Account Cobol

## Introduction

Bank account Cobol is a web application that uses GnuCOBOL to process account balances and transactions.

Currently, the application does not include user authentication, allowing the user to switch between accounts and perform administrative tasks freely. The purpose of the application is to demonstrate how the backend Python code interfaces with GnuCOBOL, particularly how data types — especially currency values — are converted between the two languages.

The following sections describe the pages available within the web application.

## Personal Bank Account

The Personal Bank Account page allows the user to select a bank account from a dropdown menu.

When a bank account is selected, the following sections are populated:
- Transactions: A list of the account's debit and credit transactions.
- Balance: The account balance at the time of the latest transactions evaluation."
- Not Processed Transactions: A list of debit and credit transactions that have not yet been evaluated.

## Transaction

The Transaction page allows the user to execute a transaction from a principal bank account to a beneficiary bank account.

Currently, no formal validation checks are performed. The only requirement is that the transaction amount must be positive.

## Administration

The Administration page displays a list of bank accounts along with with their latest evaluated credit and debit transactions.

The top bar includes the "Create Account" and "Process Transactions" buttons.

The "Create Account" button opens a modal that lets the user create a new bank account by specifying the account ID and total balance.

The "Process Transactions" button triggers the evaluation of transactions for all bank accounts. This process updates each account’s balance by processing transactions starting from the most recently evaluated ones.

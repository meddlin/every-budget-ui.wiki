Location: `/src/app/transactions/actions/transaction-detail.js`

In `deleteTransaction`, check for the `imported` flag, and depending on its value call either route:

- UploadedTransactions/Delete
- Transactions/Delete

### UI/UX

Click on the transaction in the sidebar, and then the Delete (x) button at the bottom of the detail view.

![image](https://github.com/meddlin/every-budget-ui/assets/8764066/a1f1380e-ff84-4814-adf4-3409b970b66d)

![image](https://github.com/meddlin/every-budget-ui/assets/8764066/368acd0e-ed0b-420d-aa54-3c0042b5fab6)


### Components

This is used in the `<TransactionDetail>` component.

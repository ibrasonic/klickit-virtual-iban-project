# Klickit School Finance and Parent Payment Portal

This application contains two role-specific interfaces connected to one shared Express backend:

- **School Finance Portal:** student records, VIBANs, invoices, collections, reconciliation, and notifications.
- **Parent Payment Portal:** family balances, Checkout, card and bank-transfer payments, wallet credits, refunds, and notifications.
- **Shared integration:** invoices created by the school appear for the parent, while verified payments update both interfaces from the same records.

All records are intentionally stored in memory. Stopping the hosting process discards every test
change, Checkout session, and generated payment. Starting the app again restores the complete seeded
data automatically, so no test data needs to be entered again.

## Run the demo

1. Double-click `run_app.py`, or run `python run_app.py` from PowerShell.
2. Wait for the browser to open automatically.

The launcher installs dependencies automatically if they are missing. You can also start the application manually with `npm run dev`.

The frontend runs on port 5173 and the local API runs on port 3001.

## Sign in

### Sprint 1 school interface

- Username: `finance`
- Password: `finance`

Open `http://localhost:5173/login`.

### Sprint 2 parent interface

- Username: `parent`
- Password: `parent`

Open `http://localhost:5173/` and choose **Parent Payment Portal**. The same role-selection screen links school staff to the School Finance Portal.

## Numbered prototype testing flow

1. Start the application and open `http://localhost:5173`.
2. Choose **School Finance Portal** and sign in with `finance` / `finance`.
3. Review the dashboard totals, invoice statuses, recent payments, and collection activity.
4. Open **Import students**, download the Excel template, upload `Sprint1_Demo_Student_Import.xlsx`, review the validation preview, and confirm the import.
5. Open **Students & VIBANs**. Filter by student name or Virtual IBAN status, use the table-header checkbox to select all students in the filtered results, and click **Provision selected**.
6. Confirm that existing active Virtual IBANs are reused and unassigned students receive new Virtual IBANs. Open a student record to review the linked parent, invoices, and payments.
7. Open **Fee invoices**, create a SAR 1,000 fee with partial payments enabled, and assign it to Omar and Laila.
8. Confirm that the school displays one invoice group with both assigned students listed under it.
9. Return to the role-selection page, choose **Parent Payment Portal**, and sign in with `parent` / `parent`.
10. Review the family outstanding balance, each student's balance, wallet balance, unread notifications, and the newly assigned fee.
11. Open **School fees** and confirm that the new fee appears once, with separate balance and payment rows for Omar and Laila.
12. Start Checkout for Omar's new fee, select card, enter SAR 300, and provide a cardholder name, 16-digit card number, `MM/YY` expiry, and 3-digit CVC.
13. Wait for provider confirmation. Confirm that the invoice becomes **Partially Paid**, SAR 300 is verified, and SAR 700 remains.
14. Open the School Finance Portal and confirm that the same partial payment, invoice balance, collection increase, and notification are visible.
15. Return to the Parent Payment Portal, reopen Omar's fee, select bank transfer, and enter SAR 800.
16. After confirmation, verify that SAR 700 completes the invoice and the extra SAR 100 is added to the parent wallet instead of another invoice.
17. Open **Notifications** in both portals and confirm that the parent sees the wallet-credit message while the school sees the overpayment message.
18. Open **Wallet**, choose **Pay another fee**, select Laila and an outstanding fee, apply SAR 50, and confirm that both the parent invoice and school collection total update.
19. Use the remaining SAR 50 wallet credit to request a refund. Confirm the original payment-method destination, request status, and expected refund date.
20. Review **Payment history** in the parent portal and the invoice, dashboard, reconciliation, and notification records in the school portal. Confirm that paid amounts, remaining balances, wallet activity, and totals agree in both interfaces.
21. Open **Parent record search** in the school portal, search for `12345678910`, and verify the combined parent, student, invoice, and payment history.
22. Restart the application when a clean test dataset is needed; all in-memory changes return to their seeded state.

## Integrated behavior

- Existing active Virtual IBANs are reused, so repeat provisioning is safe.
- Confirmed transactions count toward collected values; pending transactions do not.
- Data is stored in memory and resets when the API server restarts.
- Parent authentication and Checkout sessions are stored by the backend.
- Checkout never displays success before the backend receives and verifies the provider credit.
- Only one Checkout session can be active for a parent at a time; sessions expire automatically.
- Partial payments keep the invoice open with its verified remaining amount.
- Overpayments are never silently moved to another fee. Excess value is held in the parent wallet until the parent allocates it or requests a refund.
- Wallet allocations and refund requests notify both the parent and school.
- Both interfaces poll the shared backend so invoice, payment, wallet, and notification changes appear without a manual refresh.
- Generated provider references use non-sensitive aliases rather than the real Virtual IBAN or parent National ID. The format is `PROVIDER-VRxxxxxx-INVOICE-PRxxxxxx-Pnn`, where `Pnn` increments for each confirmed payment against the same invoice.

## Provider callback

The backend accepts signed provider credit notifications at `POST /api/provider/webhooks/credits`.
The provider sends an `x-provider-signature` containing the HMAC-SHA256 signature of the exact JSON request body. Configure the signing secret with `PROVIDER_WEBHOOK_SECRET`. Duplicate provider transaction IDs are idempotent and do not create a second payment or reconciliation effect.

## Production build

Run `npm run build`. The compiled frontend is written to `dist`.

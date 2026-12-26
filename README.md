# Zorbit Ledger demo

The online shop book from Zorbit Technology. A shop records its stock, sales and debts from any phone or computer, and the owner sees the profit. Each shop has its own records and its own logins.

![Today's sales, money received, profit and debts](docs/screenshots/today.png)

*All pictures show made-up sample shops.*

**Try it: [zorbit-ledger.vercel.app](https://zorbit-ledger.vercel.app/)**

| Log in as | Email | Password |
| --- | --- | --- |
| Owner | `owner@example.com` | `ledger-owner` |
| Staff | `staff@example.com` | `ledger-staff` |

These open only the demo, which runs in your own browser. They don't open any real shop.

![The demo's login page, showing both logins](docs/screenshots/login.png)

Go straight to the [grocery shop](https://zorbit-ledger.vercel.app/?shop=grocery) or the [building materials shop](https://zorbit-ledger.vercel.app/?shop=building).

## What it does

**Sell by the piece or by the carton.** Buy noodles in cartons of 40, then sell a carton, a few pieces, or both in one sale. Stock is always counted in pieces, and cost and profit are worked out for you.

![A sale with one carton, two loose pieces and a mudu of beans](docs/screenshots/sell.png)

| Goods and prices | Expiry warnings | IMEI for each phone |
| --- | --- | --- |
| ![Products with carton prices and expiry dates](docs/screenshots/phone-products.png) | ![Goods expired or expiring soon](docs/screenshots/phone-expiry.png) | ![Choosing the IMEI of the phone being sold](docs/screenshots/phone-imei.png) |

| Receipts on WhatsApp | Who owes you |
| --- | --- |
| ![A finished sale with a button to send the receipt](docs/screenshots/phone-receipt.png) | ![Customers who owe, with how long and how much](docs/screenshots/phone-debts.png) |

- **Stock:** opening stock, new stock from suppliers, corrections with a reason, and a full history. Warns when goods run low.
- **Barcodes:** scan with the phone camera, or a USB scanner on a computer.
- **Expiry dates:** warns 30 days ahead and counts the soonest date first. One tap takes thrown-away goods out of stock.
- **IMEI and serial numbers:** one for each item sold. Search a number later to see when it was sold and to whom.
- **Debts:** part payments, how long each debt has waited, and WhatsApp reminders.
- **Returns and cancelled sales:** goods, money and debts all go back correctly.
- **Staff logins:** staff see only their own sales, and never the cost prices.
- **Reports:** sales, profit, best sellers and returns for any dates, with downloads for Excel.

![Reports for three months](docs/screenshots/reports.png)

It needs an internet connection to record a sale. If the connection drops halfway, trying again never records the sale twice.

## Things to try

1. Log in as the owner and look at today's profit.
2. Sell a phone and pick its IMEI, then open the WhatsApp receipt.
3. Sell something to a customer who pays only part, then find the debt under Debts.
4. Log out and log in as staff. The profit and cost prices are gone.
5. Change the shop to Grocery at the top, and sell a carton and two pieces together.

## How the demo works

The whole shop runs inside your browser, on the same rules as the real product. There is no server and nothing is saved, so refreshing the page starts it again.

`site/` holds the finished demo. To run it on your own computer:

```bash
npx serve -s site
```

The product's source code is private.

## Get it for your shop

[Message Zorbit Technology on WhatsApp](https://wa.me/message/46GKY26SZUWDL1) or visit [zorbittechnology.com.ng](https://www.zorbittechnology.com.ng/zorbit-ledger).

Copyright 2026 Zorbit Technology. You may try the demo and share its link. All other rights are reserved.

---
title: "請求書 vs 領収書: Japanese invoices and receipts for Shopify stores"
description: When to issue a 請求書 or a 領収書, what Japan's Qualified Invoice System requires, and how to switch the title automatically by payment status in Shopify.
pubDate: 2026-12-07
author: EZ Order team
tags:
  - Japan
  - Compliance
  - Invoices
cover:
  src: ../../assets/uploads/cover-japanese-invoice-receipt.webp
  alt: A Japanese 領収書 receipt with a 10% and 8% consumption tax breakdown, in front of a 請求書 invoice
draft: false
---
If you sell to customers in Japan, one "invoice" is not enough. Japanese businesses expect a **請求書** (*seikyūsho*, invoice) before they pay and a **領収書** (*ryōshūsho*, receipt) after they pay. Many also need the document to meet the **Qualified Invoice System** (インボイス制度) to claim back consumption tax.

Shopify's own order printer gives every order the same title. This article explains the difference between the two documents, what a qualified invoice must contain, and how to make your Shopify documents switch between 請求書 and 領収書 on their own.

> **Disclaimer:** this is general information, not tax or legal advice. Confirm the rules for your business with a Japanese tax accountant (税理士) or the National Tax Agency.

## 請求書 and 領収書: what is the difference?

| | 請求書 (invoice) | 領収書 (receipt) |
|---|---|---|
| Purpose | Asks the customer to pay | Proves the payment was received |
| When it is issued | Before payment, for example with bank transfer or deferred payment | After payment |
| Typical wording | 下記の通りご請求申し上げます | 上記正に領収いたしました |
| Who asks for it | Business buyers paying on terms | Buyers who need proof for expense claims or bookkeeping |

The same order can need both. A company that pays by bank transfer (銀行振込) first receives a 請求書, then asks for a 領収書 once the money arrives. A customer who paid by card at checkout only needs the 領収書.

Sending a document titled 請求書 for an order that is already paid confuses customers. Many will ask support for a receipt, and some accounting teams will not accept the invoice as proof of payment.

## The Qualified Invoice System in brief

Since **1 October 2023**, a business buyer in Japan can only deduct the consumption tax it paid (仕入税額控除) if it keeps a **qualified invoice** (適格請求書) from a registered seller. Sellers register with the National Tax Agency and receive a registration number in the format **T + 13 digits**, for example `T1234567890123`.

A qualified invoice must show:

1. **The seller's name and registration number.**
2. **The transaction date.**
3. **A description of the goods or services**, with items taxed at the reduced 8% rate clearly marked (for example with ※ and a note such as 軽減税率対象).
4. **The total amount for each tax rate** (10% and 8%), and the rates themselves.
5. **The consumption tax amount for each rate.**
6. **The buyer's name.**

Rounding is done **once per tax rate per invoice**, not on each line item.

### Simplified qualified invoices for retail

Retailers, restaurants and other businesses that sell to many unspecified customers can issue a **simplified qualified invoice** (適格簡易請求書). It may leave out the buyer's name, and it needs either the tax rate or the tax amount for each rate, rather than both. Online stores selling to consumers usually fall into this group, but check with your accountant if you mainly sell to businesses.

### A receipt can be a qualified invoice

The law cares about the contents, not the title. A 領収書 that contains all the fields above counts as a qualified invoice. That is why most Japanese stores print their registration number and the tax breakdown on both documents.

## Revenue stamps: why a PDF receipt helps

A **paper** receipt for ¥50,000 or more (counted before tax when the tax is shown separately) needs a revenue stamp (収入印紙). The stamp costs from ¥200 upward and must be cancelled with a seal.

A receipt that you send as a **PDF**, by email or as a download, is generally not treated as a taxable document under the Stamp Tax Act, so no stamp is needed. For an online store, issuing receipts electronically avoids both the cost and the paperwork.

## Customer names: family name first, with 様

Japanese documents print the family name first, followed by the honorific **様** (*sama*): 山田 太郎 様, not Taro Yamada. Companies are addressed with **御中** instead. Shopify stores a first and last name separately, and most invoice templates print them in Western order with no honorific, which looks careless to a Japanese customer.

## How to set this up with EZ Order Printer

EZ Order Printer can switch the document title, the PDF file name and the storefront download button by each order's payment status. The steps below are a summary; the [Japanese invoices guide](https://docs.ezorder.io/templates/japanese-invoices) in our help center has every option in detail.

### 1. Turn on the receipt title

In **Settings > Printing & Download**, tick **Use "Receipt" as the invoice title** and choose which payment statuses count as paid. The default is **Paid**, **Partially refunded** and **Refunded**. Orders in those statuses print 領収書. Everything else, such as orders awaiting a bank transfer, keeps 請求書.

The title follows the order's current status, so if you print the invoice again after the transfer arrives, it shows 領収書.

### 2. Check the Japanese wording

On the **Translation** page (app menu in the Shopify admin sidebar), select **Japanese (ja)**. The titles 請求書 and 領収書 and the button labels 請求書をダウンロード and 領収書をダウンロード are filled in already. Change any of them if your business uses different wording, for example 納品書兼請求書.

### 3. Print names the Japanese way

In the same Translation page, set **Customer name format** for Japanese to:

```text
{{lastName}} {{firstName}} 様
```

Japanese documents then print 山田 太郎 様. Other languages keep their own format, so English invoices still read Taro Yamada. The pattern also applies to the customer name in your automatic emails.

### 4. Show your registration number and tax breakdown

Enter your `T` number in **Settings > Store information > Registration number**, then turn on the registration number in the template editor. The totals section lists each tax line with its rate, so orders that mix 10% and 8% items show both. Because Shopify calculates the tax, check how your tax settings round before you rely on the totals for qualified invoices.

### 5. Let customers download the right document

Customers see a download button on the thank-you page and in their account. While the receipt title is on, the button reads 領収書をダウンロード for paid orders and 請求書をダウンロード for unpaid ones. The file name follows too: `receipt-1001.pdf` or `invoice-1001.pdf`.

## Checklist for Japanese orders

- Receipt title is on, and the statuses that count as paid match how you take payments
- Orders paid by bank transfer or deferred payment print 請求書 until the payment is recorded
- Registration number (`T` + 13 digits) appears on both documents
- Each tax rate shows its own total and tax amount, with reduced-rate items marked
- Customer names print family name first with 様
- Barcodes that contain the customer name use **QR code**, because CODE128 cannot encode Japanese characters
- Receipts go out as PDFs, so no revenue stamp is needed

## Frequently asked questions

### Can one order have both a 請求書 and a 領収書?

Yes. Print or send the 請求書 while the order is unpaid. Once you record the payment in Shopify, the same order prints as 領収書.

### Does the receipt title change packing slips or refund documents?

No. Only the invoice document switches. Packing slips, refund documents and draft order quotes keep their own titles.

### Is a PDF receipt valid in Japan?

A PDF receipt is commonly accepted, and the Electronic Bookkeeping Act sets out how businesses must store documents they receive electronically. If a customer insists on a paper original, print the PDF and add a revenue stamp when the amount requires one.

### Do I need a qualified invoice if I only sell to consumers?

Consumers cannot claim back consumption tax, so they rarely ask for one. If any of your buyers are businesses, registering and printing your `T` number lets them claim the tax and makes your store easier to buy from.

---

Selling to Japan? [Install EZ Order Printer](https://apps.shopify.com/ez-order-printer) and let every order print as 請求書 or 領収書 automatically. It's free during early access.

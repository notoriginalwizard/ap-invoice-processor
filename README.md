# AP Invoice Processor

An automation that takes an invoice PDF, reads it, checks it, records it, and posts it into QuickBooks, with a human review step for anything that looks off. Built in n8n.

## The problem it solves

Bookkeeping teams spend hours every week typing invoice details into their accounting system by hand. It is slow, and it is easy to fat-finger a number or miss a duplicate. This workflow does that data entry automatically and flags the ones a human should actually look at.

## What it does

A person uploads an invoice PDF through a simple form. From there the workflow:

1. Pulls the text out of the PDF.
2. Sends it to an LLM that returns clean structured data: vendor, invoice number, dates, amounts, tax, line items, a suggested expense category, and a confidence level.
3. Checks the math actually adds up (subtotal plus tax equals total).
4. Checks for duplicates so the same invoice cannot be entered twice.
5. Decides what to do next. Clean, confident invoices are marked Approved. Anything with low confidence or math that does not add up is marked Needs Review.
6. Saves every invoice to an Airtable table as a working record.
7. Posts the invoice into QuickBooks Online as a bill.

## The stack

- n8n for the orchestration
- An LLM (Groq, Llama 3.3) for reading the invoice
- Airtable as the review and record layer
- QuickBooks Online for the accounting system

## Why two places to store data

Airtable is the working layer where invoices land, get a status, and can be reviewed by a person. QuickBooks is the book of record where approved bills actually live. Splitting them keeps a review step in front of the real accounting system, which is how a real AP process is set up.

## Notes

This is a working prototype built on sample invoices and a QuickBooks sandbox company. The extraction is prompted to transcribe values exactly as printed rather than correcting them, so the validation layer can catch genuine discrepancies.

## Screenshots

See the screenshots folder for the workflow, the Airtable records, and the resulting bills inside QuickBooks.

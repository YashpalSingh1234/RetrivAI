# RetrivAI — Enterprise AI Copilot

## 1. Project tasks

### Workspace and data access

- [ ] Support sign-in, separate company workspaces and user roles.
- [ ] Let admins manage who can view data, approve actions and change settings.
- [ ] Connect PDFs, scanned documents, CSV, Excel, a business database and Google Drive.
- [ ] Show which sources are ready, outdated or failed. Support updates and removal.
- [ ] Keep each workspace's documents, conversations, reports and actions private.

### Document assistant

- [ ] Answer questions across multiple documents, including scanned pages and tables.
- [ ] Support follow-up questions in English and Hindi, including questions about Portuguese reviews.
- [ ] Show the source document, page and supporting passage for each answer.
- [ ] Compare policy versions and identify which version applied on a given date.
- [ ] Flag conflicting evidence and say when the answer cannot be verified.

### Business analytics

- [ ] Answer plain-language questions about orders, payments, products, sellers and deliveries.
- [ ] Compare sales, delivery delays and customer ratings across periods, regions and categories.
- [ ] Show charts, supporting records and the filters used for each result.
- [ ] Combine transaction records, customer reviews and internal reports to investigate trends.
- [ ] Distinguish observed trends from possible explanations.
- [ ] Export filtered results as CSV and summary reports as PDF.

### Customer support

- [ ] Classify tickets by issue, urgency and status.
- [ ] Show the relevant order, payment, delivery history, review and previous conversations together.
- [ ] Check refund eligibility against the applicable policy and explain the decision with evidence.
- [ ] Find all unresolved complaints that qualify for a refund.
- [ ] Draft customer replies and escalate ambiguous cases to a human reviewer.

### Workflow automation

- [ ] Prepare a daily or weekly summary of unresolved high-priority tickets.
- [ ] Let a reviewer inspect, edit, approve or reject a proposed action.
- [ ] Send approved updates through Gmail or Slack and record the outcome.
- [ ] Show failed actions and allow retries without duplicate messages.
- [ ] Keep an audit history of requests, approvals and completed actions.

### Evaluation and monitoring

- [ ] Check whether the assistant retrieved the right evidence and cited it correctly.
- [ ] Measure answer accuracy, unsupported claims and correct handling of missing information.
- [ ] Check numerical results, refund decisions, tool choices and completed actions against verified answers.
- [ ] Test whether restricted information or unapproved actions can slip through.
- [ ] Track response time, token usage, cost, failures and user feedback.
- [ ] Compare versions on the same test cases and show which answers improved or regressed.

### Portfolio and interview deliverables

- [ ] Prepare a demo workspace with fictional business data that visitors can explore.
- [ ] Record a short Upwork demo showing a delayed order, the relevant refund clause and a reply awaiting approval.
- [ ] Prepare an analytics demo comparing late deliveries and customer ratings across two periods.
- [ ] Write a case study with measured results, one failed example and the effect of a change.
- [ ] Prepare an interview walkthrough covering design decisions, trade-offs and remaining limitations.

## 2. Dataset to obtain

**Source** — [Brazilian E-Commerce Public Dataset by Olist on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Use this single collection for the historical e-commerce records. Start with a sample of 5,000 orders and the related records from the other tables.

| Source file | Data to use |
| --- | --- |
| `olist_orders_dataset.csv` | Order status, purchase dates, estimated and actual delivery dates |
| `olist_order_items_dataset.csv` | Products, sellers, prices and freight charges per order |
| `olist_order_payments_dataset.csv` | Payment methods, installments and amounts |
| `olist_order_reviews_dataset.csv` | Ratings and available customer comments |
| `olist_customers_dataset.csv` | Customer identifiers, cities and states |
| `olist_products_dataset.csv` | Product categories and attributes |
| `olist_sellers_dataset.csv` | Seller identifiers and locations |
| `olist_geolocation_dataset.csv` | ZIP code prefixes and geographic coordinates |
| `product_category_name_translation.csv` | Portuguese-to-English product category names |

- [ ] Check the dataset license before using any original records in a public or commercial demo. Use independently created fictional records for the public demo if permission is unclear.

## 3. Datasets to create

The quantities below are starting targets. Label fictional records and derived reports separately from original Olist data. Keep related order, customer, ticket and policy IDs consistent.

| Dataset | Initial target | What to include |
| --- | ---: | --- |
| Fictional company policies | 5 PDFs | Delivery, refunds, returns, cancellations and escalation. Include effective dates, exceptions and a superseded version of one policy. |
| Support tickets | 200 | Order reference, complaint, priority, status, assigned agent and resolution history. Include complaints with no review. |
| Support conversations and emails | 100 threads | Follow-ups, internal notes, escalation requests and customer replies linked to tickets. |
| Sample invoices | 500 | Order items, prices, freight and totals. Include scanned examples and multi-page tables. |
| Refund and approval history | 50 cases | Eligible, ineligible, pending, approved, rejected and already refunded orders. |
| Staff and access permissions | 2 workspaces, 10 users | Fictional support agents, analysts, managers and admins with different access rights. |
| Monthly business reports | 6 months | Sales, delivery performance, ratings and ticket summaries derived from the selected records. |
| Meeting notes | 10 | Fictional discussions of trends, proposed explanations and follow-up actions. |
| Public demo records | 20 orders | Independently invented customers, orders, invoices, complaints and expected decisions for the portfolio demo. |

### Verified evaluation dataset — first 100 cases

| Case type | Count | Expected result to record |
| --- | ---: | --- |
| Document questions | 20 | Correct answer, document, page and supporting clause |
| Business analytics | 20 | Verified number or result rows, date range and filters |
| Questions combining policies, orders and tickets | 20 | Matching order IDs, policy version and eligibility decision |
| Missing or conflicting evidence | 10 | Expected clarification, uncertainty or escalation |
| Access restrictions | 10 | Allowed or denied result for the selected user and workspace |
| Workflow actions | 10 | Expected action, approval state and permitted outcome |
| Multilingual and scanned documents | 10 | Verified meaning, extracted values and source location |
| **Total** | **100** | |

- [ ] Verify each expected answer independently of RetrivAI's output.
- [ ] Reserve 20 of the 100 cases for the final comparison and keep them out of tuning.
- [ ] Keep expected answers separate from searchable business documents.

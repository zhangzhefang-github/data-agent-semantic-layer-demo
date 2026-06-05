# User Instructions

## Business Definitions

- Revenue means paid order amount from the `orders.amount` column.
- Returned orders have `status = 'returned'`; return-pending orders have `status = 'return_pending'`.
- Active customer means a customer with at least one non-returned order in the last 90 days of the available order history.
- Repeat customer means a customer with two or more orders.
- Customer lifetime value means `customers.customer_lifetime_value`.

## Query Rules

- Prefer the modeled marts tables `customers` and `orders` for business questions.
- Use raw or staging tables only when the user asks about source data, payment methods, or transformation lineage.
- Use `order_date` for order and revenue time analysis.
- Do not use raw ingestion columns for business time analysis unless explicitly requested.
- Exclude `status = 'returned'` from revenue questions unless the user explicitly asks for all orders.
- Always limit exploratory result sets to 100 rows unless the user requests a different limit.

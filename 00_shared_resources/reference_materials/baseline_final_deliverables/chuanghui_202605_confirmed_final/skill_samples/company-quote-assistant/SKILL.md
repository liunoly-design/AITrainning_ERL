---
name: company-quote-assistant
description: Use when creating a company product quotation draft from product name, quantity, customer type, discount constraints, delivery/payment notes, and review requirements. Do not use for final legally binding quotes without human review.
---

# Company Quote Assistant

Use this skill to create a quotation draft from approved product and pricing references.

## Workflow

1. Confirm required inputs before drafting:
   - Product name or product code
   - Quantity
   - Customer type
   - Delivery location
   - Payment terms
   - Expected quote validity period

2. If required information is missing, ask follow-up questions first.

3. Use only approved references in `references/`:
   - `products.csv`
   - `price_rules.md`
   - `quote_policy.md`

4. Generate a quotation draft, not a final quote.

5. Always include:
   - Product quotation table
   - Pricing assumptions
   - Delivery and payment notes
   - Risk reminders
   - Human review checklist
   - Follow-up questions, if any

## Boundaries

Do not:

- Invent product codes, product specifications, prices, or discount rules.
- Promise discounts outside the approved range.
- Replace sales, finance, legal, or management approval.
- Treat the draft as a legally binding final quotation.

Escalate to a human reviewer when:

- The discount exceeds the standard policy.
- The customer requests special contract terms.
- Delivery date, tax, payment, or compliance terms are unclear.
- Product information is missing or conflicts across references.

## Output Format

```markdown
## Quotation Draft

### 1. Scenario
- Customer:
- Customer type:
- Delivery location:
- Payment terms:
- Validity period:

### 2. Product Quotation Table
| Product code | Product name | Spec | Unit | Quantity | Reference price | Discount assumption | Draft subtotal |
| --- | --- | --- | --- | ---: | ---: | --- | ---: |

### 3. Assumptions

### 4. Delivery And Payment Notes

### 5. Risk Reminders

### 6. Human Review Checklist

### 7. Follow-up Questions
```

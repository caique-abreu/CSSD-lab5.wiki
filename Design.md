# Design

[Back to Wiki Home](./Home)

## User Stories & Acceptance

### Context
Our website helps older people shop online without getting confused.

### Content
#### 1. Search
As a shopper, I want to find products easily.
- Given a product name, when I search, then matching products appear.
- Given no matches, when I search, then I see “No products found”.

#### 2. Product details
As a shopper, I want clear product information.
- Given a product, when I open it, then I see its name, picture, price, and description.
- Given a description, when I read it, then the words are easy to understand.

#### 3. Mobile buttons
As a mobile user, I want large buttons.
- Given a mobile screen, when I browse, then the buttons are easy to tap.
- Given items to buy, when I review checkout, then I see the total price.

#### 4. Returns
As a shopper, I want to return items easily.
- Given an item to buy, when I check its details, then I can find the return policy.
- Given a purchased item, when I start a return, then I see simple instructions.

#### 5. Confirmation
As a shopper, I want to know my order went through.
- Given a successful order, when checkout finishes, then I see “Order confirmed”.
- Given a confirmed order, when I view it, then I see the order number, items, and delivery information.

### Decisions
- Keep the five stories from Lab 2 - Caique, October 20, 2026.

### Next Steps
- [ ] Check these stories with the prototype (Caique, date: not set).

## Architecture & Components

### Context
The website will have simple pages with only the main buttons and information.

### Content
- Home: a search box and product results.
- Product page: picture, name, price, and description.
- Checkout: cart, delivery, payment, and final review.
- Confirmation: order number, items, and delivery information.
- Returns: a clear policy and easy instructions.
- Use large text, large buttons, and clear colours.

Now: simple layout, search, and checkout. Next: Help and category filters. Later: voice search and recommendations.

### Decisions
- Follow the three Lab 2 prototype frames - Caique, October 20, 2026.
- The coding tools have not been chosen yet.

### Next Steps
- [ ] Make checkout easier to find (Caique, date: not set).

## Data & Content

### Context
Shoppers need clear information before and after buying something.

### Content
- Products: name, picture, price, and a short description.
- Cart: selected items, quantities, and total price.
- Checkout: delivery information and a payment summary.
- Confirmation: “Order confirmed”, order number, items, and delivery information.
- Returns: a clear policy and simple steps.
- Use short sentences and easy words. Use made-up details in the prototype.

### Decisions
- Use the information listed in Lab 2 - Caique, October 20, 2026.
- Data storage and payment setup still need to be decided.

### Next Steps
- [ ] Add sample products and return instructions (Caique, date: not set).

## Risks & Constraints

### Context
Older shoppers may struggle with small text, too many buttons, and confusing checkout steps.

### Content
- Too many options: remove buttons and information we do not need.
- Small text: use large text and buttons with clear colours.
- Hard-to-find checkout: make the checkout button bigger and clearer.
- Confusing steps: show what to do next.
- Unclear order status: show a clear confirmation message.
- Limited time: focus on the main features first.

The Lab 2 tester understood the product pictures and prices, but struggled to find checkout.

### Decisions
- Keep the clear product information and improve checkout - Caique, October 20, 2026.

### Next Steps
- [ ] Update checkout and ask someone to try it again (Caique, date: not set).

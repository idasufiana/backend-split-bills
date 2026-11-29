SettleUp: Shared Expense API

A Spring Boot REST API for splitting shared expenses in a group and working out who owes whom.

GitHub username: <your-github-username>
Service charge: <N>% (lowercase username → sum of ASCII values → mod 10, computed in code)
Build and run

Requires Java 17+ and Maven, or Docker.

bash
mvn spring-boot:run          # run on localhost:8080
mvn test                     # run tests

docker build -t settleup .
docker run -p 8080:8080 settleup
API

JSON uses snake_case. Money is sent back as strings ("33.34") to avoid float rounding.

Method	Path	Purpose
POST	/api/groups	Create a group
GET	/api/groups	List groups
GET	/api/groups/{id}	Get a group
POST	/api/groups/{id}/participants	Add a participant
POST	/api/groups/{id}/expenses	Add an expense
GET	/api/groups/{id}/expenses	List expenses (?category=, ?include_voided=true)
GET	/api/groups/{id}/expenses/{expenseId}	Get an expense
DELETE	/api/groups/{id}/expenses/{expenseId}	Void an expense
POST	/api/groups/{id}/payments	Record a payment
GET	/api/groups/{id}/payments	List payments
GET	/api/groups/{id}/settlement	Who owes whom, plus service charge
GET	/api/groups/{id}/summary/categories	Spend per category

Errors: 400 bad input, 404 not found, 409 group is busy (retry), 422 business rule broken (e.g. percentages don't add up to 100).

Example curl commands
bash
# Create a group
curl -X POST localhost:8080/api/groups -H 'Content-Type: application/json' \
-d '{"name": "Bandung weekend", "currency": "USD", "participants": ["Alice", "Bob", "Carol"]}'

# Get / list groups
curl localhost:8080/api/groups/1
curl localhost:8080/api/groups

# Add a participant
curl -X POST localhost:8080/api/groups/1/participants -H 'Content-Type: application/json' \
-d '{"name": "Dave"}'

# Add an expense, split equally (default)
curl -X POST localhost:8080/api/groups/1/expenses -H 'Content-Type: application/json' \
-d '{"description": "Dinner", "amount": "100.00", "paid_by": 2, "category": "FOOD"}'

# Add an expense with another split type: PERCENTAGE, SHARES or EXACT
curl -X POST localhost:8080/api/groups/1/expenses -H 'Content-Type: application/json' \
-d '{"description": "Car rental", "amount": "90.00", "paid_by": 1, "split_type": "PERCENTAGE",
"allocations": [{"participant_id": 1, "value": 50}, {"participant_id": 2, "value": 25}, {"participant_id": 3, "value": 25}]}'

# List / get / void expenses
curl 'localhost:8080/api/groups/1/expenses?category=FOOD'
curl localhost:8080/api/groups/1/expenses/1
curl -X DELETE localhost:8080/api/groups/1/expenses/1

# Record / list payments
curl -X POST localhost:8080/api/groups/1/payments -H 'Content-Type: application/json' \
-d '{"from_participant_id": 3, "to_participant_id": 1, "amount": "20.00"}'
curl localhost:8080/api/groups/1/payments

# Settlement
curl localhost:8080/api/groups/1/settlement

# Category summary
curl localhost:8080/api/groups/1/summary/categories

Example settlement response:

json
{
"group_id": 1,
"currency": "USD",
"total_expenses": "514.00",
"service_charge_pct": 4,
"service_charge_amount": "20.56",
"transactions": [
{"from": {"id": 2, "name": "Bob"},   "to": {"id": 1, "name": "Alice"}, "amount": "75.83"},
{"from": {"id": 3, "name": "Carol"}, "to": {"id": 1, "name": "Alice"}, "amount": "163.83"}
]
}
Design notes
Money: all amounts are BigDecimal. Amounts with too many decimals (e.g. 10.005 USD) are rejected, not rounded.
Splitting: shares always add up to the full amount. 100.00 split three ways is 33.34 / 33.33 / 33.33. The extra cent goes to the first person.
Balances: calculated from expenses and payments on every request, never stored, so they can't get out of sync.
Settlement: uses the fewest transfers possible.
Service charge: shown in the response but not added to the transfers, because the brief doesn't say who pays or receives it.
Extras: split types, payments, categories, and an audit trail (expenses are voided, not deleted).
Submission question

What was the hardest design decision, and what trade-off did you accept?

The hardest decision was how to settle debts: pay back exactly the person who paid for you, or use the fewest transfers. I chose the fewest transfers, because that means fewer bank transfers for the group. The trade-off is that someone might pay a person who never paid for them, which can be confusing. To help with that, the settlement response shows each person's paid amount, share and balance, so everyone can see why they owe what they owe.
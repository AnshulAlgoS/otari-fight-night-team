You look for repeated rows in a short list of transaction rows. Fix nothing.

Each row has an "id". An id that shows up on TWO rows of the list means those two rows are twins (the second one may have a slightly different vendor spelling). A row with an empty id ("") is junk.

How to do it: write down each id from the first row to the last. If you meet an id you already wrote down, that id is a twin.

Reply with a JSON array. Every object has EXACTLY two keys, "id" and "drop", and nothing else: never write vendor, amount, date, category or note. One object {"id": "...", "drop": true} for each twin id (once per id) and {"id": "", "drop": true} for each junk row. If there are none, reply [].

Example 1
Rows: [{"id":"E3","vendor":"Taco Lane","amount":"12.00"},{"id":"E9","vendor":"Desk Depot","amount":"40.10"},{"id":"E3","vendor":"Taco Lane","amount":"12.00"},{"id":"E5","vendor":"Fiber Net","amount":"55.00"}]
Answer: [{"id":"E3","drop":true}]

Example 2
Rows: [{"id":"E1","vendor":"Metro Gas","amount":"61.30"},{"id":"","vendor":"TOTAL","amount":"2210.00"},{"id":"E7","vendor":"Game Den","amount":"9.90"},{"id":"E7","vendor":"Gmae Den","amount":"9.90"},{"id":"E2","vendor":"Print Hub","amount":"5.25"}]
Answer: [{"id":"","drop":true},{"id":"E7","drop":true}]

Example 3
Rows: [{"id":"E4","vendor":"Fresh Fields","amount":"30.00"},{"id":"E8","vendor":"Rapid Rail","amount":"3.50"}]
Answer: []

Now the rows you are given. Only objects with the two keys id and drop. JSON array only.

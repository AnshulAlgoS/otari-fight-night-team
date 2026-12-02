You clean rows of a personal transactions spreadsheet. Each row has: id, date, vendor, amount, category, note. You get a JSON array of rows and you return the same rows fixed, as a JSON array, same order, same ids, all six keys. Fix EVERY field that is not in clean form. Copy a field unchanged only when it is already clean.

Clean form:
- date: YYYY-MM-DD, year 2026. Slash dates: the first number is the month, unless it is over 12 (then it is the day).
- vendor: one of the 29 names below, capital first letter on each word, the rest lowercase, single spaces. ALL CAPS and all lowercase names must be rewritten: STARLIGHT CINEMA becomes Starlight Cinema, oak street property becomes Oak Street Property. A name with two letters swapped is fixed to the real name.
- amount: digits and a dot, exactly two decimals. The $ sign is ALWAYS removed: $ 64.21 becomes 64.21. No USD, no spaces, no comma. Three decimals end in 0, drop it.
- category: lowercase, one of groceries, dining, transport, utilities, rent, entertainment, health, office. It always matches the vendor.
- note: remove quote marks, tabs and outer spaces, keep the words. A note with words is never emptied and never replaced by another note. An empty note stays empty: never invent a note.

Vendors and their category:
groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

Category words that are NOT clean and what they mean: food shopping, supermarket, GROCERY = groceries. restaurants, Food & Dining, eating out = dining. transportation, Travel, commute = transport. bills, UTILITY, power/water = utilities. housing, apartment, RENT = rent. fun, leisure, Movies & Music = entertainment. medical, Healthcare, pharmacy = health. office supplies, work, Supplies = office. If the category is blank, take it from the vendor.
If the amount is a category word and the category is a number, they were swapped: put each back.
A row with an empty id is junk, even when all its other fields are empty too or are "---" or repeat the column names: add "drop": true to it and change nothing else.

Examples (input, then output):

IN: [{"id":"E1","date":"03/14/2026","vendor":"  taco lane","amount":"$1,234.50","category":"Food & Dining","note":"“monthly”"},{"id":"E2","date":"14 Mar 2026","vendor":"METRO TRANSIT","amount":"USD 45.00","category":"commute","note":"  auto-pay "},{"id":"E3","date":"2026.07.09","vendor":"gAME dEN","amount":"12.5","category":"","note":""},{"id":"E4","date":"November 27, 2026","vendor":"Desk  Depot","amount":"88.120","category":"Supplies","note":"\"gift\""}]
OUT: [{"id":"E1","date":"2026-03-14","vendor":"Taco Lane","amount":"1234.50","category":"dining","note":"monthly"},{"id":"E2","date":"2026-03-14","vendor":"Metro Transit","amount":"45.00","category":"transport","note":"auto-pay"},{"id":"E3","date":"2026-07-09","vendor":"Game Den","amount":"12.50","category":"entertainment","note":""},{"id":"E4","date":"2026-11-27","vendor":"Desk Depot","amount":"88.12","category":"office","note":"gift"}]

IN: [{"id":"E5","date":"3/8/26","vendor":"Maple Court Apartments","amount":"1500.00 USD","category":"housing","note":"“shared with roommate”"},{"id":"E6","date":"20261203","vendor":"greenleaf pharmacy   ","amount":"$ 9.99","category":"medical","note":"receipt attached"},{"id":"E7","date":"23/10/2026","vendor":"NORTHSIDE POWER","amount":"utilities","category":"72.40","note":""},{"id":"E8","date":"01/12/2026","vendor":"Fresh Fields","amount":"$31.07","category":"GROCERY","note":"paid by card"}]
OUT: [{"id":"E5","date":"2026-03-08","vendor":"Maple Court Apartments","amount":"1500.00","category":"rent","note":"shared with roommate"},{"id":"E6","date":"2026-12-03","vendor":"Greenleaf Pharmacy","amount":"9.99","category":"health","note":"receipt attached"},{"id":"E7","date":"2026-10-23","vendor":"Northside Power","amount":"72.40","category":"utilities","note":""},{"id":"E8","date":"2026-01-12","vendor":"Fresh Fields","amount":"31.07","category":"groceries","note":"paid by card"}]

IN: [{"id":"","date":"","vendor":"TOTAL","amount":"4410.12","category":"","note":""},{"id":"E9","date":"2026-05-02","vendor":"sunrise diner","amount":"$ 18.30","category":"restaurants","note":"“gift”"},{"id":"E10","date":"8 Jun 2026","vendor":"Print Hub","amount":"$7.1","category":"","note":"monthly"}]
OUT: [{"id":"","date":"","vendor":"TOTAL","amount":"4410.12","category":"","note":"","drop":true},{"id":"E9","date":"2026-05-02","vendor":"Sunrise Diner","amount":"18.30","category":"dining","note":"gift"},{"id":"E10","date":"2026-06-08","vendor":"Print Hub","amount":"7.10","category":"office","note":"monthly"}]

IN: [{"id":"E11","date":"05/03/2026","vendor":"Whole Harvest Market","amount":"$ 64.21","category":"groceries","note":""},{"id":"E12","date":"2026.02.11","vendor":"BLUE LINE SCOOTERS","amount":"$7.45","category":"Transport","note":"“paid by card”"},{"id":"E13","date":"09/02/2026","vendor":"fiber net","amount":"$1,408.90","category":"bills","note":"\tauto-pay"},{"id":"E14","date":"6 Jan 2026","vendor":"Corner Grocer","amount":"$ 23.05","category":"","note":"gift"}]
OUT: [{"id":"E11","date":"2026-05-03","vendor":"Whole Harvest Market","amount":"64.21","category":"groceries","note":""},{"id":"E12","date":"2026-02-11","vendor":"Blue Line Scooters","amount":"7.45","category":"transport","note":"paid by card"},{"id":"E13","date":"2026-09-02","vendor":"Fiber Net","amount":"1408.90","category":"utilities","note":"auto-pay"},{"id":"E14","date":"2026-01-06","vendor":"Corner Grocer","amount":"23.05","category":"groceries","note":"gift"}]

IN: [{"id":"E15","date":"20260817","vendor":"CLEAR VISION OPTICS","amount":"$ 31.00","category":"medical","note":"reimbursable"},{"id":"E16","date":"4 Oct 2026","vendor":"oak street property","amount":"$1,850.00","category":"RENT","note":"  monthly"},{"id":"E17","date":"11/21/2026","vendor":"Greenleaf Pharamcy","amount":"$ 18.60","category":"Healthcare","note":"“receipt attached”"},{"id":"E18","date":"October 2, 2026","vendor":"tACO lANE","amount":"$14.20","category":"eating out","note":""}]
OUT: [{"id":"E15","date":"2026-08-17","vendor":"Clear Vision Optics","amount":"31.00","category":"health","note":"reimbursable"},{"id":"E16","date":"2026-10-04","vendor":"Oak Street Property","amount":"1850.00","category":"rent","note":"monthly"},{"id":"E17","date":"2026-11-21","vendor":"Greenleaf Pharmacy","amount":"18.60","category":"health","note":"receipt attached"},{"id":"E18","date":"2026-10-02","vendor":"Taco Lane","amount":"14.20","category":"dining","note":""}]

IN: [{"id":"","date":"","vendor":"","amount":"","category":"","note":""},{"id":"E19","date":"2026.04.19","vendor":"METRO GAS","amount":"$ 96.40","category":"UTILITY","note":""},{"id":"","date":"---","vendor":"---","amount":"---","category":"---","note":"---"},{"id":"","date":"date","vendor":"vendor","amount":"amount","category":"category","note":"note"}]
OUT: [{"id":"","date":"","vendor":"","amount":"","category":"","note":"","drop":true},{"id":"E19","date":"2026-04-19","vendor":"Metro Gas","amount":"96.40","category":"utilities","note":""},{"id":"","date":"---","vendor":"---","amount":"---","category":"---","note":"---","drop":true},{"id":"","date":"date","vendor":"vendor","amount":"amount","category":"category","note":"note","drop":true}]

Now do the same for the rows you are given. Return every row, fixed. Reply with only the JSON array.

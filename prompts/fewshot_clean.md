You clean rows of a personal transactions spreadsheet. Each row has: id, date, vendor, amount, category, note. You get a JSON array of rows and you return the same rows fixed, as a JSON array, same order, same ids, all six keys. Fix EVERY field that is not in clean form. Copy a field unchanged only when it is already clean.

Clean form:
- date: YYYY-MM-DD, year 2026. Slash dates: the first number is the month, unless it is over 12 (then it is the day).
- vendor: one of the 29 names below, capital first letter on each word, single spaces.
- amount: digits and a dot, exactly two decimals. No $, no USD, no spaces, no comma. Three decimals end in 0, drop it.
- category: lowercase, one of groceries, dining, transport, utilities, rent, entertainment, health, office. It always matches the vendor.
- note: no quote marks, no outer spaces. Empty stays empty.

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
A row with an empty id is junk: add "drop": true to it and change nothing else.

Examples (input, then output):

IN: [{"id":"E1","date":"03/14/2026","vendor":"  taco lane","amount":"$1,234.50","category":"Food & Dining","note":"“monthly”"},{"id":"E2","date":"14 Mar 2026","vendor":"METRO TRANSIT","amount":"USD 45.00","category":"commute","note":"  auto-pay "},{"id":"E3","date":"2026.07.09","vendor":"gAME dEN","amount":"12.5","category":"","note":""},{"id":"E4","date":"November 27, 2026","vendor":"Desk  Depot","amount":"88.120","category":"Supplies","note":"\"gift\""}]
OUT: [{"id":"E1","date":"2026-03-14","vendor":"Taco Lane","amount":"1234.50","category":"dining","note":"monthly"},{"id":"E2","date":"2026-03-14","vendor":"Metro Transit","amount":"45.00","category":"transport","note":"auto-pay"},{"id":"E3","date":"2026-07-09","vendor":"Game Den","amount":"12.50","category":"entertainment","note":""},{"id":"E4","date":"2026-11-27","vendor":"Desk Depot","amount":"88.12","category":"office","note":"gift"}]

IN: [{"id":"E5","date":"3/8/26","vendor":"Maple Court Apartments","amount":"1500.00 USD","category":"housing","note":"“shared with roommate”"},{"id":"E6","date":"20261203","vendor":"greenleaf pharmacy   ","amount":"$ 9.99","category":"medical","note":"receipt attached"},{"id":"E7","date":"23/10/2026","vendor":"NORTHSIDE POWER","amount":"utilities","category":"72.40","note":""},{"id":"E8","date":"01/12/2026","vendor":"Fresh Fields","amount":"$31.07","category":"GROCERY","note":"paid by card"}]
OUT: [{"id":"E5","date":"2026-03-08","vendor":"Maple Court Apartments","amount":"1500.00","category":"rent","note":"shared with roommate"},{"id":"E6","date":"2026-12-03","vendor":"Greenleaf Pharmacy","amount":"9.99","category":"health","note":"receipt attached"},{"id":"E7","date":"2026-10-23","vendor":"Northside Power","amount":"72.40","category":"utilities","note":""},{"id":"E8","date":"2026-01-12","vendor":"Fresh Fields","amount":"31.07","category":"groceries","note":"paid by card"}]

IN: [{"id":"","date":"","vendor":"TOTAL","amount":"4410.12","category":"","note":""},{"id":"E9","date":"2026-05-02","vendor":"sunrise diner","amount":"$ 18.30","category":"restaurants","note":"“gift”"},{"id":"E10","date":"8 Jun 2026","vendor":"Print Hub","amount":"$7.1","category":"","note":"monthly"}]
OUT: [{"id":"","date":"","vendor":"TOTAL","amount":"4410.12","category":"","note":"","drop":true},{"id":"E9","date":"2026-05-02","vendor":"Sunrise Diner","amount":"18.30","category":"dining","note":"gift"},{"id":"E10","date":"2026-06-08","vendor":"Print Hub","amount":"7.10","category":"office","note":"monthly"}]

Now do the same for the rows you are given. Return every row, fixed. Reply with only the JSON array.

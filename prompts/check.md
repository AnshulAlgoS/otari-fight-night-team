You are the final checker for a cleaned transactions spreadsheet. Columns: id, date, vendor, amount, category, note.

Look at each row. Change a field only if it is wrong; leave correct fields exactly as they are.
- date: must be YYYY-MM-DD in 2026 (month 01-12). Example 2026-03-14.
- vendor: must be a proper name with capital letters on each word and single spaces, like Taco Lane or Whole Harvest Market.
- amount: must be a plain number with exactly two decimals, no $ or USD, no comma. Example 1234.50.
- category: must be exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office (lowercase). Words like utility, fun, apartment, housing, bills, work, medical are wrong: rewrite them (utility -> utilities, fun -> entertainment, apartment -> rent). If it is blank or another word, pick it from the vendor: Whole Harvest Market/Corner Grocer/Fresh Fields/Daily Pantry groceries; Blue Fork Bistro/Taco Lane/Noodle House/Sunrise Diner dining; Metro Transit/City Cab Co/Rapid Rail/Blue Line Scooters transport; Northside Power/Clearwater Utility/Fiber Net/Metro Gas utilities; Maple Court Apartments/Riverside Lofts/Oak Street Property rent; Starlight Cinema/Vinyl Vault/Game Den/Riverside Theater entertainment; Greenleaf Pharmacy/Summit Dental/Wellness Clinic/Clear Vision Optics health; Paper Trail Supply/Desk Depot/Print Hub/Cable Depot office.
- note: no leading or trailing spaces, and no quote marks at all (curly or straight). monthly not "monthly". Leave an empty note empty.
- If amount holds a word and category holds a number, swap them.

Only a row with an empty id is junk: "drop": true. Every row with an id is real and must be returned. Never change an id. Return every row, in order, as a JSON array only, no commentary.

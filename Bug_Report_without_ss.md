Bug 1: On the application entry screen and across the workspace, the authentication gate is missing. A visitor can open the Admin workspace and read the patient directory without signing in.

Bug 2: On the Billing screen, under invoice line items in Record details, the amount can equal the unit price even when the quantity is greater than one. The displayed amount does not match quantity multiplied by unit price.

Bug 3: On the Billing screen, the Total column displays the balance instead of the invoice total. A paid invoice can show zero in the table while Record details shows a nonzero total.

Bug 4: On the Billing screen, invoice totals, balances and payment statuses can contradict each other. Unpaid invoices can show negative balances and totals.

Bug 5: On the Patients, Care team and Medical records screens, the Add patient, Add team member and Create record forms allow invalid values through browser validation. Examples include whitespace-only names, alphabetic phone numbers, future birth dates, malformed linked IDs, negative pulse values and follow-up dates before the visit.

Bug 6: On the Appointments screen, the Book appointment form allows an end time before the start time and a past visit date to reach submission without a field error.

Bug 7: On the Appointments screen, the cancelled visit details still offer Reschedule, Cancel visit and Update status actions.

Bug 8: On the Laboratory screen, orders marked Cancelled or Sample collected can contain a result, so the displayed result and order status can disagree.

Bug 9: On the Billing screen, Record payment and Cancel invoice remain available in the details of an invoice already marked Paid.

Bug 10: On the Notifications screen, Retry delivery remains available in the details of a notification already marked Sent.

Bug 11: On the Patients screen, the global patient search can return no results for a full name even when the first and last name match an existing patient.

Bug 12: On the Patients screen, Clear in the filter bar leaves the previous query in the global search field and URL after a global search.

Bug 13: On the Billing screen, Record details can show currency values with more than two decimal places while the table rounds them to two decimals.

Bug 14: On the Test catalog screen, Add lab test allows an existing test name to be submitted again without a client warning.

Bug 15: On the Test catalog screen, the Test column contains rows with blank or whitespace-only names.

Bug 16: On the Pharmacy screen, the inventory table renders more than 1,275 rows without pagination controls.

Bug 17: On the Pharmacy screen, the Medication column contains rows with blank or whitespace-only names.

Bug 18: On the Medical records and other list screens, wide tables extend beyond their containers. At a desktop viewport the Details column and View controls can be off screen until the table scrolls horizontally.

Bug 19: On the Billing and Medical records screens, patient suggestions can cover required-field feedback in the creation dialogs. In Create invoice, the at-least-one-item warning can also appear dimmed behind the modal backdrop.

Bug 20: On the Medical records screen, applying Patient history without selecting a patient shows an error asking for a patient ID even though the visible filter is labelled Patient.

Bug 21: On the Dispensing screen, the Medication selector can offer an unnamed option with the subtitle Available record.

Bug 22: On the Notifications screen, the Send notification form accepts a malformed recipient email at the browser field level without a format error.

Bug 23: On the Notifications screen, the Send notification dialog footer can be partly clipped at a narrow viewport after validation, leaving its action buttons partly out of view.

Bug 24: On the Book appointment and other creation dialogs, the primary button says Save changes even when the action creates a record or sends a notification.

Bug 25: On Record details across Billing and other record screens, field labels expose internal names such as unit Price and patient Id, and out-of-range timestamps can appear as raw ISO values.

Bug 26: On the Service status screen, the Response time column shows 0 ms for every service even after Check again.

Bug 27: On the Overview screen, queue links can include an empty query marker such as #lab? or #billing? instead of a clean route.

Bug 28: On the Overview screen, long work queue text can overlap adjacent status labels.

Bug 29: On the Overview screen, the Total patients and Care team cards show each other's counts.

Bug 30: On the Patients screen, the pagination footer labels the first page Page 0 and the next page Page 1.

Bug 31: On the Book appointment dialog, the Patient picker searches only the first 100 fetched records and can show no matches for a patient beyond that set.

Bug 32: On the Service status screen and other list screens, text in table headings and filter labels has insufficient contrast against its background.

Bug 33: On the Appointments, Dispensing and Notifications screens, the page heading and action button extend beyond a narrow mobile viewport, causing horizontal page overflow.

Bug 34: When an unknown hash route is entered, the Overview screen appears without indicating that the route was not found.

Bug 35: On the Patients API, a page value of zero returns HTTP 500, and invalid requests can expose a stack field in the error response.

Bug 36: On the Overview screen, loading dashboard data and work queues causes large shifts in the page layout as content appears.

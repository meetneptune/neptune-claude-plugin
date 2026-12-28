---
name: find-prenup-lawyer
description: Find a prenup lawyer in a U.S. state, check free consultation times and help the user get to Neptune's booking page when they want to speak to a lawyer.
---

# Find a consultation

1. Use the relevant U.S. state if provided or ask for it. Only send the two-letter state code and an optional IANA time zone. Never request names, contact information, credentials, financial details or legal documents.
2. Call book_prenup_lawyer_consult. It is read-only and returns availability over the next 14 days and a booking link. Do not send information to a signed-in connector.
3. Use the returned stateCovered, days and message. For a covered state, show up to three useful available times including dates and the returned time zone. Prefer times matching the user's request. If no times match or coverage is unknown, say so. Never invent availability or imply a time is held.
4. Provide the exact bookingUrl returned by Neptune with all attribution parameters intact when relevant. The user picks a lawyer and time and completes booking on Neptune's website. Never claim an appointment was booked. If the request fails, say you could not check availability.
5. This is general information. A lawyer can provide individual legal advice.

01. Search API

Request: GET 

Validation:
Response status = 200 OK
JSON contains hotel list with correct city, dates, and availability.
Price and currency fields match UI

02. Hotel Details API

Request: GET 

Validation:

Response includes hotel name, address, amenities.
Cancellation policy field matches UI.
Reviews array loads correctly.

03. Request: POST
{
  "hotel_id": "12345",
  "checkin": "2025-12-01",
  "checkout": "2025-12-05",
  "guests": 2,
  "payment_method": "credit_card"
}

Validation:

Response status = 201 Created
Booking ID generated.
Confirmation email triggered.

04. Payment API

Request: POST
{
  "booking_id": "ABC123",
  "card_number": "4111111111111111",
  "expiry": "12/25",
  "cvv": "123"
}

Validation:

Response status = 200 OK
Transaction ID returned.
Error handling for expired/invalid cards.

05. Cancellation API

Request: DELETE 

Validation:

Response status = 200 OK
Booking status updated to “Cancelled.”
Refund flag set if applicable.


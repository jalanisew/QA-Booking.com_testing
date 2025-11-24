01. User Authentication
SELECT user_id, email, status 
FROM users 
WHERE email = 'testuser@example.com';

02. Search & Availability
SELECT hotel_id, room_id, available_from, available_to 
FROM rooms 
WHERE hotel_id = 12345;

03. Booking Flow
SELECT booking_id, user_id, hotel_id, checkin_date, checkout_date, status 
FROM bookings 
WHERE booking_id = 'ABC123';

04. Payment Validation
SELECT transaction_id, booking_id, amount, currency, status 
FROM payments 
WHERE booking_id = 'ABC123';

05. Cancellation & Refund
SELECT booking_id, status, refund_status 
FROM bookings 
WHERE booking_id = 'ABC123';


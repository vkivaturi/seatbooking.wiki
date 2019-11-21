Welcome to the seatbooking application!

Seat booking application enables transportation providers (like van/cab shuttles running on fixed number of routes and timings) to manage their customers and bookings. This is a web browser based application.

This application has only 1 main external dependency - access to Google Cloud Firebase Database. There is an emailing option available using a 3rd party provider but this can be easily suppressed or replaced with any other email provider of your choice.

Customers and Admin are the two key actors in this application. Key functionalities available are:

1. Customer can sign up using email id and phone number. Phone number is required since the shuttle providers/drivers may want to contact customers during pickups / drop.
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/User%20-%20Signup.png)

2. A sign in page for customer to login.
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/User%20-%20Sign%20in.png)

3. Seat booking page where customer select their schedule and route. This page has a recall capability where it can auto suggest the pickup and drop points based on previous booking made by the customer. This ensures a customer does not spend more than 10 seconds to book his/her seat.
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/User%20-%20Book%20seat.png)

3. Customer can cancel the seat they booked already or change the name and phone number of rider in case they made the booking on behalf of someone else.
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/User%20-%20Cancel%20booking.png)
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/User%20-%20Change%20rider.png)

4. Admins can search all bookings and get a good view of the customers in each route.
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/Admin%20-%20all%20bookings.png)

5. Admins can create, update and delete routes. 
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/Admin%20-%20add%20route.png)
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/Admin%20-%20update%20route.png)
![](https://github.com/vkivaturi/seatbooking/blob/screenshots/Admin%20-%20delete%20route.png)

6. Route capacity is configurable by the admin so that a vehicle does not get overbooked.


Please check the "Issues" tab in GitHub for the list of pending features that will make this product even better. We will work on those if shuttle providers upvote the same.

Below are the screenshots of the existing application. These are taken from a laptop browser. Similar view is available through mobile browsers as well.



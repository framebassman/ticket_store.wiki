# Welcome to the ticket_store wiki!

The application contains from the 3 part
- Chert-o-polokh - Сlient's ticket store
- Turnstile - Supervisor's application for ticket verification
- Admin panel - App for tracking ticket sales statistics

### Chert-o-polokh - Сlient's ticket store
Scenario 1: As a Client I want to be able to buy ticket to the show
1. Navigate to https://demo.chertopolokh.ru
2. Click "BUY TICKETS" for Demo artist event
3. The following pop-up message should be displayed

![Screenshot from 2023-05-16 20-51-49](https://github.com/FrameBassman/ticket_store/assets/1880826/a204e937-3e76-46d4-9d98-8027390bc79f)

4. Click "BUY TICKETS"
5. User should be redirected to the YooMoney page with the credit card and email information form
6. Fill the credit card and email information and make payment
7. You should get the email with tickets for demo artist in attachments

### Turnstile - Supervisor's application for ticket verification
Scenario 2: As a Supervisor I want to be able to verify valid ticket
1. Navigate to https://demo.chertopolokh.ru/turnstile from the mobile device
2. There are two buttons at the bottom of the page - Scan ticket and Manual mode
3. Press 'Scan ticket'
4. There is a button 'Start' on display, tap them
5. Allow this web application to access the camera on this device
6. Scan ticket from the previous scenario
7. Verify that you have sign that this ticket is valid

# Payment Gateway API
A simple API to process payments and return status
### Clearance Status [/paystatus/{registration_number}/{transaction_id}/{payment_vendor_code}]
This resource represents payment status.
### Retrieve Clearances [GET]
Retrieve clearances by *hospital_number*.
+ Response 200 (text/json)
        { 
“registration_number” : text, 
“amount” : number, 
“status”: text

}

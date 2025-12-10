
## Summary (Summarize the bug encountered concisely)

Email field on Sign Up page does not require a full email address to make the error message go away. Empty field gives the error "Please provide a valid email address." When user types for example "example.user@g" the error message goes away, indicating that the given address would be accepted. The address is not valid.

## Steps to reproduce     

 Go to https://gitlab.com/users/sign_up. You can fill in your First Name, Last Name and User Name, but they are not required. In the Email field, type the invalid email address "example.user@g". The email address given is not a proper address, but the error message goes away, which indicates that it could be used.   

## What is the current bug behavior?

The field does not require an email address in the proper format. It does seem to require the @ sign, but after that multiple incorrectly formated email addresses have made the error message disappear.     

## What is the expected correct behavior?

The field should ask for a proper email address that ends in a domain name. In this case the proper email address could be "example.user@gmail.com". 
     
## Relevant logs and/or screenshots

      

## Possible fixes

Modify the field so that it requires a proper email address format.

## Whom do you report/ Assign To/ Tags

Register

## Priority

High  

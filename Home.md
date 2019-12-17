BulkSMS is an open source .NET Standard library for sending SMSes using Bulk SMS. It is very simple to use. It is using RestSharp to make HTTP calls to the [Bulk SMS API](https://www.bulksms.com/developer/json/v1/#) in the background.

To send SMS, you first initialise a BulkSMSer object:

`var bulkSMSer = new BulkSMSer("username", "passord");`

The add this command to send message:

`bulkSMSer.SendSMS("Test message", "2701234567");`

To retrieve profile information, you simply make this call:

`bulkSMSer.GetProfile();`

This library will be extended to include other API calls currently not covered.
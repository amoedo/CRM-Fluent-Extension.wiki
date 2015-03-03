#Welcome to the CRM Fluent Extensions Wiki!

This project provide a Fluent interface implementation on top of the Microsoft Dynamics CRM SDK. It enables an easier programing model to implement common aspects over the CRM SDK services.

##Basic Usage
This library provides a fluent wrapper that can be applied to any IOrganisationService object. To create a new Fluent Service wrapper you just need to pass the IOrganizationService in the constructor:

    var fluentService = new FluentOrganizationService(CrmOrganizationService);

This newFluentOrganizationService object provides a new set of methods with the suffix Fluent. This methods enable the beginning of a fluent chain of commands to wrap the underlying service call. The last call on the chain must be to the Do() method. This will end the chain and return the expect value for the original CRM Organization service call.

###Examples

            // Create a contact with 1 retry
            resultGuid = fluentService.CreateFluent(contact).Retry().Do();

            // Create a contact with up to 3 retries on errors and 10s space between 
            resultGuid = fluentService.CreateFluent(contact).Retry(10000, 3).Do();



            // Create a contact with retries and logging 
            resultGuid = fluentService.CreateFluent(contact)
                .Retry(10000, 3)
                .Log((message) => Console.WriteLine(message), "About to start creation", "Creation Completed")
                .Do();

            //Create 10 Contacts with different names
            count = 0;
            contact["firstname"] = "Contact 0";
            resultGuid = fluentService.CreateFluent(contact)
                .Log((message) => Console.WriteLine(message), "Creating 50 Contacts: ", "Done.")
                .While(
                () => { 
                    return count++ <= 10; 
                },
                (newGuid) => 
                { 
                    Console.WriteLine("Created {0} => {1}",contact["firstname"], newGuid); 
                    contact["firstname"] = string.Format("Contact {0}", count); 
                })
                .Log((message) => Console.Write(message), "<", ">")
                .Retry(10000, 2)
                .Delay(250)
                .Do();

##Full list of Extensions

- Retry
- Until
- While
- WhenTrue
- Delay
- RunAsync
- Cache
- Log
- HowLong
- TrapLog
- Expected
- MustBeNonNull
- MustBeNonDefault
- MustBeNonNullorDefault
- ReturnMustBeNonNullorDefault

### Extensions for RetrieveMultiple
- First
- FirstOrDefault

## DataCache
This library also provides an implementation of an in-memory cache. Check CrmFluentExtensions.Data.DataCache

##Credit
This work is based on the [AspectF](http://code.google.com/p/aspectf/) framework created by Omar Alzabir

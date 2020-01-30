After installing the sample files and Issuetrak Client API and dependencies, erase any code in UFII's Execute function you do not want and start writing your own. You'll only need to edit the UFII class file. 

When using the Issuetrak API Client in .Net you'll make a client, issue a request, catch exceptions, and check if your request was successful. 

This example is synchronous. For an asynchronous example please refer here: [Await Async Tasks](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await)

## Example
```c#
//upload new issue
using (IssuetrakAPIClient client = new IssuetrakAPIClient(APIKey))
{
    CreateIssueDTO createIssueDTO = new CreateIssueDTO()
    {
        ShouldSuppressEmailForCreateOperation = false,
        EnteredBy = Username,
        SubmittedBy = "admin",
        SubmittedDate = DateTime.Now,
        Subject = "something",
        Description = "Testing api ..",
        IssueTypeID = 1,
        IssueSubTypeID = 4,
        PriorityID = 4,
        OrganizationID = 1
    };

    CreateIssueRequest request = new CreateIssueRequest(BaseApiurl, APIVersion, createIssueDTO);
    dynamic response = client.CreateIssueAsync(request);

    try
    {
        if (ResponseStatus(response.Result.ResponseStatusCode))
        {
            Console.WriteLine("Successful. ID is " + response.Result.ResponseText);
        }
        else
        {
            Console.WriteLine("Error: " + response.Result.ReasonPhrase);
            Console.WriteLine(response.Result.ResponseText);
        }
    }
    catch (Exception e)
    {
        Console.WriteLine("The following Exception was raised : {0}", e.Message); 
    }
    
    return;
}
```
After installing the sample files and Issuetrak Client API and dependencies, erase any code in UFII's Execute function you do not want and start writing your own. You'll only need to edit the UFII class file. 

When using the Issuetrak API Client in .Net you'll make a client, issue a request, catch exceptions, and check if your request was successful. 

## Synchronous Example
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

## Asynchronous Example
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

    Console.WriteLine("Creating Issue");

    CreateIssueRequest request = new CreateIssueRequest(BaseApiurl, APIVersion, createIssueDTO);
    Task<IssuetrakAPIResponse<HttpResponseMessage>> issue = client.CreateIssueAsync(request);

    Console.WriteLine("Hello there! Main is continuing while the method goes.");
    issue.Wait(); 
    IssuetrakAPIResponse<HttpResponseMessage> response = issue.Result;
    Console.WriteLine("Response received.");
    try
    {
        if (ResponseStatus(response.ResponseStatusCode))
        {
            Console.WriteLine("Successful. ID is " + response.ResponseText);
        }
        else
        {
            Console.WriteLine("Error: " + response.ReasonPhrase);
            Console.WriteLine(response.ResponseText);
        }
    }
    catch (Exception e)
    {
        Console.WriteLine("The following Exception was raised : {0}", e.Message); 
    }
    
    return;
}
```
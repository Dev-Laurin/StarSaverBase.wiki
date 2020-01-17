# Issue
## Create an Issue 
```c#
//upload new issue
using (IssuetrakAPIClient client = new IssuetrakAPIClient(APIKey))
{
    CreateIssueDTO createIssueDTO = new CreateIssueDTO()
    {
        ShouldSuppressEmailForCreateOperation = false,
        EnteredBy = "User",
        SubmittedBy = "User",
        SubmittedDate = DateTime.Now,
        Subject = "Testing Issuetrak API - Ignore issue.",
        Description = "Testing api",
        IssueTypeID = 3, 
        IssueSubTypeID = 1, 
        PriorityID = 1, 
        OrganizationID = 1
    };
    
    CreateIssueRequest request = new CreateIssueRequest(BaseApiurl, APIVersion, 
createIssueDTO);
    dynamic response = client.CreateIssueAsync(request);

    if (response.Result.ResponseObject != null)
    {
        Console.WriteLine(response.Result.ResponseText); 
        Console.WriteLine("Successful");
    }
    else
    {
        Console.WriteLine("Error: " + response.Result.ReasonPhrase);
    }
    return; 
}
```
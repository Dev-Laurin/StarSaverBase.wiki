## Example
```c# 
using (var client = new IssuetrakAPIClient(APIKey))
{
    var request = new GetIssueForIssueNumberRequest(BaseApiurl, APIVersion, issueNumber, shouldIncludeNotes);

    var response = await client.GetIssueForIssueNumberAsync(request);

    WriteAPIResponseToOutput("GetIssueForIssueNumberAsync", response);
}
```
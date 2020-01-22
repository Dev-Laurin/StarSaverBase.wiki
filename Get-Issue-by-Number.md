## Example
```c# 
var request = new GetIssueForIssueNumberRequest(BaseApiurl, APIVersion, issueNumber, shouldIncludeNotes);

var response = await client.GetIssueForIssueNumberAsync(request);

WriteAPIResponseToOutput("GetIssueForIssueNumberAsync", response);
```
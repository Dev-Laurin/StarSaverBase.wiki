## Example
```c# 
int issueNumber = 101; 
bool shouldIncludeNotes = true; 
var task = GetIssueForIssueNumberAsync(issueNumber, shouldIncludeNotes); 
```
Function Stub
```c# 
////////////////////////////////////////////////////////////////////////////////////////////////////
/// <summary>   Gets an issue for issue number asynchronously. </summary>
///
/// <remarks>   09/15/2014. </remarks>
///
/// <param name="issueNumber">          The issue number. </param>
/// <param name="shouldIncludeNotes">   true if should include notes. </param>
///
/// <returns>   A Task that represents the asynchronous data operation. </returns>
////////////////////////////////////////////////////////////////////////////////////////////////////
private static async Task GetIssueForIssueNumberAsync(int issueNumber, 
    bool shouldIncludeNotes)
```

////////////////////////////////////////////////////////////////////////////////////////////////////
/// <summary>   Gets an issue for issue number asynchronously. </summary>
///
/// <remarks>   09/15/2014. </remarks>
///
/// <param name="issueNumber">          The issue number. </param>
/// <param name="shouldIncludeNotes">   true if should include notes. </param>
///
/// <returns>   A Task that represents the asynchronous data operation. </returns>
////////////////////////////////////////////////////////////////////////////////////////////////////
private static async Task GetIssueForIssueNumberAsync(int issueNumber, bool shouldIncludeNotes)
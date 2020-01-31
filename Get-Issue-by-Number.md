## Simple Example
```c# 
//retrieve the created issue. 
int id = 101; 
bool shouldIncludeNotes = false; 
Task.Run(async () =>
{
    await GetIssueForIssueNumberAsync(id, shouldIncludeNotes);
}).Wait(); 
```
## Issue Object Returned
```c#
{
  "IssueNumber": 0,
  "IssueSolution": "string",
  "Status": "string",
  "ClosedBy": "string",
  "ClosedDate": "string",
  "SubmittedDate": "string",
  "CauseID": 0,
  "SeverityID": 0,
  "Slaid": 0,
  "ResponseTime": "string",
  "SLAComplianceStatus": "string",
  "IsFirstCallResolution": true,
  "Notes": [
    {
      "ExtensionData": [
        {
          "Key": "string",
          "Value": {}
        }
      ],
      "Metadata": [
        {
          "Key": "string",
          "Value": {}
        }
      ],
      "NoteID": 0,
      "IssueNumber": 0,
      "CreatedDate": "string",
      "CreatedBy": "string",
      "ModifiedBy": "string",
      "ModifiedDate": "string",
      "NoteText": "string",
      "IsPrivate": true,
      "IsRichText": true
    }
  ],
  "UserDefinedFields": [
    {
      "ExtensionData": [
        {
          "Key": "string",
          "Value": {}
        }
      ],
      "Metadata": [
        {
          "Key": "string",
          "Value": {}
        }
      ],
      "IssueNumber": 0,
      "DisplayName": "string",
      "UserDefinedFieldID": 0,
      "Value": "string"
    }
  ],
  "ExtensionData": [
    {
      "Key": "string",
      "Value": {}
    }
  ],
  "Metadata": [
    {
      "Key": "string",
      "Value": {}
    }
  ],
  "Subject": "string",
  "Description": "string",
  "IsDescriptionRichText": true,
  "IssueTypeID": 0,
  "IssueSubTypeID": 0,
  "IssueSubType2ID": 0,
  "IssueSubType3ID": 0,
  "IssueSubType4ID": 0,
  "PriorityID": 0,
  "AssetNumber": 0,
  "LocationID": "string",
  "SubmittedBy": "string",
  "AssignedTo": "string",
  "TargetDate": "string",
  "RequiredByDate": "string",
  "NextActionTo": "string",
  "SubStatusID": 0,
  "ProjectID": 0,
  "OrganizationID": 0,
  "ShouldNeverSendEmailForIssue": true,
  "ClassID": 0,
  "DepartmentID": 0,
  "SpecialFunction1": "string",
  "SpecialFunction2": "string",
  "SpecialFunction3": "string",
  "SpecialFunction4": "string",
  "SpecialFunction5": "string"
}
```
## Function Stub
```c# 
/////////////////////////////////////////////////////////////////////////////////
/// <summary>   Gets an issue for issue number asynchronously. </summary>
///
/// <remarks>   09/15/2014. </remarks>
///
/// <param name="issueNumber">          The issue number. </param>
/// <param name="shouldIncludeNotes">   true if should include notes. </param>
///
/// <returns>   A Task that represents the asynchronous data operation. </returns>
/////////////////////////////////////////////////////////////////////////////////
private static async Task GetIssueForIssueNumberAsync(int issueNumber, 
    bool shouldIncludeNotes)
```
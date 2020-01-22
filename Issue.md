# Issue
## Create an Issue Example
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
## Client API -- CreateIssueDTO Inheritance Tree
* [DTOBase](#dtobase)
  * [IssueDTOBase](#issuedtobase)
    * [IssueDTOPropertiesBase](#issuedtopropertiesbase)
      * [CreateIssueDTO](#createissuedto) 
         
### DTOBase<a name="dtobase"></a>
Member Variables
* protected const string ErrorMessageResourceNameForPropertyIsRequiredError;
* protected const string ErrorMessageResourceNameForPropertyIsInvalidError;
* protected const string ErrorMessageResourceNameForPropertyIsOutOfRangeError
* protected const string ErrorMessageResourceNameForPropertyExceedsMaxLength

### IssueDTOBase<a name="issuedtobase"></a>
Member Functions
* IssueDTOBase()

### IssueDTOPropertiesBase<a name="issuedtopropertiesbase"></a>
Member Variables
* public string SpecialFunction3
* public string SpecialFunction2
* public string SpecialFunction1
* public int DepartmentID
* public int ClassID
* public bool ShouldNeverSendEmailForIssue
* public int OrganizationID
* public int ProjectID
* public int SubStatusID
* public string NextActionTo
* public DateTime RequiredByDate
* public DateTime TargetDate
* public string AssignedTo
* public string SubmittedBy
* public string LocationID
* public int AssetNumber
* public int PriorityID
* public int IssueSubType4ID
* public int IssueSubType3ID
* public int IssueSubType2ID
* public int IssueSubTypeID
* public int IssueTypeID
* public bool IsDescriptionRichText
* public string Description
* public string Subject
* public string SpecialFunction4
* public string SpecialFunction5

### CreateIssueDTO<a name="createissuedto"></a>
Member Variables
* public bool ShouldSuppressEmailForCreateOperation
* public List<CreateNoteWithIssueDTO> Notes
* public List<CreateIssueUserDefinedFieldDTO> UserDefinedFields
* public DateTime SubmittedDate
* public string EnteredBy
* public int SeverityID

## Update Issue 
```c# 
private static UpdateIssueDTO GenerateTestUpdateIssueDTOInstance()
{
    return new UpdateIssueDTO
    {
        IssueNumber = 2,
        SubmittedBy = _testUserID,
        Subject = "Updated Subject",
        Description = "Updated Description",
        Status = "Open",
        IssueTypeID = 1,
        PriorityID = 1,
        OrganizationID = 1,
    };
}
```
### UpdateIssueDTO Inheritance Tree
* [DTOBase](#dtobase)
  * [IssueDTOBase](#issuedtobase)
    * [UpdateIssueDTO](#updateissuedto)
      * [IssueDTOPropertiesBase](#issuedtopropertiesbase)
      * [IEntityCommon](#ientitycommon)
        * [UpdateIssueDTO](#updateissuedto)

### UpdateIssueDTO<a name="updateissuedto"></a>
Member Variables
* public int ID
* public int IssueNumber
* public string IssueSolution
* public string Status
* public string ClosedBy
* public DateTime? ClosedDate
* public int? CauseID
* public bool ShouldSuppressEmailForUpdateOperation
* public List<UpdateIssueUserDefinedFieldDTO> UserDefinedFields
* public int? SeverityID
* public DateTime? ResponseTime
* public bool? IsFirstCallResolution
Member Functions 
* public UpdateIssueDTO()

### IEntityCommon
Member Variables
* int ID 
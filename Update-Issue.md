## Update Issue 
```c# 
UpdateIssueDTO updatedIssue = new UpdateIssueDTO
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
```
### UpdateIssueDTO Inheritance Tree
* [DTOBase](https://github.com/Dev-Laurin/StarSaverBase/wiki/Issue#dtobase)
  * [IssueDTOBase](https://github.com/Dev-Laurin/StarSaverBase/wiki/Issue#issuedtobase)
    * [IssueDTOPropertiesBase](https://github.com/Dev-Laurin/StarSaverBase/wiki/Issue#issuedtopropertiesbase)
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
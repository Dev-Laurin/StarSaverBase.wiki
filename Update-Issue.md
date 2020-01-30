## Simple Example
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
## UpdateIssueDTO Object
```c#
UpdateIssueDTO updatedIssue = new UpdateIssueDTO
{
  "IssueNumber": 0,
  "IssueSolution": "string",
  "Status": "string",
  "ClosedBy": "string",
  "ClosedDate": "string",
  "CauseID": 0,
  "ShouldSuppressEmailForUpdateOperation": true,
  "UserDefinedFields": [
    {
      "IssueNumber": 0,
      "UserDefinedFieldID": 0,
      "Value": "string"
    }
  ],
  "SeverityID": 0,
  "ResponseTime": "string",
  "IsFirstCallResolution": true,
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
### UpdateIssueDTO Inheritance Tree
* [DTOBase](https://github.com/Dev-Laurin/StarSaverBase/wiki/Issue#dtobase)
  * [IssueDTOBase](https://github.com/Dev-Laurin/StarSaverBase/wiki/Issue#issuedtobase)
    * [IssueDTOPropertiesBase](https://github.com/Dev-Laurin/StarSaverBase/wiki/Issue#issuedtopropertiesbase)
    * [IEntityCommon](#ientitycommon)
      * [UpdateIssueDTO](#updateissuedto)

### UpdateIssueDTO<a name="updateissuedto"></a>
Member Variables
```c#
public int ID; 
public int IssueNumber; 
public string IssueSolution; 
public string Status;  
public string ClosedBy; 
public DateTime? ClosedDate; 
public int? CauseID; 
public bool ShouldSuppressEmailForUpdateOperation; 
public List<UpdateIssueUserDefinedFieldDTO> UserDefinedFields; 
public int? SeverityID; 
public DateTime? ResponseTime; 
public bool? IsFirstCallResolution;  
```
Member Functions 
```c#
public UpdateIssueDTO();  
```

### IEntityCommon
Member Variables
```c#
int ID; 
```
## Swagger Docs (Issuetrak)
Method Summary:

This API method updates an existing Issue within the Issuetrak data store. The UpdateIssueDTO object conveys the properties of the Issue along with any User-defined Field instances to be associated with the new Issue. If invalid data are supplied, an error message will be returned with a 400 HTTP status code.

Depending on the activation of Issuetrak application features, the only acceptable value for a property associated with an application feature that is not activated is null. For example, for the "Use Issue Classes" feature, if the feature is disabled, the "ClassID" property for the UpdateIssueDTO instance must be set to null.

For example, if a non-null value is provided for the "ClassID" property and the "Use Issue Classes" feature is not activated, an error of the following form will be returned:

```
The specified value for the 'ClassID' property is invalid because the 'Issue Classes' feature is not activated.
```

UpdateIssueDTO properties that depend on specific Issuetrak feature activation include:

    AssetNumber (depends on the "Activate Asset Management" setting)
    CauseID (depends on the "Causes" feature in Optional Fields)
    ClassID (depends on the "Activate Issue Classes" feature)
    DepartmentID (depends on "Use Departments" and "Use Resp Dept" features)
    IssueSubTypeID (depends on the "Issue Subtype 1" feature)
    IssueSubType2ID (depends on the "Issue Subtype 2" feature)
    IssueSubType3ID (depends on the "Issue Subtype 3" feature)
    IssueSubType4ID (depends on the "Issue Subtype 4" feature)
    LocationID (depends on the "Use Locations" feature)

    NextActionTo (depends on the "Next Action" feature in Optional Fields)
        Licensing Note: Only an "Agent" user may be used for assignment for a NextActionTo property value.

    ProjectID (depends on the "Use Projects" feature)
    RequiredByDate (depends on the "Required By Date" feature in Optional Fields)
    SeverityID (depends on the "Use SLAs" feature)
    SpecialFunction1 (depends on the "Use Special Function" feature in Optional Fields)
    SpecialFunction2 (depends on the "Use Special Function" feature in Optional Fields)
    SpecialFunction3 (depends on the "Use Special Function" feature in Optional Fields)
    SpecialFunction4 (depends on the "Use Special Function" feature in Optional Fields)
    SpecialFunction5 (depends on the "Use Special Function" feature in Optional Fields)
    SubStatusID (depends on the "Issue Substatus" feature in Optional Fields)
    TargetDate (depends on the "Target Date" feature in Optional Fields)

Please note that the value of the ProjectID property (if specified) must represent the Int32 ID value for an existing project. The existing projects may be retrieved using the "Get All Projects" method of the Projects API controller. Within the Issuetrak UI, the "ProjectID" property refers to the user-assigned project text identifier, not the Int32 value.

The response code on success will be 200 (OK), and the response body will represent the 32-bit integer value representing the Issue Number of the updated Issue.
Changes to UpdateIssueDTO from Previous API Versions:

Beginning in Issuetrak API 1.2, the following properties were added to describe the Service Level Agreement (SLA) relationship for the Issue. These property values are only relevant for Issuetrak applications where the SLA feature is enabled.

    SeverityID

Note: If the "Use SLAs" feature is not active, specify null for the SeverityID, not 0.

The Swagger model schema specifies a zero default value, but this is a limitation of the Swagger class reflection.

If the "Use SLAs" feature is active, a non-null, non-zero SeverityID value must be supplied.

    ResponseTime
    IsFirstCallResolution

Request Properties:

The ShouldSuppressEmailForUpdateOperation property determines whether or not e-mail notifications will be sent by Issuetrak during the update of this Issue. If 'false', e-mail notifications will be sent normally. If 'true', e-mail notifications will not be sent.

Response Status Codes:

    Success: 200
    Invalid Data: 400

Response Class (Status 200)

int32 
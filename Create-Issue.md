## Simple Example
```c#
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
```
## CreateIssueDTO Object
```c#
CreateIssueDTO createIssueDTO = new CreateIssueDTO()
{
    "ShouldSuppressEmailForCreateOperation": true,
    "Notes": [
        {
        "CreatedDate": "string",
        "CreatedBy": "string",
        "NoteText": "string",
        "IsPrivate": true,
        "IsRichText": true
        }
    ],
    "UserDefinedFields": [
        {
        "UserDefinedFieldID": 0,
        "Value": "string"
        }
    ],
    "SubmittedDate": "string",
    "EnteredBy": "string",
    "SeverityID": 0,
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
## Client API -- CreateIssueDTO Inheritance Tree
* [DTOBase](#dtobase)
  * [IssueDTOBase](#issuedtobase)
    * [IssueDTOPropertiesBase](#issuedtopropertiesbase)
      * [CreateIssueDTO](#createissuedto) 
         
### DTOBase<a name="dtobase"></a>
Member Variables
```c#
protected const string ErrorMessageResourceNameForPropertyIsRequiredError;
protected const string ErrorMessageResourceNameForPropertyIsInvalidError;
protected const string ErrorMessageResourceNameForPropertyIsOutOfRangeError;
protected const string ErrorMessageResourceNameForPropertyExceedsMaxLength; 
```
### IssueDTOBase<a name="issuedtobase"></a>
Member Functions
```c#
IssueDTOBase(); 
```

### IssueDTOPropertiesBase<a name="issuedtopropertiesbase"></a>
Member Variables
```c#
public string SpecialFunction3;
public string SpecialFunction2; 
public string SpecialFunction1;  
public int DepartmentID; 
public int ClassID; 
public bool ShouldNeverSendEmailForIssue; 
public int OrganizationID; 
public int ProjectID; 
public int SubStatusID; 
public string NextActionTo; 
public DateTime RequiredByDate; 
public DateTime TargetDate; 
public string AssignedTo; 
public string SubmittedBy; 
public string LocationID; 
public int AssetNumber; 
public int PriorityID; 
public int IssueSubType4ID; 
public int IssueSubType3ID; 
public int IssueSubType2ID; 
public int IssueSubTypeID; 
public int IssueTypeID; 
public bool IsDescriptionRichText; 
public string Description; 
public string Subject; 
public string SpecialFunction4;  
public string SpecialFunction5; 
```

### CreateIssueDTO<a name="createissuedto"></a>
Member Variables
```c#
public bool ShouldSuppressEmailForCreateOperation;
public List<CreateNoteWithIssueDTO> Notes;
public List<CreateIssueUserDefinedFieldDTO> UserDefinedFields;
public DateTime SubmittedDate;
public string EnteredBy;
public int SeverityID;
```
## Swagger API Docs (From IssueTrak)
### Executive Summary (Short version)
Creates new issues and links any Note instances or User-defined Field instances. If a feature is deactivated you must pass the instance as a null. See [here](#featureactivations) for a list of feature activations. On success the response body will represent the 32-bit integer value representing the ID of the newly-created Issue.   

Response Status Codes:

    Success: 201
    Invalid Data: 400

Response Class (Status 200)

    int32 

### Full version
Method Summary:

This API method creates a new Issue within the Issuetrak data store. The CreateIssueDTO object conveys the properties of the new Issue along with any Note instances or User-defined Field instances to be associated with the new Issue. If invalid data are supplied, an error message will be returned with a 400 HTTP status code.

Depending on the activation of Issuetrak application features, the only acceptable value for a property associated with an application feature that is not activated is null. For example, for the "Use Issue Classes" feature, if the feature is disabled, the "ClassID" property for the CreateIssueDTO instance must be set to null.

For example, if a non-null value is provided for the "ClassID" property and the "Use Issue Classes" feature is not activated, an error of the following form will be returned:

    The specified value for the 'ClassID' property is invalid because the 'Issue Classes' feature is not activated.

CreateIssueDTO properties that depend on specific Issuetrak feature activation include:<a name="featureactivations"></a>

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

The response code on success will be 201 (Created), and the response body will represent the 32-bit integer value representing the ID of the newly-created Issue.
Changes to CreateIssueDTO from Previous API Versions:

Beginning in Issuetrak API 1.2, the following properties were added to describe the Service Level Agreement (SLA) relationship for the Issue. These property values are only relevant for Issuetrak applications where the SLA feature is enabled.

    SeverityID

Note: If the "Use SLAs" feature is not active, specify null for the SeverityID, not 0.

The Swagger model schema specifies a zero default value, but this is a limitation of the Swagger class reflection.

If the "Use SLAs" feature is active, a non-null, non-zero SeverityID value must be supplied.
Request Properties:

The ShouldSuppressEmailForCreateOperation property value determines whether or not e-mail notifications will be sent by Issuetrak during the creation of this Issue. If 'false', e-mail notifications will be sent normally. If 'true', e-mail notifications will not be sent.
The CreatedBy property value must reference an existing, active User within the Issuetrak application.

Response Status Codes:

    Success: 201
    Invalid Data: 400

Response Class (Status 200)

int32 
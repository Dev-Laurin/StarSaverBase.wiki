## Simple Example
This example searches for an issue that doesn't have an id of 122 and has "volatility" in its description. 
```c#
SearchIssueDTO searchIssue = new SearchIssueDTO
{
    // Don't include notes in the Issue result set.
    CanIncludeNotes = false,
    // Start on the first page of results.
    PageIndex = 0,
    // Return ten Issues per page of results.
    PageSize = 10,
    // Order by IssueNumber, ascending.
    QueryOrderingDefinitions = new List<SearchQueryOrderingDTO>
    {
        new SearchQueryOrderingDTO
        {
            FieldName = "IssueNumber",
            QueryOrderingDirection = SearchQueryOrderingDTO.QueryOrderingDirections.Asc
        }
    },
    QuerySetDefinitions = new List<SearchQuerySetDTO>
    {
        new SearchQuerySetDTO
        {
            QuerySetIndex = 1,
            QuerySetOperator = SearchQuerySetDTO.QuerySetOperators.And,
            QuerySetExpressions = new List<SearchQueryExpressionDTO>
            {
                // Exclude the Issue IssueNumber = 122
                new SearchQueryExpressionDTO
                {
                    FieldName = "IssueNumber",
                    FieldFilterValue1 = "122",
                    FieldFilterValue2 = null,
                    QueryExpressionOperation = SearchQueryExpressionDTO.QueryExpressionOperations.NotEqual,
                    QueryExpressionOperator = SearchQueryExpressionDTO.QueryExpressionOperators.And
                },
                // Include Issues with the term "volatility" in the Description field.
                new SearchQueryExpressionDTO
                {
                    FieldName = "Description",
                    FieldFilterValue1 = "volatility",
                    FieldFilterValue2 = null,
                    QueryExpressionOperation = SearchQueryExpressionDTO.QueryExpressionOperations.Contains,
                    QueryExpressionOperator = SearchQueryExpressionDTO.QueryExpressionOperators.And
                }
            }
        }
    }
};
```
## SearchIssueDTO Object
```c#
{
  "CanIncludeNotes": true,
  "QuerySetDefinitions": [
    {
      "QuerySetIndex": 0,
      "QuerySetOperator": 0,
      "QuerySetExpressions": [
        {
          "QueryExpressionOperator": 0,
          "QueryExpressionOperation": 0,
          "FieldName": "string",
          "FieldFilterValue1": "string",
          "FieldFilterValue2": "string"
        }
      ]
    }
  ],
  "QueryOrderingDefinitions": [
    {
      "QueryOrderingDirection": 0,
      "FieldName": "string"
    }
  ],
  "PageIndex": 0,
  "PageSize": 0
}
```
## Client API -- SearchIssueDTO Inheritance Tree
* [DTOBase](https://github.com/Dev-Laurin/StarSaverBase/wiki/Create-Issue#dtobase) 
  * [SearchQueryDTOBase](#searchquerydtobase)
    * [SearchIssueDTO](#searchissuedto)

### SearchIssueDTO<a name="searchissuedto"></a>
Member Variables
```c#
public bool CanIncludeNotes;
```

### SearchQueryDTOBase<a name="searchquerydtobase"></a>
Member Variables
```c#
public List<SearchQuerySetDTO> QueryingOrderingDefinitions; 
public List<SearchQueryOrderingDTO> QueryOrderingDefinitions; 
public int PageIndex;
public int PageSize;
```
Member Functions
```c#
public override string ToString(); 
```

## Swagger Docs (Issuetrak)
Method Summary:

This method retrieves a collection of Issues from the Issuetrak data store for specified query set definitions. The query set definitions can contain one or more query expressions arranged into query sets with each query set related to the other query sets via an "AND" or "OR" logical operator.

The following ReadIssueDTO properties may be used as the "FieldName" property value within the "QuerySetExpressions" of the searchIssueDTO JSON representation:

    IssueNumber (integer)
    IssueSolution (string)
    Status (string)
    ClosedBy (string)
    ClosedDate (ISO 8601 string)
    SubmittedDate (ISO 8601 string)
    CauseID (integer)
    Subject (string)
    Description (string)
    IssueTypeID (integer)
    IssueSubTypeID (integer)
    IssueSubType2ID (integer)
    IssueSubType3ID (integer)
    IssueSubType4ID (integer)
    PriorityID (integer)
    AssetNumber (integer)
    LocationID (string)
    SubmittedBy (string)
    AssignedTo (string)
    TargetDate (ISO 8601 string)
    RequiredByDate (ISO 8601 string)
    NextActionTo (string)
    SubStatusID (integer)
    ProjectID (integer)
    OrganizationID (integer)
    ClassID (integer)
    DepartmentID (integer)
    SpecialFunction1 (string)
    SpecialFunction2 (string)
    SpecialFunction3 (string)
    SpecialFunction4 (string)
    SpecialFunction5 (string)

To search on User Defined Fields, specify the FieldName property of the query expression using the format "UDI.ID" where ID is the primary key of the UDFields table record for the User Defined Field you want to search on. For example, if you want to search Issues on a User Defined Field with a primary key in the UDFields table of 5 you would use FieldName = "UDI.5".

Additionally, to change the output resultset ordering, one or more query order definitions may be specified with each query order definition consisting of a property name over which to apply the sorting and the sorting direction: ASC or DESC.

Paging of the results is specified by including a zero-based page index and the desired page size.

A successful response will include an HTTP status code of 200 (OK) and a response body containing a serialized collection of ReadIssueDTO instances.

Each ReadIssueDTO response instance will contain a collection of ReadNoteDTO instances if the {CanIncludeNotes} property was specified as true; otherwise, the "Notes" array will be null.

Each ReadIssueDTO response instance will contain a collection of ReadIssueUserDefinedFieldDTO representing the user-defined fields defined for the Issue if any user-defined fields are defined.

When retrieving an Issue using the API, no special character decoding (e.g., HTML decoding < as ) is performed. Therefore, please note that the Subject, Description, and NoteText returned via the API method represents the text as stored within the Issuetrak database. Thus, when retrieving an Issue created through the Issuetrak web interface where HTML encoding of the Subject, Description, and NoteText are performed, the API consumer may desire to perform additional client-side decoding.
Response Properties:

    The IsPageIndexZeroBased property value is always true. This property is included for use in future API versions.
    The PageIndex property value indicates the index for the page of results within the PageSize window of all results.
    The CountForPage property value indicates the number or results included for the current page.
    The PageSize property value indicates the number of results to include for each results page.
    The TotalCount property value is the number of results for the specified query.
    The Collection property is an array containing the ReadIssueDTO instances.
    The Notes property represents the collection of ReadNoteDTO instances for the Issue.
    The UserDefinedFields property represents the collection of ReadIssueUserDefinedFieldDTO instances for the Issue.
    The ExtensionData property is not used in version 1 of the API.
    The Metadata property provides a key/value collection of additional data about the API operation and/or the response body.

Response Status Codes:

    Success: 200
    Serialization Issue: 400

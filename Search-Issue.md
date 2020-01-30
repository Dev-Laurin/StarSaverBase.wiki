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
# task-workflow-service

Quick links:
- [JSON Structure Reference](#structure-reference)
- [JSON Structure Example](#example)


# Structure Reference

```
{
  "well_source": "ALL" | ["NODE_1", "NODE_2", ... ],
  "condition_group_definition": {
    "condition_group_operator": "AND" | "OR",
    "condition_groups": [
      {
        "condition_group_definition": {
          "condition_group_operator": "AND" | "OR",
          "condition_groups": [
            {
              "condition_definition": {
                "data_feed": "TASQ_PREDICTION" | "SIGNAL" | "DAILY_VALUE" | "SETPOINT" | "CONFIGURATION" | "EOT"
                "source": String, # See "source" details below
                "conditional_operator": "EQUAL_TO" | "NOT_EQUAL_TO" | “GREATER_THAN” | “LESS_THAN” | "GREATER_THAN_EQUAL_TO" | "LESS_THAN_EQUAL_TO" | "EXISTS" | "NOT_EXISTS"
                "operational_modifier": Mean | Diff | STD Dev | IQR | Variability | ValueChangePrior | ValueChangeAfter | ValueChangeDifference | ValueRateOfChange # Optional
                "value": Float | Integer | Boolean | String (i.e. "STATE_CHANGE", "FAILURE", etc)
                "window": <DURATION_INTEGER> <"Hour" | "Day" | "Week" | "Month" | "Year">  # Optional, ex. "2 Days"
              },
              "reoccurring_condition": {
                "reoccurring": Integer,
                "duration": Integer,
                "rate": "HOUR" | "DAY" | "WEEK" | "MONTH" | "YEAR"
              }
            },
            {
              "condition_definition": {
                ...
              },
              "reoccurring_condition": null
            }
          ]
        }
      },
      {
        "condition_group_definition": {
          "condition_group_operator": "AND" | "OR",
          "condition_groups": [
            {
              "condition_definition": {
                ...
              },
              "reoccurring_condition": null
            },
            {
              "condition_group_definition": {
                "condition_group_operator": "AND" | "OR",
                "condition_groups": [
                  {
                    "condition_definition": {
                      ...
                    },
                    "reoccurring_condition": {
                      ...
                    }
                  }
                ]
              }
            }
          ]
        }
      }
    ]
  },
  "assign_to": {
    "assignment_type": "INDIVIDUAL" | "TEAM" | "ROUTE" | "ALL",
    "team_name": "<NAME_OF_TEAM>",
    "individual": "<USERNAME>",
    "route": "<ROUTE_ID>"
  }
}
```


## Workflow query structure

We can store each workflow query as json

The json is split into 3 components

- **Well Source**
- **Conditions** (called `condition_group_definition`)
- **Assign To**



## Well Source
Key Name - `well_source`

Accepted Values: “ALL” or [“NODE_1”,”NODE_2”,...]

## Conditions
Key Name - `condition_group_definition`

Description: For the wells listed above, one or more must meet the conditions built in the following structure:
```
{ condition }
AND | OR
{ condition }
AND | OR
{ condition }
...
```

Each `{ condition }` may contain a nested condition, which equates to parentheses in a standard query
```
{ condition }
AND | OR
{
    	{ nested_condition }
    	AND | OR
    	{ nested_condition }
    	AND | OR
    	{ nested_condition }
    	...
}
AND | OR
{ condition }
...
```

Each { condition} will defines a single criterion that must be met.
The { condition } is structured as a dictionary with the following keys:
```
{
  condition_definition required
  “reoccurring_condition” optional
}
```

The condition_definition key defines a specific condition that must met, and is in the following format:
```
{
  “data_feed”
  “source”
  conditional_operator
  “value”
  “from”
  “to”
  “variance”
  “percent”
  “period”
  “rate”
}
```

`data_feed`: required

Accepted Values: TASQ_PREDICTION, SIGNAL, DAILY_VALUE, SETPOINT, CONFIGURATION, EOT

`source`: required

If data_feed is:
- **TASQ_PREDICTION:** Valid sources include (For State Change: "FILLAGE", "SPM", "STROKE_LENGTH","OFFTIME","PO_STROKES","HI_LOAD","LOW_LOAD", etc), (For Failure: "PLUNGER", etc)
- **SIGNAL:**  Valid sources include "FILLAGE", "SPM", "STROKE_LENGTH","OFFTIME","PO_STROKES","HI_LOAD","LOW_LOAD",
- **DAILY_VALUE:** Valid sources include "OIL", "WATER", "GAS"
- **SETPOINT:** Valid sources include "FILLAGE", "SPM", "STROKE_LENGTH","OFFTIME","PO_STROKES","HI_LOAD","LOW_LOAD",
- **CONFIGURATION:** Valid sources include "SINKER_BARS", "PUMP_SIZE",
- **EOT:** Valid sources include null

`conditional_operator`: required

Accepted Values: “STATE_CHANGE”, “FAILURE”, “PREDICTION”, “GREATER_THAN”, “LESS_THAN”, “VALUE_CHANGE”, “VALUE_RATE_OF_CHANGE”, “STD_DEV”, “IQR”, “VARIABILITY”
Conditions
- **STATE_CHANGE:** No a additional fields required
- **FAILURE:** No additional fields required
- **PREDICTION:** No additional fields required
- **GREATER_THAN:** "value" field required
- **LESS_THAN:** "value" field required
- **VALUE_CHANGE:** "from", "to" fields required
- **VALUE_RATE_OF_CHANGE:** "percent", "period", "rate" fields required
- **STD_DEV:** "value" field required
- **IQR:** No additional fields required
- **VARIABILITY:** "variance" field required

`value`: required under certain conditions  
Description: The value to be compared by the condition
Accepted Values: float, string, integer, boolean


`from`: required under certain conditions  
Description: Start value for a range
Accepted Values: float


`to`: required under certain conditions  
Description: End value for a range
Accepted Values: float


`variance`: required under certain conditions  
Accepted Values: float


`percent`: required under certain conditions  
Accepted Values: float


`period`: required under certain conditions  
Accepted Values: integer


`rate`: required under certain conditions  
Accepted Values: HOUR, DAY, WEEK, MONTH, YEAR


The reoccurring_condition key adds an additional “reoccurring” requirement to the criterion defined in condition_definition:
```
{
  “reoccurring”
  “duration”
  “rate”
}
```

`reoccurring`: required  
Description: number of times the condition_definition is met
Accepted Values: Integer


`duration`: required  
Description: total time in which the number of reoccurrences must occur
Accepted Values: Integer


`rate`: required  
Description: describes the metric used for “duration”
Accepted Values: HOUR, DAY, WEEK, MONTH, YEAR


## Assign To
Key Name - `assign_to`

```
{
  "assignment_type": String
  "team_name": String
  "username": String
}
```
`assignment_type`: required  
Accepted Values: "TEAM" | "ALL" | "INDIVIDUAL"


`team_name`: required if assignment_type is "TEAM"  
Accepted Values: "<TEAM_NAME>"


`username`: required if assignment_type is "INDIVIDUAL"  
Accepted Values: "<USER_EMAIL>"




## Example

Take the following statement
*(this query doesn't make much sense...
but hopefully helps show how things can be structured)*:

```
Send a tasq to TEAM_1 if any well reports a ((peak load state change that has occurred 3 times within 20 hours) OR (min load state change that has occurred twice in 4 days) OR (a plunger failure occurred)) OR (the mean fillage for the last 3 days is greater than 10 OR ((fillage has a value change of 2 to 10 AND reoccurs 3 times in 20 days) AND (peak load has a value change from 4 to 14)))
```
Would be written to the backend the following way
```
{
  "well_source": "ALL",
  "condition_group_definition": {
    "condition_group_operator": "OR",
    "condition_groups": [
      {
        "condition_group_definition": {
          "condition_group_operator": "OR",
          "condition_groups": [
            {
              "condition_definition": {
                "data_feed": "TASQ_PREDICTION",
                "source": "PEAK_LOAD",
                "conditional_operator": "EQUAL_TO",
                "value": "STATE_CHANGE"
              },
              "reoccurring_condition": {
                "reoccurring": 3,
                "duration": 20,
                "rate": "HOUR"
              }
            },
            {
              "condition_definition": {
                "data_feed": "TASQ_PREDICTION",
                "source": "MIN_LOAD",
                "conditional_operator": "EQUAL_TO",
                "value": "STATE_CHANGE"
              },
              "reoccurring_condition": {
                "reoccurring": 2,
                "duration": 4,
                "rate": "DAYS"
              }
            },
            {
              "condition_definition": {
                "data_feed": "TASQ_PREDICTION",
                "source": "PLUNGER",
                "conditional_operator": "EQUAL_TO",
                "value": "FAILURE"
              },
              "reoccurring_condition" null
            }
          ]
        }
      },
      {
        "condition_group_definition": {
          "condition_group_operator": "OR",
          "condition_groups": [
            {
              "condition_definition": {
                "data_feed": "SIGNALS",
                "source": "FILLAGE",
                "conditional_operator": "GREATER_THAN",
                "operational_modifier": "Mean",
                "value": 10,
                "window": 3 Days
              },
              "reoccurring_condition": null
            },
            {
              "condition_group_definition": {
                "condition_group_operator": null,
                "condition_groups": [
                  {
                    "condition_definition": {
                      "data_feed": "SIGNALS",
                      "source": "FILLAGE",
                      "conditional_operator": "ValueChangePrior",
                      "value": 2,
                      "window": 4 Days
                    }
                  },
                  {
                    "condition_definition": {
                      "data_feed": "SIGNALS",
                      "source": "FILLAGE",
                      "conditional_operator": "ValueChangeAfter",
                      "value": 10,
                      "window": 4 Days
                    },
                    "reoccurring_condition": null
                  }
                ]
              }
            }
          ]
        }
      }
    ]
  },
  "assign_to": {
    "assignment_type": "TEAM",
    "team_name": "TEAM_1"
  }
}
```

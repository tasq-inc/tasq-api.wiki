# task-workflow-service

Quick links:
- [JSON Structure Reference](#structure-reference)
- [JSON Structure Example](#example)


# Structure Reference

```
{
  "Settings": {
    "version": "1.0",
    "well_source": "ALL" | ["NODE_1", "NODE_2", ... ],
    "assign_to": {
      "assignment_type": "INDIVIDUAL" | "TEAM" | "ROUTE" | "ALL",
      "team_name": "<NAME_OF_TEAM>",
      "individual": "<USERNAME>",
      "route": "<ROUTE_ID>"
    },
    "conditions": [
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
        "type": "condition_operator",
        "value": "AND" | "OR",
      },
    ]
  },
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
  ”conditional_operator”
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

```
{
    "version": "1.0",
    "well_source": [
      "WellName 38A-89B"
    ]
    "assign_to": {
      "assignment_type": "ROLE",
      "role": "Engineers"
    },
    "conditions": [
      {
        "condition_group_definition": {
          "conditional_operator": "GREATER_THAN",
          "data_feed": "SIGNAL",
          "operational_modifier": "",
          "source": "PEAK_LOAD",
          "value": "20000",
          "window": "48 hours"
        },
        "type": "condition"
      },
      {
        "type": "condition_operator",
        "value": "AND"
      },
      {
        "condition_group_definition": {
          "conditional_operator": "GREATER_THAN",
          "data_feed": "EVENT",
          "operational_modifier": "",
          "source": "MALFUNCTION_SETPOINT",
          "value": "20000",
          "window": "48 hours"
        },
        "type": "condition"
      }
    ],
  }
```

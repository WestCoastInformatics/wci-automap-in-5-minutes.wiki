This page contains information on the underlying model objects that the service use for input/output and what the various fields do or mean.

### Tasks

The standard entry point for automated mapping is a task.  This specifies the basic information about the request and settings for the call-level parameters to determine the behavior of the overall mapping effort. Start by looking at a sample task that makes use of key features

```
{
  "topAnswer": true,
  "minConfidence": 0.80,
  "maxResults": 10,
  "audit": false,
  "tags": [
    { "key": "internalId", "value": "12345" }
  ],
  "terms": [
    {
      "entityType": "condition",
      "term": "heart attack",
      "inputType": "string"
    }
  ],
}
```




### Terms



### Term Mappings



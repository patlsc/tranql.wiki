## Workflow 4 Overview

### ICEES:

>stratify/cluster by Sex2 (Male vs Female) and return phenotypes that demonstrate a significant difference between the strata. The phenotypes will be diagnoses and certain demographic variables 

A curl query for population_of_individual_organisms->phenotypic_feature with Sex2="Male":
```
curl -k -XPOST https://icees.renci.org/2.0.0/knowledge_graph -H "Content-Type: application/json" -d '{"query_options":{"table":"patient","year":2010,"feature":{"Sex2":{"operator":"=","value":"Male"}},"maximum_p_value":1},"machine_question":{"nodes":[{"id":"n00","type":"population_of_individual_organisms"},{"id":"n01","type":"phenotypic_feature"}],"edges":[{"id":"e00","type":"association","source_id":"n00","target_id":"n01"}]}}'
```
The readable ICEES query:

```
{
    "query_options": {
        "table": "patient", 
        "year": 2010,
        "feature": {
            "Sex2": {
                "operator": "=",
                "value": "Male"
            }
        }, 
        "maximum_p_value":1
    }, 
    "machine_question": {
        "nodes": [
            {
                "id": "n00",
                "type": "population_of_individual_organisms"
            },
            {
                "id": "n01",
                "type": "phenotypic_feature"
            }   
        ], 
        "edges": [
            {
                "id": "e00",
                "type": "association",
                "source_id": "n00",
                "target_id": "n01"
            } 
        ]
    }
}'
```

ICEES already has functionality for sex-based stratification including and excluding non male/female options, but I have not been able to make queries that demonstrate "significant difference" between them.

>We will need to capture directionality as part of the output for the workflow

I take this as meaning information regarding relative frequencies of events in more depth than it currently exists e.g. contingency tables, boolean information along edges representing whether x increases/decreases y, odds ratios etc. To my knowledge ICEES does not currently support this, but I believe support for these kinds of operations is being worked on i.e. there will just be the matter of displaying it. Update: something like this is intended to be a feature of [robokop-viewer](https://github.com/xu-hao/robokop-viewer)

### ROBOKOP:

>The output list will be passed to ROBOKOP for execution of queries in the form: "disease or phenotypic feature -> gene -> biological process/activity -> chemical substance" and/or "disease or phenotypic feature -> gene -> biological process/activity -> gene -> drug".

* `disease_or_phenotypic_feature->gene->biological_process_or_activity->chemical_substance`
	There is no disease_or_phenotypic_feature->gene hierarchy in ROBOKOP, its closest working relative is disease->gene. Example Tranql query:
    ```
    select disease->gene->biological_process_or_activity->chemical_substance
        from "/graph/gamma/quick"
        where disease="asthma"
    ``` 

* `disease->gene->biological_process_or_activity->gene->drug`
	There is no gene->drug hierarchy, in addition to the lack of a disease/phenotypic_feature->gene mentioned before. gene->chemical_substance works.

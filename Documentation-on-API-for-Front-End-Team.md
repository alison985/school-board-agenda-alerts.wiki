
## /agendas

Prints agendas list of any *upcoming* school board meetings in order by date ascending.

* `page_size` is 20 but can be changed with URI parameter (i.e. ?page_size=30)
* `keyword_flag` is a parameter for whether any of the keywords were found in the agenda document. It takes `True`, `False`, and `All`. If not provided it defaults to `True`.
* `city`
* `state`

### Example Output
```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "school_district": {
        "name": "Bement Community Unit School District",
        "mailing_city": "Bement",
        "mailing_state": "IL"
      },
      "meeting_at": "2016-12-15T01:30:00Z",
      "link_to_agenda": "http://www.bement.k12.il.us/vimages/shared/vnews/stories/53da732369511/DOC120916.pdf",
      "keyword_flag": true,
      "keywords": "bathroom"
    }
  ]
}
```

## /agendas/_id_

* _`id`_ is the agenda unique identifier. It will work for any agenda id not just those that are upcoming.
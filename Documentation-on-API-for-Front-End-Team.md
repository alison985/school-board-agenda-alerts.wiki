
/agendas

Prints agendas list of any *upcoming* school board meetings in order by date ascending.

* `page_size` is 20 but can be changed with URI parameter (i.e. ?page_size=30)
* `keyword_flag` is a parameter for whether any of the keywords were found in the agenda document. It takes `True`, `False`, and `All`. If not provided it defaults to `True`.

/agendas/_id_

* _`id`_ is the agenda unique identifier. It will work for any agenda id not just those that are upcoming.
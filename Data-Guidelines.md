The data structure the CRF Heat Map expects is one record per participant ID, per visit, per form.  These variables are expected:

* sitename
* subjectnameoridentifier
* foldername
* formoid
* is_partial_entry
* DATA_PAGE_VERIFIED
* ready_for_freeze
* is_frozen
* is_signed
* is_locked
* open_query_cnt
* answer_query_cnt
* SubjFreezeFlg
* status
* subset1
* subset2
* subset3

## Data Suggestions

- The database subset variables (`subset1`, `subset2`, `subset3`) shall contain values of at most 10 characters.
- The database subset variables (`subset1`, `subset2`, `subset3`) shall not contain empty strings.  Replace them with _N/A_.
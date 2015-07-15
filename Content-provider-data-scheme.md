I'll need to carry out the following operations (bold are a priority):
* **Create category (category name)**
  * `/categories` 
* **Created entry (category id/name, date entered, amount)**
  * `/entries`
* **Read category** (category id) - returns the sum of costs between dates for all child entries
  * `/categories/#`
* **Read categories**
  * `/categories`
* Read entry (given id)
  * `/entries/#`
* **Read entries (given category)**
  * `/entries` (query category)
* Read entries (given date)
  * `/entries` (query date)
* Read entries (given cost)
  * `/entries` (query cost)
* Update entry (entry id, date to edit, amount to edit)
* Update entries (old category name -> new category name) [if new category name exists, merge]
* Delete entry (entry id)
* Delete entries (by category)
* Delete entries (by date)
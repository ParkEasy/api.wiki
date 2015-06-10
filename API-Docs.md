**Closest**
----
  Gibt die günstigsten Parkmöglichkeiten zurück

* **URL**

  /closest

* **Method:**
  
  `GET`
  
*  **URL Params**

   **Required:**
 
   `lat=[double]`
   `lon=[double]`

   **Optional:**
 
   `speed=[double]`
   `hours=[integer]`

* **Success Response:**
  
  <_What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect!_>

  * **Code:** 200 <br />
    **Content:** `{"state":"parking","distance":0.0,"parking":{"id":"P2.09","name":"P2.09","price":1.3,"type":2,"redpoint":null,"description":"Einfahrt: Frangenheimerstr., Ausfahrt : Frangenheimerstr."}}` oder `{"state":"driving","radius":400.0,"parking":[{"id":"P2.36","name":"P2.36","price":1.3,"type":2,"coord":[50.9346708,6.9136834]},{"id":"563","name":"Geibelstr. 29","price":0.5,"type":1,"coord":[50.930311921132862,6.9170574515418464]},{"id":"P2.22","name":"P2.22","price":1.3,"type":2,"coord":[50.933695,6.9190478]},{"id":"P2.14","name":"P2.14","price":1.3,"type":2,"coord":[50.9332944,6.9192939]},{"id":"P2.09","name":"P2.09","price":1.3,"type":2,"coord":[50.9330011,6.9200684]}]}`
 
* **Error Response:**

  <_Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be._>

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Log in" }`

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

* **Notes:**

  Speed is meters per seconds!
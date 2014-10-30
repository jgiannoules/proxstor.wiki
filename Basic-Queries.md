### Basic Queries

#### "Where" Queries

* Where is Bob?
  ```
  /checkin/user/{bob_id}
  ```
* What is Lucy's movement (Locality) history?
```
/locality/user/{lucy_id}
```
* Where were my friends last night?  [NOT FITTING IN]
* Where are my close friends right now?
* Where are Sally's friends?
* Where does Lucy typically go on Saturday night?

#### "Who" Queries

* Who else is here (where I am)? [WIP]
```
/query

{
    userid: {my_id}
}
```
* Which of my friends are here with me? [WIP]
```
/checkin/user/<my_id>/knows/strength/{friend_strength}
```
* Who is at Starbucks?
```
/query

{
    userid: {my_id}
    locationid: {starbucks_id}    
}
```
### Basic Queries

#### "Where" Queries

* Where is Bob?
```
/checkin/user/{bob_id}
```
* What is Lucy's movement history?
```
/locality/user/{lucy_id}
```
* Where were my friends last night?  [NOT FITTING IN]
```
for each friend:
 /query/locality

{
    userid: {my_id}
    strength: {friend_strength}
    start: {datetime_evening_start}
    end: {datetime_evening_end}
}
```
* Where are my close friends right now?
* Where are Sally's friends?
* Where does Lucy typically go on Saturday night?

#### "Who" Queries

* Who else is here (where I am)? [WIP]
```
/query/user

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
/query/user

{
    userid: {my_id}
    locationid: {starbucks_id}    
}
```
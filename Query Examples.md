### Query Examples

This page contains some example queries supported by ProxStor.

#### "Where" Queries

* Where is Bob?
```
/checkin/user/{bob_id}
```
* What is Lucy's movement history?
```
/locality/user/{lucy_id}
```
* Where was I last Friday?
```
/query/locality

{
    userid: {my_id}
    start: {datetime_friday_start}
    end: {datetime_friday_end}
}
```
* Where are my close friends?
```
/query/locality/knows

{
    userid: {my_id}
    strength: {close_friend_strength}
}
```
* Where are Sally's friends?
```
/query/locality/knows

{
    userid: {sally_id}
    strength: {sally_friend_strength}
}
```
* Where were my friends last night?
```
/query/locality/knows

{
    userid: {my_id}
    strength: {friend_strength}
    start: {datetime_evening_start}
    end: {datetime_evening_end}
}
```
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
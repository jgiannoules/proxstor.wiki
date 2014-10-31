### Query Examples

This page contains some example queries supported by ProxStor.

#### "Where" Queries

All these queries return a Locality {,list}. The returned Locality indicates the Locality represents a check-in which matches the criteria.

##### Where is Bob?
Here the /checkin URI is used to obtain the active (if any) Locality for Bob.
```
/checkin/user/{bob_id}
```
The full /query version would look like the below.
```
/query

{
    userid: {bob_id}
}
```
##### What is Lucy's movement history?
Here the /locality URI is used to obtain the Locality history of Lucy. Note that the returned list does not including current location and is currently capped at 1024 entries.
```
/locality/user/{lucy_id}
```
##### Where was I last Friday?
Here the complex query interface for locality is used. The query itself contains the requester's ID and the starting and ending date/time. An application requesting the information must compute these date/time values from the user's request for 'last Friday'.
```
/query/locality

{
    userid: {my_id}
    start: {datetime_friday_start}
    end: {datetime_friday_end}
}
```
##### Where are my close friends?

```
/query/locality/knows

{
    userid: {my_id}
    strength: {close_friend_strength}
}
```
##### Where are Sally's friends?
```
/query/locality/knows

{
    userid: {sally_id}
    strength: {sally_friend_strength}
}
```
##### Where were my friends last night?
```
/query/locality/knows

{
    userid: {my_id}
    strength: {friend_strength}
    start: {datetime_evening_start}
    end: {datetime_evening_end}
}
```
##### Where does Lucy typically go on Saturday night?

#### "Who" Queries

All these queries return Locality

##### Who else is here (where I am)? [WIP]
```
/query/user

{
    userid: {my_id}
}
```
##### Which of my friends are here with me? [WIP]
```
/checkin/user/<my_id>/knows/strength/{friend_strength}
```
##### Who is at Starbucks?
```
/query/user

{
    userid: {my_id}
    locationid: {starbucks_id}    
}
```
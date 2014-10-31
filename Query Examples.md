### Query Examples

This page contains some example queries supported by ProxStor.

All these queries return a Locality {,list}. The returned Locality indicates the Locality represents a check-in which matches the criteria.

#### "Where" Queries

Although all queries return Locality lists, these queries answer questions central to "where" someone is located.

##### Where is Bob?
Here the /checkin URI is used to obtain the active (if any) Locality for Bob. This is a simplified interface offered as an alternative to the query URI.
```
/checkin/user/{bob_id}
```
The full /query version would look like the below.
```
/query

{
    userId: {bob_id}
}
```
##### What is Lucy's movement history?
Here the /locality URI is used to obtain the Locality history of Lucy. Note that the returned list does not include the current location and the results are currently limited to 1024 entries.
```
/locality/user/{lucy_id}
```
##### Where was I last Friday?
Here the complex query interface for locality is used. The query itself contains the requester's ID and the starting and ending date/time. An application requesting the information must compute these date/time values from the user's request for 'last Friday'.
```
/query

{
    userId: {my_id}
    dateStart: {datetime_friday_start}
    dateEnd: {datetime_friday_end}
}
```
##### Where are my close friends?

```
/query

{
    userId: {my_id}
    strength: {close_friend_strength}
}
```
##### Where are Sally's friends?

Simply emphasize that the id is important here, not that it is the submitters id.
````
/query

{
    userId: {sally_id}
    strength: {sally_friend_strength}
}
```
##### Where were my friends last night?
```
/query

{
    userId: {my_id}
    strength: {friend_strength}
    dateStart: {datetime_evening_start}
    dateEnd: {datetime_evening_end}
}
```

#### "Who" Queries

All these queries answer questions central to "who".

##### Who else is here (where I am)?

ProxStor only exposes information on another user if an established "knows" relationship exists. In this case you may ask for 'everyone here whom I know', but not 'all individuals here regardless of my knows relationship to them'.
```
/query

{
    userId: {my_id}
    strength: {strength}
}
```
##### Who is at Starbucks?
```
/query

{
    userId: {my_id}
    strength: {strength}
    locationiId: {starbucks_id}    
}
```

##### Who has been here recently?
This is a form of the 'who is here' query, but in this query specify a dateStart of "recent". Do not specify a dateEnd and ProxStor will interpret this as an query from dateStart through current and return all individuals of greater than or equal knows strength who were checked in during the interval [dateStart, current).
```
/query

{
    userId: {my_id}
    strength: {strength}
    dateStart: {date_recent}
}
```

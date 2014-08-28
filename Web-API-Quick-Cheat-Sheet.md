URI                                           | Method(s)             | Operation(s)
----------------------------------------------|-----------------------|-------------
/users					      | @POST		      | add user
/users/{userid}				      | @GET, @PUT, @DELETE   | get, update, delete user
/users/{userid}/devices			      | @POST		      | add device
/users/{userid}/devices/{devid}		      | @GET, @PUT, @DELETE   | get, update, delete device
/locations				      | @POST		      | add location
/locations/{locid}			      | @GET, @PUT, @DELETE   | get, update, delete location
/locations/{locid}/sensors		      | @POST		      | add sensor
/locations/{locid}/sensors/{sensorid}	      | @GET, @PUT, @DELETE   | get, update, delete sensor
/locations/{locid}/within/{locid2}            | @GET, @POST, @DELETE  | confirm, create, delete within
/locations/{locid}/within                     | @GET                  | get locations locid is within
/locations/{locid}/within/reverse             | @GET                  | get locations within locid
/locations/{locid}/nearby/{distance}          | @GET                  | get locations within distance
/locations/{locid}/nearby/{distance}/{locid2} | @POST, @PUT, @DELETE, @GET | add, update, remove, test distance
/users/{userid}/knows/{strength}	      | @GET                  | get known users
/users/{userid}/knows/{strength}/{otheruserid}| @POST, @PUT, @DELETE  | establish, update, delete known users
/users/{userid}/knows/{strength}/reverse      |	@GET                  | get users who know user
/search/{users, devices, locations, sensors}  |	@POST		      | search users, devices, locations, sensors
/admin/graph				      | @GET, @POST, @DELETE  | status, start, stop database

URI                                           | Method(s)             | Operation(s)
----------------------------------------------|-----------------------|-------------
/user					      | @POST		      | add user
/user/{userid}				      | @GET, @PUT, @DELETE   | get, update, delete user
/user/{userid}/device			      | @POST		      | add device
/user/{userid}/device/{devid}		      | @GET, @PUT, @DELETE   | get, update, delete device
/location				      | @POST		      | add location
/location/{locid}			      | @GET, @PUT, @DELETE   | get, update, delete location
/location/{locid}/sensors		      | @POST		      | add sensor
/location/{locid}/sensors/{sensorid}	      | @GET, @PUT, @DELETE   | get, update, delete sensor
/location/{locid}/within/location/{locid2}            | @GET, @POST, @DELETE  | confirm, create, delete within
/location/{locid}/within                     | @GET                  | get locations locid is within
/location/{locid}/within/reverse             | @GET                  | get locations within locid
/location/{locid}/nearby/distance/{distance}          | @GET                  | get locations within distance
/location/{locid}/nearby/distance/{distance}/location/{locid2} | @POST, @PUT, @DELETE, @GET | add, update, remove, test distance
/users/{userid}/knows/strength/{strength}	      | @GET                  | get known users
/users/{userid}/knows/strength/{strength}/user/{otheruserid}| @POST, @PUT, @DELETE  | establish, update, delete known users
/users/{userid}/knows/strength/{strength}/reverse      |	@GET                  | get users who know user
/search/{users, devices, locations, sensors}  |	@POST		      | search users, devices, locations, sensors
/admin/graph				      | @GET, @POST, @DELETE  | status, start, stop database

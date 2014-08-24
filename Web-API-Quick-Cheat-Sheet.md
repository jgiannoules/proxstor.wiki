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
/search/{users, devices, locations, sensors}  |	@POST		      | search users, devices, locations, sensors
/admin/graph				      | @GET, @POST, @DELETE  | status, start, stop database
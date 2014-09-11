The test applications are broken into two categories:

* Static Data Testing
* Dynamic Data Simulation

#### Static Data Testing

The Static Data Testing application is actually broken into three components:

* Static Data Generation
* Static Data Loading
* Static Data Stressor

##### Static Data Generation

com.giannoules.proxstor.generator.Generator and associated package-level classes generate on-disk _generated_:

* Users
* Devices used by Users
* Locations
* Sensors within Locations
* Locations within Locations
* Locations nearby Locations

The Generator takes the following parameters:

* Number of Users to generate
* Number of unique devices (remember, many Users will have the same _device model_)
* Average number of devices per User
* Number of Locations
* Average number of sensors per Location
* (optional) Random seed

An important aspect of the Generator is that the re-use of all command line options (including Seed) will recreate the same dataset and files for a specific revision of the proxstor-testing and proxstor-connection projects. Thus the (relatively) large data files need not be stored. Because of this performance results will reference a given data set generation with:
```
u/d/a/l/s/r-tag
```

For example:
```
1000/50/2/500/4/539015006218569:gen01
```

The files contain serialized representations of the objects to be loaded into the database. They are in JSON for easy reading.

#### Dynamic Data Simulation

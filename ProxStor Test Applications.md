The test applications are broken into two categories:

* Static Data Testing
* Dynamic Data Simulation

#### Static Data Testing

The Static Data Testing application is actually broken into three components:

* Static Data Generation
* Static Data Loading
* Static Data Stressor

##### Static Data Generation

com.giannoules.proxstor.testing.generator.Generator and associated package-level classes generate on-disk _generated_:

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

###### Static Data Loading

com.giannoules.proxstor.testing.loader.Loader reads in the above generated files and starts multiple worker threads at the task of creating static objects in ProxStor. The progress of the workers is reported during loading. The loader produces a series of JSON files containing the id of the four major static data types. These ids files are used by the next phase.


##### Static Data Stressor

Now that the data has been loaded com.giannoules.proxstor.testing.stressor.Stressor can benchmark the performance of ProxStor by running the following workloads:

1. Retrieve random Users (
2. Retrieve Devices of randomly selected User
3. Retrieve Uses who Know randomly selected User
4. Retrieve random Location
5. Retrieve Sensors from randomly selected Location
6. Retrieve Locations within randomly selected distance from randomly selected Location
7. Retrieve Locations within randomly selected Location
8. Retrieve Locations containing randomly selected Location
9. Test whether a randomly selected Location is within a different randomly selected Location
10. Test whether a randomly selected Location is no more than a randomly selected distance from a different randomly selected Location


#### Dynamic Data Simulation

## Version 0.1 

* Ray tracing Python 
* Ray tracing C 
* Open Street Map format integration 

An other project with a dedicated Indoor OSM format is also visible at http://indoorosm.uni-hd.de/
It would be useful to add cycles as osm relations, in order to avoid having to build it each time a new layout is loaded. 

## Version 0.2

* Layout with multi subsegment
* Code fully tested nose_test with no error 
* Signatures can be saved (.sig)
* Windows installation is now successfull
* Easier installation 
* RSSI with RT has been implemented
* More test coverage using ipython notebooks for automatic documentation generation
* Layout.editor() is more robust.

## Version 0.3 

* Body integration  
* Replacing geomview output by mayavi 
* Full description of API
* Save data in hdf5 

## Version 0.4

* Incremental RT 
The ray tracing using the signature concept is not yet implemented incrementally. One short term goal would be to take advantage of a signature for a given radio link to evaluate faster an other link when teither the Tx or the Rx has moved incrementally
* Integration with scikit-RF (http://www.scikit-rf.org/)
* MIMO system
* WiFi standards
* Indoor Coverage Optimization
* Simpy v2.x => Simpy v3

## Version 0.5 

* Diffraction integration (required for outdoor)

## Version 0.6

* Outdoor and Indoor/Outdoor 

## Version 0.7 

* Multi Level 

- [ ] a bigger project
  - [ ] first subtask #1234
  - [ ] follow up subtask #4321
  - [ ] final subtask cc @mention
- [ ] a separate task
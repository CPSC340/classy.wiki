Supporting multiple courses on one Classy instance would require:

* Support for non-fixed `Admin` and `Staff` teams
* Support for tracking Multiple `Admin` and `Staff` teams
* A tagging system, which can be setup and read from a configuration file
  * Config file should have:
    * `TagID`
    * `Admin` and `Staff` team names (to track)
  * Deliverables will be able to be "tagged" by selecting a `TagID` through the "edit Deliverable" UI
    * Deliverables should only ever be associated to one "tag" at a time
  * Staff and Admins should only be able to see the tags they are associated with.
    * e.g. A staff for `ClassA` should not be able to see/grade a deliverable from `ClassB`
    * This will likely require a restructuring of some of the API end points
  * Student's pages should group and associate deliverables (and their results) with the tags.
* Student's should be able to link to the "Course Website" though their Student Page

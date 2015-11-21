# Scripting Database.DBCon

An important part within the Action Builder is the database connection. A utility class is used to handle the database connection and is Database.DBCon (full qualified name is GSAKWrapper.Database.DBCon). This class is an abstract class and the only derived class we use in GSAKWrapper at this moment is Database.DBConSqlite which implements the SQLite specific behaviour.

The use of Database.DBCon is pretty straight forward and can be seen in some examples.

## Custom SQL functions

SQLite does not support stored procedures. However, SQLite does support custom functions. GSAKWrapper has some custom functions:
- REGEXP(input, pattern) (returns true if pattern is found in input, otherwise false)
- DIST(lat1, lon1, lat2, lon2) (returns the distance between (lat1,lon1) and (lat2,lon2) in kilometers)
- INAREA(lat, lon, area_level, area_name) (returns true if (lat,lon) is within the given area)
- AREANAME(lat, lon, area_level, area_prefix) (returns the name of the area in which (lat,lon) is located)

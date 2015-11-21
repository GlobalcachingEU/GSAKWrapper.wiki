# Scripting Example CC Distance

Below is an example that filters on distance between geocache coordinates and Corrected coordinates.
Notes:
- owner.SelectGeocachesOnWhereClause( is just a helper method. The method itself is:

            public void SelectGeocachesOnWhereClause(string inputTableName, string targetTableName, string whereClause, string innerJoins = "")
            {
                DatabaseConnection.ExecuteNonQuery(string.Format("insert or ignore into {0} select distinct main.Caches.Code as gccode from main.Caches inner join {1} on main.Caches.Code = {1}.gccode {2} where {3}", targetTableName, inputTableName, innerJoins ?? "", whereClause));
            }

- Only the operators '<=' and '>' are supported (but the others could easily be added)
- Geocaches without CC will be ignored and not added to output table (whatever operator is selected)


Script:

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using GSAKWrapper.UIControls.ActionBuilder;
    using System.Globalization;
    
    namespace GSAKWrapper
    {
    	//Filters on the distance between geocache coordinates and corrected coordinates
        public class FilterScript
        {
            public double Distance {get; set;}
    
            public FilterScript()
            {
            	Distance = 3.2;
            }
    
            public bool PrepareRun(ActionImplementation owner, Database.DBCon db, string tableName)
            {
                return true;
            }
    
            public void Process(ActionImplementation owner, ActionImplementation.Operator op, string inputTableName, string targetTableName)
            {
            	switch(op)
                {
            		case ActionImplementation.Operator.LessOrEqual:
            			owner.SelectGeocachesOnWhereClause(inputTableName, targetTableName, string.Format("DIST(Caches.Latitude, Caches.Longitude, Corrected.kAfterLat, Corrected.kAfterLon) <= {0}", Distance.ToString(CultureInfo.InvariantCulture)), innerJoins: "inner join Corrected on main.Caches.Code=Corrected.kCode");
            			break;
            		case ActionImplementation.Operator.Larger:
            			owner.SelectGeocachesOnWhereClause(inputTableName, targetTableName, string.Format("DIST(Caches.Latitude, Caches.Longitude, Corrected.kAfterLat, Corrected.kAfterLon) > {0}", Distance.ToString(CultureInfo.InvariantCulture)), innerJoins: "inner join Corrected on main.Caches.Code=Corrected.kCode");
            			break;
            	}
            }
    
            public void FinalizeRun(ActionImplementation owner)
            {
            }
        }
    }



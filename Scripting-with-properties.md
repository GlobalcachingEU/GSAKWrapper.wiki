# Scripting with properties

Scripts can have properties. These properties can then be set within the action flow editor. This way a filter can be reused multiple times within a flow with different property values. The constructor of the script can set the default values for the properties.

Adding a property is easy. Just add a property to the class. Example:

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using GSAKWrapper.UIControls.ActionBuilder;
    
    namespace GSAKWrapper
    {
        public double TestDouble {get; set;}
        public bool TestBool {get; set;}
        public DateTime TestDateTime {get; set;}

        public class FilterScript
        {   
            public FilterScript()
            {
               TestDouble = 10.01;
               TeststDateTime = DateTime.Now;
            }
    
            public bool PrepareRun(ActionImplementation owner, Database.DBCon db, string tableName)
            {
                return true;
            }

            public void Process(ActionImplementation owner, ActionImplementation.Operator op, string inputTableName, string targetTableName)
            {
            }
    
            public void FinalizeRun(ActionImplementation owner)
            {
            }
        }
    }

The following property types are supported:
- string
- bool
- double
- float
- DateTime (should have a valid default value)

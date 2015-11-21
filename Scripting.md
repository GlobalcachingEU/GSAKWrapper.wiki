# Scripting

As of version V0.7.0.0 the GSAKWrapper supports scripting. There are two kinds of scripts:
- Filter scripts
- Action scripts

Both scripts work in a similar way, but the Action scripts do not have a process method for processing an operator (like '<' or '='). Therefore the section below only describes the Filter scripts.

Default Filter script:

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using GSAKWrapper.UIControls.ActionBuilder;
    
    namespace GSAKWrapper
    {
        public class FilterScript
        {
            //check https://github.com/GlobalcachingEU/GSAKWrapper/wiki for help
    
            public FilterScript()
            {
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

Importent to know is the way the filter is working.

The script constructor:

            public FilterScript()
            {
            }

The constructor can be used to initialize script properties (default script has no property). See the Script with properties page for more information on how to implement properties.

Prepare filter for execution:

            public bool PrepareRun(ActionImplementation owner, Database.DBCon db, string tableName)
            {
                return true;
            }

The PrepareRun is called when the action flow is being started. Here you have the option to prepare for performing the actual filtering. There are 3 parameters:
- owner
- db
- tableName
Where owner is the ActionImplementation object that is executing the script. See Script ActionImplementation page for more information about this object. db Is the database connection (wrapper). tablename Is the table name assigned to this instance of the script. If you want to create a temp table, you need to prepend this name in order to prevent conflict with other instances of this script.

Perfmong actual filtering:

            public void Process(ActionImplementation owner, ActionImplementation.Operator op, string inputTableName, string targetTableName)
            {
            }

This method is called if another block is connected to the output connector of this filter (like '<' or '='). There are 3 parameters:
- owner
- op
- inputTableName
- targetTableName
Where owner is the ActionImplementation object that is executing the script. See Script ActionImplementation page for more information about this object.
op is the operator like '>' or '>='.

inputTableName is the input table that contains the GC codes entering the filter. The table has only one field 'gccode'. Note that the filter should always use this table to only act on the geocaches codes within this table.

targetTableName is the table which holds the result of the filter with the corresponding operator. This table has only one field 'gccode' and can be the input table of another filter.

Finalize run:

            public void FinalizeRun(ActionImplementation owner)
            {
            }

This method is executed after all filters are processed. The resulting table with the geocache codes can be fond in the owner (owner.ActionInputTableName). This method is typically used for action scripts to perform the action on the geocaches that entered the action block.

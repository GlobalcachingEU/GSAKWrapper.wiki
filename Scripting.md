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

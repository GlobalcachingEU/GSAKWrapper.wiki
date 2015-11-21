# Scripting Example Export to Excel

This is a simple export to excel example. This is an Action script.
Notes:
- GSAKWrapper.Excel is added to the using for the extension mehods GetOrCreateRow and GetOrCreateCol
- NPoco is used to fetch the data

Script:


    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using GSAKWrapper.UIControls.ActionBuilder;
    using System.IO;
    using NPOI.SS.UserModel;
    using NPOI.XSSF.UserModel;
    using GSAKWrapper.Excel;
    
    namespace GSAKWrapper
    {
    	//just a simple excel export listing all geocaches codes
        public class ActionScript
        {
        	public string FileName {get; set;}
    
            public ActionScript()
            {
            }
    
            public bool PrepareRun(ActionImplementation owner, Database.DBCon db, string tableName)
            {
                return true;
            }
    
            public void FinalizeRun(ActionImplementation owner)
            {
                using (FileStream stream = new FileStream(FileName, FileMode.Create, FileAccess.Write))
                {
                	IWorkbook wb = new XSSFWorkbook();
                    using (var db = new NPoco.Database(owner.DatabaseConnection.Connection, NPoco.DatabaseType.SQLite))
                    {
                        var geocaches = db.Fetch<DataTypes.GSAKCaches>(string.Format("select Caches.* from Caches inner join {0} on Caches.Code={0}.gccode", owner.ActionInputTableName));
                        var sheet = wb.GetSheet("Demo");
                        int index = 0;
                        var r = sheet.GetOrCreateRow(index);
                        var cell = r.GetOrCreateCol(0);
                        cell.SetCellValue("Code");
    					foreach(var gc in geocaches)
    					{
    						r = sheet.GetOrCreateRow(index);
    						cell = r.GetOrCreateCol(0);
    						cell.SetCellValue(gc.Code);
    					}						
                    }
                	
    			}        	
            }
    
        }
    }


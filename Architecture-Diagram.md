```mermaid
classDiagram
LoginToCoderbyte <|-- RetrieveAndPreprocess
class LoginToCoderbyte{
  +String This section is for class attributes. Are there any?
  -login() session (maybe this doesn't need to be a method - it could just connect when instantiated?)    
    }
RetrieveAndPreprocess <|-- SaveToDB
class RetrieveAndPreprocess{
  -retrieve_and_union(session, assessments) dataframe
  +preprocess_results(dataframe, col_types) dataframe
}
DBConnect <|-- SaveToDB
DBConnect <|-- ReadFromSQL
class DBConnect{
  -db_connect()
}
class SaveToDB{
  -dataframe_to_db()
}

class ReadFromSQL{
  -read_sql(table_name, db_engine)
  -process_data()
}
ReadFromSQL <|-- SQLToSheets
class SQLToSheets{
  -base64_to_json(b64) json_dict
  -sqltosheets()
}



```
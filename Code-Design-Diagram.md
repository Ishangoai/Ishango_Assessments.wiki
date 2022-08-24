https://en.wikipedia.org/wiki/SOLID

Aim for high cohesion (functions in a class to be performing tasks that are related to each other) and low coupling (classes should not depend too much on each other) using the [single-responsibility-principle](https://betterprogramming.pub/the-single-responsibility-principle-explained-in-python-622e2d996d86).

<img width="683" alt="image" src="https://user-images.githubusercontent.com/15682787/186341263-5965217d-ade5-486d-9276-6f59b6e0db57.png">


```mermaid
classDiagram
LoginToCoderbyte <|-- RetrieveAndPreprocess
class LoginToCoderbyte{
  +String This section is for class attributes. Are there any?
  -login() session (method or when instantiated?)    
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
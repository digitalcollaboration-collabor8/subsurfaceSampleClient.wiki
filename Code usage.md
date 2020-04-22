# Example code usage    

The library can also be used as a third party dependency or as inspiration for your own client.


## Example code usage

#### Data conversion and how to convert query results to other formats

In the drilling_frames module there is examples of how to convert the result from a Collabor8 platform drilling GraphQL query to a Pandas dataframe to be used for further processing


#### Get a authorization token using environment variables

```python
from subsurfaceCollabor8 import auth
....
.....
 def get_token():
        authInfo=auth.AuthInfo() 
        authInfo.init_from_env_vars()
        authObj=auth.Authenticate(authInfo) 
        try:
             token=authObj.authenticate()
             return token
        except Exception as err:
            raise Exception('Failed in getting token:'+str(err)) 
```


#### Validate a report using environment variables

```python
from subsurfaceCollabor8 import auth
from subsurfaceCollabor8 import reports
....
.....
 def validate_report(self,file_path:str):
        authInfo=auth.AuthInfo()
        try:
            authInfo.init_from_env_vars()
            authObj=auth.Authenticate(authInfo) 
            token=authObj.authenticate()
            report=reports.Reports(reports.ReportType.DDRML,
            file_path,
            token)
            return report.validate()
        except Exception as err:
             raise Exception('Failed in validating file:'+str(err))  
```

#### Submit a report using environment variables

```python
from subsurfaceCollabor8 import auth
from subsurfaceCollabor8 import reports
....
.....
 def submit_report(self,file_path:str):
        authInfo=auth.AuthInfo()
        try:
            authInfo.init_from_env_vars()
            authObj=auth.Authenticate(authInfo) 
            token=authObj.authenticate()
            report=reports.Reports(reports.ReportType.DDRML,
            file_path,
            token)
            return report.submit()
        except Exception as err:
             raise Exception('Failed in submit of file:'+str(err))  
```


#### Query the system through GraphQL

```python
from subsurfaceCollabor8 import auth
from subsurfaceCollabor8 import graph
....
....
def run_sample_query(self):
        query='''query{
        metadata {
            facilities(referenceId:"18116481"){
                name
                id
                created
                createdBy
                referenceId
                code
                type
                aliases {
                    name
                    code
                    description
                }
            }
        
        }
    }'''
        authInfo=auth.AuthInfo()
        try:
            authInfo.init_from_env_vars()
            authObj=auth.Authenticate(authInfo) 
            token=authObj.authenticate()
            query_obj=graph.Graph(token)
            result=query_obj.query(query)
            print ('result:'+str(result))
        except Exception as err:
            self.fail("Query failed with error:"+str(err))
```

#### Query the system for drilling activities, converting it to a panda normalized dataframe and then write result to Excel

```python
 from subsurfaceCollabor8 import queries
 from subsurfaceCollabor8 import auth
 from subsurfaceCollabor8 import graph
 from subsurfaceCollabor8 import drilling_frames
 from subsurfaceCollabor8 import frame_utils
 import os

 def get_activities_to_excel(token:str,excel_file:str): 
        start="2020-01-21T23:00:00.000Z"
        end="2020-03-26T12:00:00.000Z"
        entity="34/4-M-4 H"
        query=queries.get_drilling_activity_query(start,end,entity)
        try:
            query_obj=graph.Graph(self.token)
            result=query_obj.query(query)
            #have the dict send it to a panda frame creation
            normalized_frame=drilling_frames.activities_to_frame(result)
            #write the data to a csv file
            frame_utils.frame_to_excel(normalized_frame,excel_file)
            print ("Excel result written to:"+result_file)
        except Exception as err:
            self.fail("Query drilling activities failed with error:"+str(err))         
```




Look in the test suite for more examples
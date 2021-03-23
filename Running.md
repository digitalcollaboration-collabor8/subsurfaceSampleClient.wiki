# Running and downloading data


## Help on options for client

Run the command **python3 -m subsurfaceCollabor8 drilling --help** to display possible drilling options for the sample client

Run the command **python3 -m subsurfaceCollabor8 production --help** to display possible drilling options for the sample client

Run the command **python3 -m subsurfaceCollabor8 publish --help** to display possible publish options for the sample client

### Publish a report file

This example demonstrates how to publish daily drilling report from the command line. The client is capable of publishing all report types

1. Make sure the client is installed with python3 and any needed libraries as described above
2. Make sure that you have configured the required Azure environment variables as described above
3. Example to publish a drilling report run the command
   1. **python3 -m subsurfaceCollabor8 publish --log="./log.txt" --reporttype="DDR-GOV" --reportfile="./ddrml-report.xml"**


### Downlod drilling data activities to Excel

This example demonstrates how to query for drilling activity data for a given wellbore and period and save the result to an excel file.

1. Make sure the client is installed with python3 and any needed libraries as described above
2. Make sure that you have configured the required Azure environment variables as described above
3. Example to download drilling activities for wellbore "34/4-M-4 H" in period 2020-01-21 to 2020-03-26 run the command
   1. **python3 -m subsurfaceCollabor8 drilling --datatype="activities" --format="excel" --start="2020-01-20" --end="2020-03-26" --wellbore="34/4-M-4 H" --log="./log.txt" --output="./excel_data/activities.xlsx"**
4. Example to download drilling status_info for wellbore "34/4-M-4 H" in period 2020-01-21 to 2020-03-26 run the command
   1. **python3 -m subsurfaceCollabor8 drilling --datatype="status_info" --format="excel" --start="2020-01-20" --end="2020-03-26" --wellbore="34/4-M-4 H" --log="./log.txt" --output="./excel_data/activities.xlsx"**
5. Example to download drilling lithologies for wellbore "34/4-M-4 H" in period 2020-01-21 to 2020-03-26 run the command
   1. **python3 -m subsurfaceCollabor8 drilling --datatype="lithology" --format="excel" --start="2020-01-20" --end="2020-03-26" --wellbore="34/4-M-4 H" --log="./log.txt" --output="./excel_data/activities.xlsx"**
6. Example to download drilling lithologies for wellbore "34/4-M-4 H" using rolldays function which will roll the date range automatically based on set days e.g. rolldays=5 will take current date minus 5 days
   1. **python3 -m subsurfaceCollabor8 drilling --datatype="lithology" --format="excel" --rolldays=5 --wellbore="34/4-M-4 H" --log="./log.txt" --output="./excel_data/activities.xlsx"**

### Download production volumes to Excel

This example how to query for produced volumes for a given asset. The datamodel used in Collabor8 exposes this under the production object and in order to query the system one needs to know if one wants to query for production, injection, consumption and so on up-front (one can though combine all of these into one query if running directly against the GraphQL endpoint on the Collabor8 platform).

1. Make sure the client is installed with python3 and any needed libraries as described above
2. Make sure that you have configured the required Azure environment variables as described above
3. Example to download produced volumes for asset "GINA KROG" in period 2020-01-21 to 2020-03-26 run the command
   1. **python3 -m subsurfaceCollabor8 production --datatype="Production" --format="excel" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_produced_volumes.xlsx"**
4. 3. Example to download injected volumes for asset "GINA KROG" in period 2020-01-21 to 2020-03-26 run the command
   1. **python3 -m subsurfaceCollabor8 production --datatype="Injection" --format="excel" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_injected_volumes.xlsx"**
5. Example to download produced volumes for asset "GINA KROG" in using rolldays function run the command
   1. **python3 -m subsurfaceCollabor8 production --datatype="Production" --format="excel" --rolldays=5 --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_produced_volumes.xlsx"**
7. Example to download several data types at the same time for a given field
**python3 -m subsurfaceCollabor8 production --datatype="Production,Consumption,Comments" --format="excel" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_produced_volumes.xlsx"**
8. Example to download only data for a specific product for the field
**python3 -m subsurfaceCollabor8 production --datatype="Production" --format="excel" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_produced_volumes.xlsx" --product="oil"**
9. Example to download only data reported as part of a monthly governmental report
**python3 -m subsurfaceCollabor8 production --datatype="Production" --format="excel" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_produced_volumes.xlsx" --reporttype="MPRML-GOV"**
10. Example to download only data reported as part of a daily production report
**python3 -m subsurfaceCollabor8 production --datatype="Production" --format="excel" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_produced_volumes.xlsx" --reporttype="DPR"**
9. Example to download only data repored as part of a daily production report with an additional filter filtering on that the data period should be "day"
**python3 -m subsurfaceCollabor8 production --datatype="Production" --format="excel" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./excel_data/gina_krog_produced_volumes.xlsx" --product="oil" --debug --filter="data_periods:["\""day"\""]"**

### Download production volumes to xml

This example how to query for produced volumes for a given asset. The datamodel used in Collabor8 exposes this under the production object and in order to query the system one needs to know if one wants to query for production, injection, consumption and so on up-front (one can though combine all of these into one query if running directly against the GraphQL endpoint on the Collabor8 platform).

1. Make sure the client is installed with python3 and any needed libraries as described above
2. Make sure that you have configured the required Azure environment variables as described above
3. Example to download produced volumes for asset "GINA KROG" in period 2020-01-21 to 2020-03-26 run the command
   1. **python3 -m subsurfaceCollabor8 production --datatype="Production" --format="xml" --start="2020-01-20" --end="2020-03-26" --asset="GINA KROG" --log="./log.txt" --output="./xml_data/gina_krog_produced_volumes.xml"**

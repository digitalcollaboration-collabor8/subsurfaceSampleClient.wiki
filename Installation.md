# How to install the client or use it as a library 


This repository can be used in 2 ways, as a client library for your own Python3 project or as a standalone Python3 client that you can use directly to interact with the Collabor8 platform.


## Requirements prior to installing this package

### Software needed

1. You need to have installed a version of Python 3, presumably >= 3.6
2. You need to have installed the python 3 package manager pip3

### Configuration needed

In order to use this library you will need to have a machine to machine account for the Collabor8 platform. Once you have this you need to configure the below environment variables locally with the information you recieve as part of the m2m user creation process.

1. AzureClientId - the client id from Azure
2. AzureClientSecret - the client secret from Azure
3. AzureTokenUrl - the token url from azure
4. AzureResourceId - the azure resource id to authenticate against
5. AzureFileDownloadUrl - the url from where to download files in azure
6. AzureSubscriptionKey - the service subscription key to use when calling the api's
7. AzureGraphUrl - the url for graph queries
8. AzureValidateUrl - the url to use for validation of reports
9. AzureSubmitUrl - the url to use for submital of reports

### Python dependencies for this library

* pandas>=1.03
* requests>=2.23.0
* openpyxl>=3.0.0
* click>=7.1.1
* xmltodict >= 0.12.0

### Installing locally

Once you have configured the above requirements you are ready to install this package.

You can either install it using the pip3 package manager or download the required dependencies manually.

To install using the pip3 package manager run the below command in the folder where you downloaded all of this (in the folder containing the read me file)

**pip3 install --user -e .**

Afterwards you can run the client e.g. with the command **subsurfaceCollabor8 drilling --help** to display the help message and verify that things are working as supposed.

### To run it without installing the package

You can also run the package directly without installing it using the standard python3 command

**pyhton3 -m subsurfaceCollabor8 --help** which displays the help message


### Running unittests







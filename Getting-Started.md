### First Steps ###

#### Create Settings File ####

You can create an example Settings file by running the IniSettingsTests.GenerateIniSettingsFile test. This will create a settings file with dummy values at the location you specify for the file. Settings files are in the ini file format.

~~~ 
[Section]
FieldKey = FieldValue
~~~

#### Configure Web.Config ####

Under appSettings tag ensure the SettingsFileLocation element exists and is set to the settings file location.

~~~
 <appSettings>
    <add key="SettingsFileLocation" value="C:\PathToFile\LicenseGeneratorWorkflow.ini" />
    ...
  </appSettings>
~~~

#### Email Template File Locations ####

A email is sent to the user and to the administrator when a payment is received. Make sure you specify a valid location for the various email template files.

#### CryptoLicense File Location ####

For generating serials, each product needs a Crypto Licensing File. Make sure the location of this file is specified correctly in the settings file.
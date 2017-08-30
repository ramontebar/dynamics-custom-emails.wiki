This page describes how the solution was developed and what utilities were used.

The current Dynamics 365 (CRM) utility has been developed using the next tools:
* [Microsoft Visual Studio 2017](https://www.visualstudio.com/)
* [Dynamics 365 Developer Toolkit](https://marketplace.visualstudio.com/items?itemName=DynamicsCRMPG.MicrosoftDynamicsCRMDeveloperToolkit)
* [xRM Test Framework](https://xrmtestframework.codeplex.com/)
* [Json.NET](https://www.newtonsoft.com/json)
* [ILMerge](https://github.com/Microsoft/ILMerge)

## [Dynamics 365 (CRM) Developer Toolkit](https://marketplace.visualstudio.com/items?itemName=DynamicsCRMPG.MicrosoftDynamicsCRMDeveloperToolkit)
As part of the Dynamics 365 (CRM) SDK, you can download this utility for Visual Studio which allows to develop extensions quicker.
Currently this toolkit is only compatible with Visual Studio 2015, but you can trick it and make it compatible with Visual Studio 2017 as well, see the [next article](https://community.dynamics.com/enterprise/b/dynamics365fordevelopers/archive/2017/03/07/install-dynamics-365-developer-toolkit-with-visual-studio-2017).

## [xRM Test Framework](https://xrmtestframework.codeplex.com/)
To test the code here developed, we have used the testing framework xRM Test Framework that provides some great facilities to test custom workflow activities and plugins. Please note this framework has 2 additional dependencies:
* [Microsoft Fakes](https://msdn.microsoft.com/en-us/library/hh549175.aspx)
* [MOQ](https://github.com/Moq/moq4/wiki/Quickstart)

Currently the solution has been tested with more than 35 programmatically tests, including unit tests and integration tests. So every time a new change is added, these tests are run again and they make sure nothing else breaks.

![Programmatically Tests](https://ramontebar.files.wordpress.com/2017/08/ramontebar_blog_update_custom_emails_vs2017_v2.png)

>If you download the code and you get the following error "Unable to load odbcji32.dll" running some of the unit tests using the ODBC data driver, just install this [Access component](https://www.microsoft.com/en-us/download/details.aspx?id=13255).

## [Json.NET](https://www.newtonsoft.com/json)
The code has a reference to the library **Json.NET**, which allows to serialise the parameters that can be passed to the email that is going to be generated. 

## [ILMerge](https://github.com/Microsoft/ILMerge)
**ILMerge** has been used to adapt the Dynamics 365 Developer Toolkit and merge the common library with the workflow assembly, as well as any required third party library like **Json.NET**.

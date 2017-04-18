# Microsoft Dynamics CRM 2016 / Dynamics 365 SDK Deprecated Messages
**XrmLibrary** designed to embrace this deprecated methods without any change in your source.
If you're currently using **[XrmLibrary.2015](https://github.com/emregulcan/xrmlibrary.2015)** you can easly update your NuGet package to **[XrmLibrary.2016](https://www.nuget.org/packages/XrmLibrary.EntityHelpers.2016/)** and use your current codes without headache.

For more information about SDK Deprecated Messages please visit Microsoft Dynamnics CRM SDK [Perform specialized operations using Update](https://msdn.microsoft.com/en-us/library/dn932124(v=crm.8).aspx) page.

In **XrmLibrary.2016** covered SDK messages are below;


| **SDK Message**| **XrmLibrary.2016 Method** |
| --- | --- |
| [AssignRequest](https://msdn.microsoft.com/en-us/library/microsoft.crm.sdk.messages.assignrequest.aspx) | [CommonHelper.Assign](https://github.com/emregulcan/xrmlibrary.2016/blob/master/XrmLibrary.EntityHelpers/Common/CommonHelper.cs#L296-L307) |
| [SetStateRequest](https://msdn.microsoft.com/en-us/library/microsoft.crm.sdk.messages.setstaterequest.aspx) | [CommonHelper.UpdateState](https://github.com/emregulcan/xrmlibrary.2016/blob/master/XrmLibrary.EntityHelpers/Common/CommonHelper.cs#L135-L146) |
| [SetParentTeamRequest](https://msdn.microsoft.com/en-us/library/microsoft.crm.sdk.messages.setparentteamrequest.aspx) | [TeamHelper.ChangeParent](https://github.com/emregulcan/xrmlibrary.2016/blob/master/XrmLibrary.EntityHelpers/Administrator/TeamHelper.cs#L165-L186) * |
| [SetParentBusinessUnitRequest](https://msdn.microsoft.com/en-us/library/microsoft.crm.sdk.messages.setparentbusinessunitrequest.aspx) | [BusinessUnitHelper.SetParent](https://github.com/emregulcan/xrmlibrary.2016/blob/master/XrmLibrary.EntityHelpers/Administrator/BusinessUnitHelper.cs#L89-L99) |
| [SetBusinessSystemUserRequest](https://msdn.microsoft.com/en-us/library/microsoft.crm.sdk.messages.setbusinesssystemuserrequest.aspx) | [SystemUserHelper.ChangeBusinessUnit](https://github.com/emregulcan/xrmlibrary.2016/blob/master/XrmLibrary.EntityHelpers/Administrator/SystemUserHelper.cs#L380-L399)|

* Indicated methods are still using deprecated messages. `UpdateRequest` does not perform correctly with this operations.
Tested on Microsoft Dynamics CRM 2016 on-prem and Dynamics 365 (`version 1612 (8.2.0.749) (DB 8.0.2.749)` updated from 2016) on-prem environments.

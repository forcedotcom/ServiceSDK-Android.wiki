# Upgrade Instructions for the October 2017 Release 

## Upgrading Live Agent Chat

In the October 2017 release, we've changed how you set up your pre-chat fields so that you can more easily map fields in your app to fields in your org. We've removed the `PreChat` class in favor of `PreChatField` and `PrechatEntity`. See [Show Pre-Chat Fields to Users](https://developer.salesforce.com/docs/atlas.en-us.service_sdk_android.meta/service_sdk_android/android_chat_prechat_fields.htm) for detailed info. 

If you previously configured pre-chat using the Snap-ins Lightning Setup tool, use the following upgrade instructions.

**Step 1.** Retrieve your pre-chat configuration using an HTTP GET request to your org.

Request Syntax:
```
curl -X GET -H "Accept: application/json" -H "Content-Type: application/json" -H "x-liveagent-api-version:37" <Community_url>/Public/services/data/v39.0/support/prechatForms/<quickActionId>
```

Sample Request:
```
curl -X GET -H "Accept: application/json" -H "Content-Type: application/json" -H "x-liveagent-api-version:37" https://your-org-here.force.com/Public/services/data/v39.0/support/prechatForms/EmbeddedServiceLiveAgent_Parent04IB0000000003ekBB_15abcd1558
```

**Step 2.** Extract relevant info from the JSON response.

For each layout item in the JSON response, copy the values for: `extraTypeInfo`, `label`, `length`, `type`, `required` and `readOnly`. For picklist items, copy `label` and `value`.

Sample JSON Response:
```
{
   "footer":null,
   "header":null,
   "quickActionsList":[
      {
         "label":"Snapins_Contact_QuickAction_08hB00000003BCZ",
         "layoutItems":[
            [
               {
                  "fields":[
                     {
                        "extraTypeInfo":"personname",
                        "label":"Full Name",
                        "length":121,
                        "name":"Name",
                        "pickListOption":null,
                        "type":"string",
                        "value":null
                     }
                  ],
                  "label":"Name",
                  "readOnly":false,
                  "required":true
               },
               null
            ],
            [
               {
                  "fields":[
                     {
                        "extraTypeInfo":null,
                        "label":"Email",
                        "length":80,
                        "name":"Email",
                        "pickListOption":null,
                        "type":"email",
                        "value":null
                     }
                  ],
                  "label":"Email",
                  "readOnly":false,
                  "required":false
               },
               null
            ],
            [
               {
                  "fields":[
                     {
                        "extraTypeInfo":null,
                        "label":"Mobile Phone",
                        "length":40,
                        "name":"MobilePhone",
                        "pickListOption":null,
                        "type":"phone",
                        "value":null
                     }
                  ],
                  "label":"Mobile",
                  "readOnly":false,
                  "required":false
               },
               null
            ],
            [
               {
                  "fields":[
                     {
                        "extraTypeInfo":null,
                        "label":"Lead Source",
                        "length":40,
                        "name":"LeadSource",
                        "pickListOption":[
                           {
                              "label":"Cold Call",
                              "value":"Cold Call"
                           },
                           {
                              "label":"Google Adwords",
                              "value":"Google Adwords"
                           },
                           {
                              "label":"Purchased List",
                              "value":"Purchased List"
                           },
                           {
                              "label":"Trade show",
                              "value":"Trade show"
                           },
                           {
                              "label":"Web Direct",
                              "value":"Web Direct"
                           },
                           {
                              "label":"Referral",
                              "value":"Referral"
                           },
                           {
                              "label":"Deal Registration",
                              "value":"Deal Registration"
                           }
                        ],
                        "type":"picklist",
                        "value":null
                     }
                  ],
                  "label":"Lead Source",
                  "readOnly":false,
                  "required":false
               },
               null
            ]
         ],
         "name":"Snapins_Case_QuickAction_08hB00000003BCZ",
         "targetParentField":null,
         "targetRecordTypeId":"012B00000001ceq",
         "targetSobjectType":"Case",
         "type":"Create"
      }
   ]
}
```

**Step 3.** Use the values copied in the previous step to build your pre-chat form programmatically.

The `PreChatField` `build()` method takes two strings:  `fieldName` and `displayName`. `fieldName` is the name to be displayed to the agent on the transcript and `displayName` is the name shown in the app.

Sample Code:
```
LinkedList<PreChatField> preChatFields = new LinkedList<>();

PreChatField name = new PreChatField.Builder().extraTypeInfo("personname").maxValueLength(121).readOnly(false).required(true)
    .build("Full Name", "Full Name", PreChatField.STRING);
PreChatField email = new PreChatField.Builder().extraTypeInfo(null).maxValueLength(80).readOnly(false).required(false)
    .build("Email", "Email", PreChatField.EMAIL);
PreChatField phone = new PreChatField.Builder().extraTypeInfo(null).maxValueLength(40).readOnly(false).required(false)
    .build("Mobile Phone", "Mobile Phone", PreChatField.PHONE);
PreChatField picklist = new PreChatField.Builder().extraTypeInfo(null).maxValueLength(40).readOnly(false).required(false)
    .addPickListOption(new PreChatField.PickListOption("Cold Call", "Cold Call"))
    .addPickListOption(new PreChatField.PickListOption("Google Adwords", "Google Adwords"))
    .addPickListOption(new PreChatField.PickListOption("Purchased List", "Purchased List"))
    .addPickListOption(new PreChatField.PickListOption("Trade show", "Trade show"))
    .addPickListOption(new PreChatField.PickListOption("Web Direct", "Web Direct"))
    .addPickListOption(new PreChatField.PickListOption("Referral", "Referral"))
    .addPickListOption(new PreChatField.PickListOption("Deal Registration", "Deal Registration"))
    .build("Lead Source", "Lead Source", PreChatField.PICKLIST);


preChatFields.add(name);
preChatFields.add(email);
preChatFields.add(phone);
preChatFields.add(picklist);
```

**Step 4.** If you want to map fields from the pre-chat form to fields in a record in your org, use the `PreChatEntity` object alongside the `PreChatField` object. See [Show Pre-Chat Fields to Users](https://developer.salesforce.com/docs/atlas.en-us.service_sdk_android.meta/service_sdk_android/android_chat_prechat_fields.htm) for details.

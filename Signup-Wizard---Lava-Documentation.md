[< Back](Signup-Wizard)

### Default Lava Templates
You'll have the option to select from one of the following templates that come prebuilt for you with the Signup Wizard. This is setup to encourage you to copy existing lava templates if you make modifications rather than modifying the default ones which come with the Signup Wizard plugin.
    
> **Genius** - This will output as a structured table similar to other signup systems out there  
> **CardPage** - This will output as a single page with panels containing cards.  This is probably best
                 for outputting 1-2 partitions  
> **CardWizard** - This is good for fairly complex signups with 2-4 partitions (Campus, DefinedType, Role, Schedule).
                 It will output and behave in a left-to-right animated set of cards and allow for signing up for
                 multiple roles or attributes at once.


### Available Merge Fields
**ConnectionRequests** - This is a list which contains all of the connection requests for this signup wizard opportunity.

**Tree** - This is a nested tree of data containing each partition as a child of the previous partition:

`Tree properties can be accessed by {% for tree in Tree %}{{ tree.[PropertyKey] }}{% endfor %}.
{

    [0]
        ParentIdentifier - signup
        PartitionType - Campus
        Url - /page/1518?OpportunityId=4&Campus=76882ae3-1ce8...
        ParameterName - Campus
        Value - 76882ae3-1ce8-42a6-a2b6-8c0b29cf8cf8
        RoleGuid -
        GroupId - 67
        Limit - 9
        Entity
            IsSystem - False
            Name - Main Campus
            Description -
            IsActive - True
            ShortCode - MAIN
            Url -
            LocationId - 2
            TimeZoneId -
            Location
                Street1 -
                Street2 -
                City -
                State -
                PostalCode -
                Country -
                Latitude -
                Longitude -
                ImageUrl -
            PhoneNumber -
            LeaderPersonAliasId -
            RawServiceTimes -
            ServiceTimes {
            }
            Id - 1
            Guid - 76882ae3-1ce8-42a6-a2b6-8c0b29cf8cf8
            ForeignId -
            ForeignGuid -
            ForeignKey -
        TotalFilled - 0
        Filled - 0
        Partitions {
            [0]
                ParentIdentifier - signup_76882ae3-1ce8-42a6-a2b6-8c0b29cf8cf8
                PartitionType - Role
                Url - /page/1518?OpportunityId=4&Campus=76882ae3-1ce8...
                ParameterName - GroupTypeRole
                Value - 3668eaab-7b8b-479f-84cf-f305c3201711
                RoleGuid - 3668eaab-7b8b-479f-84cf-f305c3201711
                GroupId - 67
                Limit - 4
                Entity
                    IsSystem -
                    GroupTypeId -
                    Name -
                    Description -
                    Order -
                    MaxCount -
                    MinCount -
                    IsLeader -
                    ReceiveRequirementsNotifications -
                    CanView -
                    CanEdit -
                    GroupType -
                    CreatedDateTime -
                    ModifiedDateTime -
                    CreatedByPersonAliasId -
                    ModifiedByPersonAliasId -
                    CreatedByPersonId -
                    CreatedByPersonName -
                    ModifiedByPersonId -
                    ModifiedByPersonName -
                    ModifiedAuditValuesAlreadyUpdated -
                    Id -
                    Guid -
                    ForeignId -
                    ForeignGuid -
                    ForeignKey -
                    TypeId -
                    TypeName -
                    UrlEncodedKey -
                    EntityStringValue -
                    Attributes

                    Below is a list of attributes that can be retrieved using {{ Entity | Attribute:'[AttributeKey]' }}.
                        Icon - fa fa-handshake
                TotalFilled - 1
                Filled - 0
            [1]
                ParentIdentifier - signup_76882ae3-1ce8-42a6-a2b6-8c0b29cf8cf8
                PartitionType - Role
                Url - /page/1518?OpportunityId=4&Campus=76882ae3-1ce8...
                ParameterName - GroupTypeRole
                Value - f4c689a8-a17a-4a4b-b27b-587b82d350bd
                RoleGuid - f4c689a8-a17a-4a4b-b27b-587b82d350bd
                GroupId - 67
                Limit - 0
                Entity
                    IsSystem -
                    GroupTypeId -
                    Name -
                    Description -
                    Order -
                    MaxCount -
                    MinCount -
                    IsLeader -
                    ReceiveRequirementsNotifications -
                    CanView -
                    CanEdit -
                    GroupType -
                    CreatedDateTime -
                    ModifiedDateTime -
                    CreatedByPersonAliasId -
                    ModifiedByPersonAliasId -
                    CreatedByPersonId -
                    CreatedByPersonName -
                    ModifiedByPersonId -
                    ModifiedByPersonName -
                    ModifiedAuditValuesAlreadyUpdated -
                    Id -
                    Guid -
                    ForeignId -
                    ForeignGuid -
                    ForeignKey -
                    TypeId -
                    TypeName -
                    UrlEncodedKey -
                    EntityStringValue -
                    Attributes

                    Below is a list of attributes that can be retrieved using {{ Entity | Attribute:'[AttributeKey]' }}.
                        Icon - fa fa-utensils
                TotalFilled - 0
                Filled - 0
            [2] - ...
        }
    [1]
        ParentIdentifier - signup
        PartitionType - Campus
        Url - /page/1518?OpportunityId=4&Campus=9efa8e6f-e47d...
        ParameterName - Campus
        Value - 9efa8e6f-e47d-4a75-82e8-cd9842626375
        RoleGuid -
        GroupId - 68
        Limit - 7
        Entity
            IsSystem - False
            Name - Second Campus
            Description -
            IsActive - True
            ShortCode - 2nd
            Url -
            LocationId - 14
            TimeZoneId -
            Location
                Street1 -
                Street2 -
                City -
                State -
                PostalCode -
                Country -
                Latitude -
                Longitude -
                ImageUrl -
            PhoneNumber -
            LeaderPersonAliasId -
            RawServiceTimes -
            ServiceTimes {
            }
            Id - 2
            Guid - 9efa8e6f-e47d-4a75-82e8-cd9842626375
            ForeignId -
            ForeignGuid -
            ForeignKey -
        TotalFilled - 1
        Filled - 1
        Partitions {
            [0]
                ParentIdentifier - signup_9efa8e6f-e47d-4a75-82e8-cd9842626375
                PartitionType - Role
                Url - /page/1518?OpportunityId=4&Campus=9efa8e6f-e47d...
                ParameterName - GroupTypeRole
                Value - 3668eaab-7b8b-479f-84cf-f305c3201711
                RoleGuid - 3668eaab-7b8b-479f-84cf-f305c3201711
                GroupId - 68
                Limit - 3
                Entity
                    IsSystem -
                    GroupTypeId -
                    Name -
                    Description -
                    Order -
                    MaxCount -
                    MinCount -
                    IsLeader -
                    ReceiveRequirementsNotifications -
                    CanView -
                    CanEdit -
                    GroupType -
                    CreatedDateTime -
                    ModifiedDateTime -
                    CreatedByPersonAliasId -
                    ModifiedByPersonAliasId -
                    CreatedByPersonId -
                    CreatedByPersonName -
                    ModifiedByPersonId -
                    ModifiedByPersonName -
                    ModifiedAuditValuesAlreadyUpdated -
                    Id -
                    Guid -
                    ForeignId -
                    ForeignGuid -
                    ForeignKey -
                    TypeId -
                    TypeName -
                    UrlEncodedKey -
                    EntityStringValue -
                    Attributes

                    Below is a list of attributes that can be retrieved using {{ Entity | Attribute:'[AttributeKey]' }}.
                        Icon - fa fa-handshake
                TotalFilled - 1
                Filled - 1
            [1]
                ParentIdentifier - signup_9efa8e6f-e47d-4a75-82e8-cd9842626375
                PartitionType - Role
                Url - /page/1518?OpportunityId=4&Campus=9efa8e6f-e47d...
                ParameterName - GroupTypeRole
                Value - f4c689a8-a17a-4a4b-b27b-587b82d350bd
                RoleGuid - f4c689a8-a17a-4a4b-b27b-587b82d350bd
                GroupId - 68
                Limit - 4
                Entity
                    IsSystem -
                    GroupTypeId -
                    Name -
                    Description -
                    Order -
                    MaxCount -
                    MinCount -
                    IsLeader -
                    ReceiveRequirementsNotifications -
                    CanView -
                    CanEdit -
                    GroupType -
                    CreatedDateTime -
                    ModifiedDateTime -
                    CreatedByPersonAliasId -
                    ModifiedByPersonAliasId -
                    CreatedByPersonId -
                    CreatedByPersonName -
                    ModifiedByPersonId -
                    ModifiedByPersonName -
                    ModifiedAuditValuesAlreadyUpdated -
                    Id -
                    Guid -
                    ForeignId -
                    ForeignGuid -
                    ForeignKey -
                    TypeId -
                    TypeName -
                    UrlEncodedKey -
                    EntityStringValue -
                    Attributes

                    Below is a list of attributes that can be retrieved using {{ Entity | Attribute:'[AttributeKey]' }}.
                        Icon - fa fa-utensils
                TotalFilled - 0
                Filled - 0
            [2] - ...
        }

} `

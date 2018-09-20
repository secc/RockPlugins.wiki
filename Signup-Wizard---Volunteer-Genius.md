[< Back](Signup-Wizard)

### Basic Layout

The basic layout of the Volunteer Genius template looks like a bracket.  Each partition within the Signup Wizard simply makes a new column that lets the volunteer narrow down the serving opportunity.  With a basic campus/role partitioning something like the following would be output:

![Signup Wizard](https://rock.secc.org/Content/RockBlog/Plugins/SignupWizard/8SignupWizard.png)

### Adding another Partition

To build upon the example outlined in the [Setting Things Up](Signup-Wizard-Setting-Things-Up) section, we will add a Group Member Attribute to the groups created there which will allow the volunteer to select a schedule in addition to the campus/role.  The first step is to add a new Group Member Attribute to the "Special Event - Main Campus" and "Special Event - Second Campus" groups for capturing a "Schedule":

![Group Member Attribute](https://rock.secc.org/Content/RockBlog/Plugins/SignupWizard/10GroupMemberAttribute.png)

Next open up the Signup Wizard and add a new partition for schedule.  For Schedule partition types, you'll need to enter the Parameter Name in order to map this attribute from the Signup Wizard all the way through connections and then into the group as a group member attribute (This value will typical match the Attribute Key for the created attribute which is "Service" in this example):

![Signup Wizard Settings](https://rock.secc.org/Content/RockBlog/Plugins/SignupWizard/11SignupWizardSettings.png)

Once you save, you should now see a Volunteer Genius table with 3 columns.  Go ahead and click the "Sign Up!" button for one of those options.  You'll notice that the Service attribute is not being set.  Continue to the next step.

### Add the Signup Form URL Key

You'll need to update the block settings on the signup form to add the "Service" attribute as something that can be set via the URL when the volunteer clicks a link to signup from the wizard:

![Url Attribute Key](https://rock.secc.org/Content/RockBlog/Plugins/SignupWizard/12SignupFormAttributeKey.png)

Once that is saved, you should now see that the service time will automatically flow into connections based on values passed through from the Signup Wizard:

![Signup Form with Service Attribute](https://rock.secc.org/Content/RockBlog/Plugins/SignupWizard/13SignupFormWithService.png)

### Now Add Some Totals

Now that the signup is setup, the next thing to setup is counts for the number of volunteers needed for each row.  The default configuration page once the block is configured brings you the "Totals" tab which allows you to enter a total number of volunteers needed for each combination of partition values.  This chart can be very large but can be narrowed down quickly.  

![Totals](https://rock.secc.org/Content/RockBlog/Plugins/SignupWizard/14Counts.png)

Leaving the count value blank indicates "Unlimited" number of volunteers can signup for a role.  A 0 indicates that the role is not being recruited.  Any other proper numeric value will simply be used as the limit.  The block will then calculate the number of connections already signed up for that set of partition values.

### The Final Product

Once you click save, the Volunteer Genius layout will produce something similar to the following:

![Final Volunteer Genius](https://rock.secc.org/Content/RockBlog/Plugins/SignupWizard/15FinalVolunteerGenius.png)

### Where to Go From Here

Now that the Volunteer Genius Signup hopefully makes a little more sense, please click here to learn a bit about the [Card Page Signup](Signup-Wizard---Card-Page-Signup)
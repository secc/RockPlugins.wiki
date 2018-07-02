## Plugin Description
The workflow launcher is a block and a job that are useful for starting workflows with sets of entities.  It was developed to provide a set of tools to make administration of Rock just a little easier.  Please note that it is very easy to launch a LOT of workflows very quickly so be careful!

### Workflow Launcher Block
The block allows the user to select a workflow, then select from various entity types such as a group or dataview and then launch a workflow with the groupmember or person as the entity.  The two major use cases for this block has been situations where we created a registration or a group without a workflow trigger and then decided later to add that trigger.  We were then easily able to trigger all the workflows without having to do anything fancy.

### Scheduled Job
The workflow launcher job is very similar to the existing launch workflow job except it allows you to launch a whole bunch of workflows based on the outputs of a SQL statement.  The columns from the SQL will be mapped automatically to attributes in the respective workflow instance launched for each row.
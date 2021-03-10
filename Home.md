This is a very simple pattern for Queueables in Salesforce derived from my StackExchange question [here](https://salesforce.stackexchange.com/questions/188774/chaining-queueables-clarification-practical-usage), answered by sfdcfox.

Please see the StackExchange answer for sfdcfox's explanation of how the `QueueableUtilities` work.

The idea is that your code will maintain a few things per object:
* ObjectTrigger
* ObjectTriggerHandler (Synchronous)
* ObjectTriggerHandlerQueueable (Queueable)

And the Queueable will handle anything that does not need to happen synchronously in the transaction.

## The MyQueueable Abstract Class
This includes an abstract class, `MyQueueable`. It maintains a `Map<Id,List<sObject>>` where the String is an "instruction" and the list is the list of objects to work on. for example, if you wanted to set the Name of a record, "Instruction" might be "SetName" and the List is a list of records.

### Your Extension

To Extend MyQueueable you should create a class patterned on the example `AccountTriggerHandlerQueueable`. It should contain:
* Public static final String fields for your instructions.
* An override method for the ClassName - this is helpful for debugging.
* An override method for execute().
* Recommended, but not required, a constructor that takes a String and a List and calls addInstruction(String,List) for you (`public MyConstructor(String instruction, List<sObject> records) {}`)

### Usage

These utilities make "peeling off" a Queueable very easy. You would simply need to instantiate the Queueable, add instruction(s), and fire it.


    AccountTriggerHandlerQueueable atq = new AccountTriggerHandlerQueueable();

    atq.addInstruction(atq.INSTRUCTION_REPARENT, reparentedAccounts);

    atq.fire();

This package also includes some other items such as test code and error handling which is left over from my actual implementation, you can retain or scrap that.
#### CoreData Migration Strategies

A very good reading material here: [Learning Core Data for iOS: Managed Object Model Migration](http://www.informit.com/articles/article.aspx?p=2150667). In summary, there are 3 strategies commonly used depending on how much scheme has changed and/or how much flexibility you want while migration. Before discussing the migration strategies, assume that you have done the following:

* You have already added a new model version (through menu Editor/Add Model Version) and make the necessary model changes;
* You have set the current model version to the newly created model version in the above step (select the .xcdatamodeld file and in the file inspector, there is a dropdown listing all available model versions). 

###### Lightweight migration

If the scheme change is pretty trivial, like adding a new attribute or new entity, we can rely on lightweight migration strategy by using two options NSInferMappingModelAutomaticallyOption and NSMigratePersistentStoresAutomaticallyOption while creating the store. 
```
NSDictionary *options =
    @{
       NSMigratePersistentStoresAutomaticallyOption:@YES
      ,NSInferMappingModelAutomaticallyOption:@YES
      ,NSSQLitePragmasOption: @{@"journal_mode": @"DELETE"}
    };
    NSError *error = nil;
    _store = [_coordinator addPersistentStoreWithType:NSSQLiteStoreType
                                        configuration:nil
                                                  URL:[self storeURL]
                                              options:options error:&error];
```

###### Default Migration (by using Mapping Model)

When a scheme change is more significant, you have to rely on a mapping model to migrate the existing core data to new version. For example, changing an existing entity to a new name, or creating a new column with values derived from existing data. 

To create a mapping model, use New/File/CoreData/Mapping Model. Within the mapping model, you can define the mapping rules to add/transform the existing/old data to new data. 

###### Migration Manager (by using NSMigrationManager) 

The biggest reason to use the migration manager strategy over mapping model is that you can have more controls over the migration process, for example, notifying user the migration progress. To do so, You still need a mapping model, in addition to it, you have to put in some code to monitor the migration progress (through key value observing migrationProgress property of NSMigrationManager). 

#### CoreData Code Naming/Organizaing Strategies

A very good learning material: [Organising Core Data for iOS](http://blog.chrismiles.info/2011/06/organising-core-data-for-ios.html). Couple major points:

1) Create a Models folder and a ManagedObjects subfolder. 

2) Separate customized logic into categories implementation of auto-generated model classes, which often contains helper methods to query, insert, update and delete data in Core Data. Name the model as "MOxxx" and the categories as "MOxxx + Management".

3) Put auto-generated managed object classes (.h and .m) inside ManagedObjects subfolder and categories into Models folder.

By organizing in this way, the auto-generated managed object classes can be re-generated anytime necessary without overwriting the customized logic/implementation. 

#### [Groupby and Count Results](http://mattconnolly.wordpress.com/2012/06/21/ios-core-data-group-by-and-count-results/)

A very good article explains how to do group by, in particular, count. Say, if you want to execute the following SQL:

```
SELECT `Status`, COUNT(*) FROM `Records` GROUP BY `Status`
```

and the code shall be:

```
NSEntityDescription* entity = [NSEntityDescription entityForName:@"Record"
                                          inManagedObjectContext:myManagedObjectContext];
NSAttributeDescription* statusDesc = [entity.attributesByName objectForKey:@"status"];
NSExpression *keyPathExpression = [NSExpression expressionForKeyPath: @"url"]; // Does not really matter
NSExpression *countExpression = [NSExpression expressionForFunction: @"count:"
                                                          arguments: [NSArray arrayWithObject:keyPathExpression]];
NSExpressionDescription *expressionDescription = [[NSExpressionDescription alloc] init];
[expressionDescription setName: @"count"];
[expressionDescription setExpression: countExpression];
[expressionDescription setExpressionResultType: NSInteger32AttributeType];

[fetch setPropertiesToFetch:[NSArray arrayWithObjects:statusDesc, expressionDescription, nil]];
[fetch setPropertiesToGroupBy:[NSArray arrayWithObject:statusDesc]];
[fetch setResultType:NSDictionaryResultType];
NSError* error = nil;
NSArray *results = [myManagedObjectContext executeFetchRequest:fetch
                                                         error:&error];
```

#### Multi-context Core Data

A very nice article over [Multi-context Core Data](http://www.cocoanetics.com/2012/07/multi-context-coredata/), and a complete code sample with other insights can be found at [My Core Data Stack](http://martiancraft.com/blog/2015/03/core-data-stack/). [Concurrent Core Data Stacks – Performance Shootout](http://floriankugler.com/2013/04/29/concurrent-core-data-stack-performance-shootout/) explores the performance implication of these different core data concurrency best practice in terms of performance, and if you want to know the root reason, read [Backstage with Nested Managed Object Contexts](http://floriankugler.com/2013/05/13/backstage-with-nested-managed-object-contexts/).  

In summary, we shall try to use a master context on private queue devoting to read/write from disk so that it does not block the main thread, use a main context on main queue which is responsible to update a main UI (acting as a Single Source of Truth), and create various child contexts on private queue whenever that is needed (on the fly) to edit/display core data if the result has a chance to be discarded. The 3 types of context forms a nice stack of object contexts which makes the code much more maintainable for concurrency situations. However, if performance is a big concern in some case, then we may want to use a separate context on the same persistence coordinator as the master queue to perform all the works (for example large importing) and then merge all the changes to main context.  

Another interesting and related topic is: How core data changes are synchronized between UI and multiple contexts? [Merging saved changes between Core Data contexts](http://mikeabdullah.net/merging-saved-changes-betwe.html) talks about a bug (or intentional optimization) in Core Data and giving a good insight into this topic. Overall, any change in child context are automatically flowed up and merged into parent context, and both parent and child context would send out NSManagedObjectContextObjectsDidChangeNotification, so that NSFetchedResultsController and other interested parties (some other object contexts) observes NSManagedObjectContextObjectsDidChangeNotification so that they can merge in the changes. 
#### Other learning materials

#####[Core Data Learning](http://code.tutsplus.com/categories/core-data)

It contains new Core Data enhancements in iOS 8. 
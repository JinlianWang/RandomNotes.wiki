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
#### Other learning materials

#####[Core Data Learning](http://code.tutsplus.com/categories/core-data)

It contains new Core Data enhancements in iOS 8. 
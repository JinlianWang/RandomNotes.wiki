### To define a DB entity for Account -

```
@Entity
@Table(name = "accounts")
public class Account implements Serializable {
    @Id
    @Column(name = "acct_id")
    private Long accountId;
    
    @Column(name="acct_name")
    private String name; 
}

```

### To define one to many relationship - 

One Account has multiple Roles, while one Role may have only one Account. 

In Account-

```
    @OneToMany(mappedBy = "account")
    @OrderBy
    private Set<Role> roles = new LinkedHashSet<>();
```    
    
In Role -

```
    @ManyToOne
    @JoinColumn(name = "acct_id", referencedColumnName = "acct_id")
    private Account account;
```    


### To define many to many relationship. 


In Role -

```    
    @ManyToMany
    @OrderBy
    @JoinTable(name = "roles_permissions",
            joinColumns = @JoinColumn(name = "role_id"),
            inverseJoinColumns = @JoinColumn(name = "permission_id"))
    private Set<Permission> permissions = new LinkedHashSet<>();
```
  
In Permissions -
```
    @Id
    @Column(name = "permission_id")
    private Integer permissionId;
```
    
If it is uni-directional, we do not need to define anything. If it is bi-directional, it shall have a field defined: 
```
    @ManyToMany(mappedBy = "permissions")
    private Set<Role> roles = new LinkedHashSet<>();
```
        
    
### To define a named entity graph -    

```
@NamedEntityGraph(name = "roles", attributeNodes = {@NamedAttributeNode(value = "roles", subgraph = "permissions")},
            subgraphs = @NamedSubgraph(name = "permissions", attributeNodes = {@NamedAttributeNode(value = "permissions")}))
public class Account implements Serializable {    

}
```

To use it in JPA repository -

```
public interface AccountRepository extends JpaRepository<Account, Long> {

    @EntityGraph(value = "roles", type = EntityGraph.EntityGraphType.LOAD)
    Account findByAccountId(Long accountId);
    
}
```

### To use a JSONB field in PostgreSQL

1. Create a POJO corresponding to the JSONB field;
1. Create a Custom User Type;
1. Register JSONB field support;
1. Use the UserType in Entity definition;

### References
* [AThe best way to map a @OneToMany relationship with JPA and Hibernate](https://vladmihalcea.com/the-best-way-to-map-a-onetomany-association-with-jpa-and-hibernate/): A great article about how to create bidirectional ManyToOne relationship without generating unnecessary SQLs. 
* [JPA 2.1 Entity Graph – Part 1: Named entity graphs](https://www.thoughts-on-java.org/jpa-21-entity-graph-part-1-named-entity/)
* [JPA 2.1 Entity Graph – Part 2: Define lazy/eager loading at runtime](https://www.thoughts-on-java.org/jpa-21-entity-graph-part-2-define/)
* [How to implement a JPA Attribute Converter](https://www.thoughts-on-java.org/jpa-21-how-to-implement-type-converter/)
* [How to use PostgreSQL’s JSONB data type with Hibernate](https://www.thoughts-on-java.org/persist-postgresqls-jsonb-data-type-hibernate/)
* [Guide to Spring Type Conversions](http://www.baeldung.com/spring-type-conversions)
* [Transactions with Spring 4 and JPA](http://www.baeldung.com/transaction-configuration-with-jpa-and-spring)
* [Where does the @Transactional annotation belong?](https://stackoverflow.com/questions/1079114/where-does-the-transactional-annotation-belong)
* [Instant SQL Formatter](http://www.dpriver.com/pp/sqlformat.htm)
* [Wiring in Spring: @Autowired, @Resource and @Inject](http://www.baeldung.com/spring-annotations-resource-inject-autowire)
* [How to respond with HTTP 400 error in a Spring MVC @ResponseBody method returning String?](https://stackoverflow.com/questions/16232833/how-to-respond-with-http-400-error-in-a-spring-mvc-responsebody-method-returnin)
* [USING LOGBACK WITH SPRING BOOT](https://springframework.guru/using-logback-spring-boot/)
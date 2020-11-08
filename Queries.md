Making queries on repositories is easy as counting up to ten.

Queries can be done by :
* using the service with method _QueryAsync_ or _QueryWithProjectionAsync<TResult>_
* using a mediatR command : _GenericQuery_<T> or _GenericQueryWithProjectCommand_<T, TResult>

Projection methods map entities to a new type. Mapping has to be registered in automapper. 

### The BaseQuery<T>

Search methods take a BaseQuery<T> as argument.

```
public class BaseBrandQuery : BaseQuery<T>
{
    public int ID { get; set; }

    public override void BuildQuery()
    {
        if (ID > 0)
        {
            AddFunctionToCriteria(x => x.Id == ID);
        }
    }
}
```
Query contains properties to search for and a _BuildQuery_ method that will build the query. 

The _BuildQuery_ method will process properties and according their values will feed the repository query. _AddFunctionToCriteria_ private method is pushing the function to the query with And (by default) or OR condition.

_Include_ and _IncludeStrings_ properties contain the list of children that the query should embed in the return objects. String or function can be used and full object path is supported. The following sample shows how to get entity with two level of information.
```
IncludeStrings = new List<string>() { "ChildModel.GrandChildModel" }
Includes = new List<Expression<Func<Model, object>>>() { x => x.ChildModel.GrandChildModel} }
```

New EF5 include filter is supported.

_OrderBy_ and _OrderByStrings_ properties are list that contain sort information. Full object path is supported.

```
OrderByStrings = new List<OrderBySpecification<string>>() { new OrderBySpecification<string>("Child.Property", false) }
OrderBy = new List<OrderBySpecification<Expression<Func<Car, object>>>>() { new OrderBySpecification<Expression<Func<T, object>>>(x => x.Child.Property) }
```

 
Query support paging through _Take_ and _Skip_ property.


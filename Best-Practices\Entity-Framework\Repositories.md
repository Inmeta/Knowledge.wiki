The intension of creating a repository is to create an abstraction between the [data layer](http://msdn.microsoft.com/en-us/library/ee658127.aspx) and the layer above (typically the [business layer](http://msdn.microsoft.com/en-us/library/ee658103.aspx)). The repository is basically responsible for CRUD of entities in a [Unit of Work pattern](http://www.martinfowler.com/eaaCatalog/unitOfWork.html). Usually the repositories implement a repository for each entity, so that responsibility is clear (SRP) which makes the logic easy to understand. In Entity Framework, the DbContext is responsible holding the transactions and commits to the database, so enforcing correct handeling of the DBContext is important in order to make the intension of the repository work. 

![](https://github.com/Inmeta/Knowledge/blob/master/best-practices/images/Repository.png?raw=true)

There are different ways to implement EF repositories:


1. FULL ENCAPSULATION - Encapsulate all CRUD operations in a repository class, isolation the caller from the database

2. NO ENCAPSULATION - Expose IDbSet/IQueryable from the repository, letting the caller LINQ-query entities as they see fit  

3. PARTIAL ENCAPSULATION - A mix between 1. and 2.


All of these implementations implements Unit of Work, and all rely on DbContext and all can be genericly written with a base class doing the ground work. The only difference beeing is whether the DBSet is exposed or not.



``` c#

public abstract class RepositoryBase<TEntity> : IRepository<TEntity> where TEntity : class
{
	private readonly DbContext dbContext;

	public IDbSet<TEntity> Set { get; private set; } // For full encapsulation, the getter should be private

	protected RepositoryBase(DbContext dbContext)
	{
		this.dbContext = dbContext;
		Set = dbContext.Set<TEntity>();
	}

	public TEntity Add(TEntity entity)
	{
		return Set.Add(entity);
	}

	public TEntity Remove(TEntity entity)
	{
		return Set.Remove(entity);
	}

	public TEntity Edit(TEntity entity)
	{
		dbContext.Entry(entity).State = EntityState.Modified;
		return entity;
	}

	public void SaveChanges()
	{
		dbContext.SaveChanges();
	}
}
```


## Full encapsulation ##
 
The intent is to isolate CRUD directed at EF for the caller, giving the repository responsibility and in 100% control of how the data is fetched and persisted against the database.

Eksample



**Pros**

- Easy to understand and use
- Isolation
- SRP of database query optimization

**Cons**

- Rigid, requires methods for the simplest CRUD
- Requires lot of code, difficult to refactor when entities changes

## No encapsulation ##

**Pros**

- Flexible & powerful LINQ expressions
- Requires very little code, easy to maintain and refactor

**Cons**

- Can be difficult to use, especially in complex entity relationship scenarios  
- Caller is responsible of calling database queries correctly


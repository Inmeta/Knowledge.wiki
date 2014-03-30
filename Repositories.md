<small>Written by [Martin S. Johansen](mail:martins.johansen@inmeta.com)</small> 

The intension of creating a repository is to create an abstraction between the [data layer](http://msdn.microsoft.com/en-us/library/ee658127.aspx) and the layer above (typically the [business layer](http://msdn.microsoft.com/en-us/library/ee658103.aspx)). The repository is basically responsible for CRUD of entities in a [Unit of Work pattern](http://www.martinfowler.com/eaaCatalog/unitOfWork.html). Usually the repositories implement a repository for each entity, so that responsibility is clear (SRP) which makes the logic easy to understand. In Entity Framework, the DbContext is responsible holding the transactions and commits to the database, so enforcing correct handeling of the DBContext is important in order to make the intension of the repository work.


![](http://i.imgur.com/ghaJMNh.png)


There are different ways to implement EF repositories:


**1. FULL ENCAPSULATION** : Encapsulate all CRUD operations in a repository class as methods in the repository, isolation the caller from doing direct queries against the database.

*Pros* 

- Easy to understand and use. 
- SRP of database query optimization

*Cons* 

- Rigid, requires methods for the simplest CRUD. 
- Requires lot of code, difficult to refactor when entities changes
- Difficult to optimize for every caller-scenario


**2. NO ENCAPSULATION** : Expose IDbSet/IQueryable from the repository, letting the caller LINQ-query entities as they see fit  

*Pros*

- Flexible & powerful LINQ expressions
- Requires very little code, easy to maintain and refactor

*Cons*

- Can be difficult to use for caller, especially in complex entity relationship scenarios  
- Caller is responsible of calling database queries correctly


**3. PARTIAL ENCAPSULATION** : A mix between 1. and 2. The IDbSet is exposed for basic CRUD, but includes methods in repository for complex queries. 


<br>
All of these implementations implements Unit of Work, and all rely on DbContext and all can be genericly written with a base class doing the ground work. The only difference beeing is whether the DBSet is exposed or not.


**The generic repository baseclass**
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

<br>


**Implementing a concrete repository with no encapsulation**

``` c#

public class BookRepository : RepositoryBase<Book>, IBooks
{
	public BookRepository(BookshopDbContext dbContext) : base(dbContext) { }
}

```

<br>


**Implementing a concrete repository with encapsulation**

``` c#

public class BookRepository : RepositoryBase<Book>, IBooks
{
	public BookRepository(BookshopDbContext dbContext) : base(dbContext) { }

	public IEnumerable<Book> GetBooksByAuthor(Author author)
	{
		return Set.Include(b => b.Authors).AsNoTracking().Where(b => b.Authors.All(a => a.Id == author.Id));
	}
}

```


<br>


## Repository to repository dependencies ##
 
Some times, a repository can be in need of CRUD that is another repository responsibility. A common mistake is to instanciate the other repository from within the repository itself. If you do that, [inversion of control](http://en.wikipedia.org/wiki/Inversion_of_control) will be broken and mocking or faking for test will not work. A better approach is to dependency inject the dependant repository in construction by the IoC framework. Now, suppose RepositoryA is dependant on RepositoryB, the construct of Repository can be done like this:


``` c#

public class RepositoryA : RepositoryBase<A>
{
	RepositoryB repositoryB; 

	protected RepositoryA(DbContext dbContext, RepositoryB repositoryB) : base(dbContext)
	{
		this.repositoryB = repositoryB;
	}

	public void MethodCallingRepositoryB()
	{
		...
		repositoryB.MyQuery(),
		...
	}
}

```

In the bootstrapping of the IoC container, simply register both repositories. Unity IoC framework will automatically inject the repository in the constructor.


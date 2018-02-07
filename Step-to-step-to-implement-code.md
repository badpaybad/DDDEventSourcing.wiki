In this sample I try to analytic and design for shopping cart module. I will simulate the real shopping cart in supper market. Here is general step:
1. People go to supper market
2. They pick an "shopping cart"
3. Walk around then pick or remove item(s) 
You can see price, discount ... for items. But in real, these price just temporary. 
Cashier will recalculate at payment desk.
4. Finally go to payment desk. 
5. Cashier will check each item and create order for shopping cart.

That all for shopping cart module. 
We can see that after checkout (cashier created order) people must do payment. 
This step belong to payment module. We need create other domain for payment. 
We can talk late because payment can be complex (partial payment, pay by gift code or voucher, or half by cash half by card ...)
This sample just focus on shopping cart module. 

**Here is step to code:**

a. create project DomainDrivenDesign.DomainShoppingCart

add reference to DomainDrivenDesign.Domain

b. create class ShoppingCart:AggregateRoot 

Domain ShoppingCart. 
In the first design we ignore all code inside function. 
Just try create functions with meaning full and simulate the real action of module

 People pick "an shopping cart" (the step 2.) mean need create instance of ShoppingCart with an identify 
so we have Constructor 
public ShoppingCart (string shoppingCartId)
shoppingCartId: in website can be user session or just http session. or just Guid value or anything you can defind to Identify the shopping cart.

c. the step3. people walk around (they surfing you web, mobile or desktop app) 

they found item and pick, so we have function Add
public void Add(string itemId, int quantity)
itemId: can be SKU code, or product Id ... 
quantity: they may pick more than one items.

ok then they can remove or throw some items. we have function Remove
public void Remove(string itemId, int quantity)

let other situation they leave shopping cart and pick new "shopping cart". we go to step a.
or they drop all then we have RemoveAll function
public void RemoveAll()

d. finnaly they go to payment desk the step 4. we have function Checkout

public void Checkout()
how about create order in the step 5. No I just think it belong to payment module or cashier module.

So that we have class with 4 function for domain ShoppingCart
It is very clear that, we should not think code inside each function.
We should talk to business analytic to verify that: 4 functions is matched their business, their requirements or not.

	public class ShoppingCart:AggregateRoot
    	{      
	public ShoppingCart()
        {
        }

        public override string Id { get; set; }
		
        public ShoppingCart(string shoppingCartId)
        {
            
        }

        public void Add(string itemId, int quantity)
        {
            
        }

        public void Remove(string itemId, int quantity)
        {
            
        }

        public void RemoveAll()
        {
            
        }

        public void Checkout() { 
		}
    	}
	
Confirmed that constructor and 4 functions matched requirements.
Now we assign to Developer to code.
They must follow the rule and code structure for Domain when inherit from AggregateRoot

**Developer implement code:**

**i. Implement code inside each functions and ShoppingCart class**

eg: for Constructor 

 	public ShoppingCart(string shoppingCartId)
        {
             if(string.IsNullOrEmpty(shoppingCartId)) throw new NoNullAllowedException(nameof(shoppingCartId)+"is null or empty");

            ApplyChange(new ShoppingCartCreated(shoppingCartId, DateTime.UtcNow));
        }
		
After check logic for input or other things if need, In the end of function must call ApplyChange.
and create private function Apply for Event named ShoppingCartCreated (should place in folder Events)

	void Apply(ShoppingCartCreated e)
        {
            Id = e.ShoppingCartId;
        }
		
so we have full class, other function you can pull code to see.

	public class ShoppingCart:AggregateRoot
    	{
        public ShoppingCart()
        {
        }

        public override string Id { get; set; }
        
        void Apply(ShoppingCartCreated e)
        {
            Id = e.ShoppingCartId;
        }

        public ShoppingCart(string shoppingCartId)
        {
            if(string.IsNullOrEmpty(shoppingCartId)) throw new NoNullAllowedException(nameof(shoppingCartId)+"is null or empty");

            ApplyChange(new ShoppingCartCreated(shoppingCartId, DateTime.UtcNow));
        }

        public void Add(string itemId, int quantity)
        {
            
        }

        public void Remove(string itemId, int quantity)
        {
            
        }

        public void RemoveAll()
        {
            
        }

        public void Checkout() { }

    	}

We have Events fired by ApplyChange change function.
So we need EventHandle to handle them.

**ii. create ShoppingCartEventHandle inherit from IEventHandle for each Events.**

(ShoppingCartEventHandle also should place in folder Events)
Ok depen on your goal you can use mssql, redis, elastic search, memory cache ... or any kind of database to store data come from Events.

I just use http runtime cache (My thin query facade )

 	public class ShoppingCartEventhHandle : IEventHandle<ShoppingCartCreated>
        , IEventHandle<ShoppingCartItemAdded>, IEventHandle<ShoppingCartItemRemoved>
        , IEventHandle<ShoppingCartAllRemoved>, IEventHandle<ShoppingCartCheckedOut>
    	{

        public void Handle(ShoppingCartCreated e)
        {
            SetCache(e.ShoppingCartId, new FrontEndCart()
            {
                ShoppingCartId = e.ShoppingCartId,
                Items = new List<FrontEndCartItem>(),
                Status= Enums.ShoppingCartStatus.New
            });
        }
		...
	}
	
pull code to see
	
**iii. ok now base on constructor, 4 main function we create CommandHandle**

ShoppingCartCommandHandle inherit from ICommandHandle 

Keep in mind that CommandHandle will use ICqrsEventSourcingRepository to get Events as history to build latest state of Domain

 	public class ShoppingCartCommandHandle : ICommandHandle<CreateShoppingCart>
          , ICommandHandle<AddItemToShoppingCart>, ICommandHandle<RemoveItemFromShoppingCart>
          , ICommandHandle<RemoveAllFromShoppingCart>, ICommandHandle<CheckoutShoppingCart>
    	{
        ICqrsEventSourcingRepository<ShoppingCart>
            _repository = new CqrsEventSourcingRepository<ShoppingCart>(new EventPublisher());

        public void Handle(CreateShoppingCart c)
        {
            _repository.CreateNew(new ShoppingCart(c.ShoppingCartId));
        }

        public void Handle(AddItemToShoppingCart c)
        {
            var obj = _repository.Get(c.ShoppingCartId);
            obj.Add(c.ItemId, c.Quanity);
            _repository.Save(obj);
        }

        public void Handle(RemoveItemFromShoppingCart c)
        {
            _repository.GetDoSave(c.ShoppingCartId, (d) =>
            {
                d.Remove(c.ItemId, c.Quanity);
            });
        }
		...
	}


**iv. Done all.**

Make sure that DomainDrivenDesign.DomainShoppingCart must add reference into DomainDrivenDesign.Domain
:) because function Boot() in DomainDrivenDesign.Domain.DomainEngine will auto load dll to register ShoppingCartCommandHandle and ShoppingCartEventhHandle
So that we can use like this:

var shoppingCartId = Guid.NewGuid().ToString();
            
MemoryMessageBuss.PushCommand(new CreateShoppingCart(shoppingCartId));
        
MemoryMessageBuss.PushCommand(new AddItemToShoppingCart(shoppingCartId,"itemId1","Test1",2));

because shopping cart domain use http runtime cache to store (so thin facade can get data like this)

var shoppingCart = HttpRuntime.Cache[shoppingCartId] as FrontEndCart;

**v. Workfollow: OK now back to step 5. (mentioned at the top of this page)**

we need workfollow to notify or auto convert ShoppingCart to Order

	namespace DomainDrivenDesign.Domain.Workfollow
	{
    	public class ShoppingCartAndCashierWorkFollow : IEventHandle<ShoppingCartCheckedOut>
    	{
        public void Handle(ShoppingCartCheckedOut e)
        {
            //call any command as your business required.
            Console.WriteLine("Shopping cart checked out, so that we call cashier domain to create order and do payment");
        }
    	}
	
	}

:) cashier domain or payment domain should place in seperate project.
Denpen on how you guys design your own domain.

Hope this article help you go through code, help you easy to under stand and control code.
Every logic of business just inside one place (the domain)
eg: logic of module shopping cart place inside class DomainDrivenDesign.DomainShoppingCart.ShoppingCart
You can see the business logic separated with display logic (db read, thin query facade)






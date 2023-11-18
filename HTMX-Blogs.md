https://htmx.org/essays/two-approaches-to-decoupling/  

- Decoupling at the application level via a generic JSON Data API
- Decoupling at the network architecture level via a hypermedia API


[Don’t Build A General Purpose API To Power Your Own Front End](https://max.engineer/server-informed-ui).

You can keep “page a” dumb to only do what it needs to do. You test the crap out of “page a” for bugs, security, performance. You can even fetch everything for “page a” in a single big SQL query. You can cache the entire JSON payload of “page a”.  
Frontend knows exactly what each field in “page a” payload is for. There are no discrepancies in field meanings. They represent exactly what frontend needs.  
When a stakeholder tells you to change “page a” you will be able to literally go ahead and change “page a”, instead of spending meetings figuring out how your backend API could accommodate the change in “page a”. It’s not a choreographed conglomeration of API requests. It’s just “page a”. You have freed yourself from self-imposed limitations of your API.  
Your business logic has now moved from being haphazardly split between frontend and backend into just backend. Your frontend can finally focus on presentation and UI. Your backend can finally focus on implementing exactly what’s needed. Kinda the goal, no?  

https://www.infoq.com/articles/no-more-mvc-frameworks/  


[splitting-your-apis](https://htmx.org/essays/splitting-your-apis/)
So, again, I agree entirely with Max that there is a Data/App API Impedance Mismatch problem and I applaud him for suggesting that, rather than bailing out to a solution to like GraphQL, you split the APIs into two.   

However, there is a next step to take:  

Once you have split your application API from your generic data API, you are no longer bound by the constraints of a public data API and are free to reconsider the entire form of that application API. We can do whatever we’d like with it, so let’s get a bit expansive in our thinking.  
Hypermedia, by way of HATEOAS, makes API churn [much less of a problem](https://intercoolerjs.org/2016/02/17/api-churn-vs-security.html). When you change the shape of your hypermedia API, well, that’s fine: the new API is simply reflected in the new HTML returned by the server. You can add and modify end points and, lo and behold (to a first order of approximation) your clients (that is, browsers) don’t need to be updated.  
The browsers simply see the new HTML, and [the humans driving them react to the new functionality appropriately](https://intercoolerjs.org/2016/05/08/hatoeas-is-for-humans.html).  



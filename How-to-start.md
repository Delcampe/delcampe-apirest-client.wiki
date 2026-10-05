## ⚠️ Deprecated - use the new Seller API

This client targets the legacy Delcampe **`/rest`** API, **deprecated since 5 October 2026**. It stays fully operational and your existing keys keep working until **`/rest` is switched off on 5 October 2027**.

New integrations should use the **Delcampe Seller API (`/v1`)** instead.

📖 Reference, Postman collection and a call-by-call migration guide:
**https://developers.delcampe.net/**

* Using the documentation and examples, you should try to call a basic API resource : [/time](time). Doing so, you'll be able to check if everything is OK on your side. This simple resource does not require any authentication.
* To access the other resource of the Delcampe API REST, you need an **API key** (contact the Delcampe customer service to get one)
* When you have your API key, call [/seller](sellerPost) with POST HTTP method to get your personal token
* Once you have your personal token, you'll be authorized to call any API resources you need, depending on your access rights.You could begin by calling [/item](itemPost) with POST request method to insert items on the website for example.
* To get details on every API resource you can call, see [[List of Delcampe's API resource]]
* To have more information on the different notification types and how to handle them, see [[Notifications]]
* [[Common Process]] : some used cases in common workflows. 

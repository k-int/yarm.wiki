YARM is intended to support many institutions via a shared knowledge base of item availability. It is envisaged that sources such as GOKb and KB+ will provide the raw input into that process. A critical question arises which is the boundary around the data model. Should each Tenant/Institution have a full copy of the global KB, or should there be some aspect of shared data.

Because collaboration and cooperation are core aims of YARM, the selected approach is a shared database. In essence, objects in the database which belong to tenant are identified with a discriminator row that allows the application layer to filter and restrict information.

This approach is chosen because
* It simplifies the task of provisioning databases -- In a database or schema-per-tenant there are issues of standing up all the schema components and reference data needed when a new tenant registers.
* It allows cross-tenant statistical information to be gathered -- In some scenarios, for example national shared services, a major aim is to be able to act collectively to negotiate with vendors. Having a single database with multiple tenants means that this kind of logical reporting is simplified.
* It allows us to easily integrate with, and exploit, services like AWS RDS and it's multi-zone fail-over functions. If we had to stand up separate databases for each tenant this would be extremely complex.
* Sites who require database isolation can still stand up their own instance and database and have only one tenant - essentially allowing the database-per-tenant model to work for those who may need it.